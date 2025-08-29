# Vearch GPU Index Architecture

## Overview

Vearch's GPU index implementation provides high-performance vector search capabilities using GPU acceleration. The architecture features a modular design with the following core components:

1. **GPU Index Base Architecture** (`gamma_gpu_index_base.h`, `gamma_gpu_search_base.h`) - Provides common GPU index base classes and search framework
2. **GPU Index Cloner** (`gamma_gpu_cloner.*`) - Handles CPU-GPU index conversion and multi-GPU sharding for both IVFPQ and IVFFLAT
3. **GPU IVFPQ Index** (`gamma_index_ivfpq_gpu.*`) - GPU-accelerated IVFPQ index implementation
4. **GPU IVFFLAT Index** (`gamma_index_ivfflat_gpu.*`) - GPU-accelerated IVFFLAT index implementation

## Architecture Diagram

```mermaid
graph TB
    subgraph "CPU Side"
        A[GammaIVFPQIndex<br/>CPU IVFPQ Index] --> B[GammaToGpuClonerMultiple]
        A1[GammaIVFFlatIndex<br/>CPU IVFFLAT Index] --> B
        C[Search Request] --> D[GPUSearchItem Queue]
    end
    
    subgraph "GPU Base Architecture"
        E[GammaGPUIndexBase<br/>GPU Index Base]
        F[GammaGPUSearchBase<br/>GPU Search Base]
        E --> F
    end
    
    subgraph "GPU Cloner Layer"
        B --> G[GPU Resource Manager]
        B --> H[Index Sharding]
        H --> I[GPU Device 0]
        H --> J[GPU Device 1]
        H --> K[GPU Device N]
    end
    
    subgraph "GPU Index Implementation"
        F --> L[GammaIVFPQGPUIndex]
        F --> M[GammaIVFFlatGPUIndex]
        L --> N[IVFPQ GPU Search<br/>Supports Reranking]
        M --> O[IVFFLAT GPU Search<br/>High Precision]
    end
    
    subgraph "GPU Search Engine"
        D --> P[GPU Thread Pool]
        P --> Q[Batch Processing]
        Q --> R[Faiss GPU Search]
        R --> S[Result Collection]
        I --> R
        J --> R
        K --> R
    end
    
    subgraph "Results"
        S --> T[Filter Application]
        T --> U[Reranking<br/>IVFPQ Optional]
        U --> V[Final Results]
    end
    
    style A fill:#e1f5fe
    style A1 fill:#e1f5fe
    style E fill:#f3e5f5
    style F fill:#f3e5f5
    style I fill:#c8e6c9
    style J fill:#c8e6c9
    style K fill:#c8e6c9
    style V fill:#fff3e0
```

## Core Components

### 1. GPU Index Base Architecture

#### GPU Index Base Class (`gamma_gpu_index_base.h`)

Provides common base functionality for all GPU indexes:

```cpp
// Base class for GPU search items
class GPUSearchItem {
 public:
  GPUSearchItem(int n, const float *x, int k, float *dis, long *label, int nprobe);
  void Notify();        // Signal completion
  int WaitForDone();    // Wait for completion
  
  // Search parameters
  int n_, k_, nprobe_;
  const float *x_;
  float *dis_;
  long *label_;
};

// Base GPU retrieval parameters
class GPURetrievalParametersBase : public RetrievalParameters {
 public:
  int Nprobe() const;
  void SetNprobe(int nprobe);
};

// GPU index base class template
template <typename CPUIndexType>
class GammaGPUIndexBase : public IndexModel {
 protected:
  virtual faiss::Index *CreateGPUIndex() = 0;
  virtual int CreateSearchThread() = 0;
  virtual int GPUThread() = 0;
  
  // GPU resource management
  std::vector<StandardGpuResources *> resources_;
  moodycamel::BlockingConcurrentQueue<GPUSearchItem *> search_queue_;
};
```

#### GPU Search Base Class (`gamma_gpu_search_base.h`)

Provides common search functionality with filter support:

```cpp
template <typename CPUIndexType, typename GPURetrievalParamsType>
class GammaGPUSearchBase : public GammaGPUIndexBase<CPUIndexType> {
 protected:
  // Common search implementation with filter and rerank support
  int CommonSearch(RetrievalContext *retrieval_context, int n, const uint8_t *x,
                   int k, float *distances, long *labels, int default_nprobe,
                   size_t nlist, bool enable_rerank = false);
  
  // Abstract methods to be implemented by derived classes
  virtual GPURetrievalParamsType *CreateDefaultRetrievalParams(int default_nprobe) = 0;
  virtual int GetRecallNum(GPURetrievalParamsType *params, int k, bool enable_rerank) = 0;
  virtual int GetNprobe(GPURetrievalParamsType *params, int default_nprobe, size_t nlist) = 0;
};
```

### 2. GPU Index Cloner (`gamma_gpu_cloner.*`)

#### Purpose
Converts CPU-based indexes to GPU format and handles multi-GPU distribution. Now supports both IVFPQ and IVFFLAT index types.

#### Key Classes

```cpp
// CPU to GPU conversion for single device
struct GammaToGpuCloner : faiss::Cloner, GpuClonerOptions {
    StandardGpuResources *resources;
    int device;
    Index *clone_Index(const Index *index) override;
    Index *clone_Index(const GammaIVFPQIndex *index);      // IVFPQ specific
    Index *clone_Index(const GammaIVFFlatIndex *index);    // IVFFLAT specific
};

// CPU to GPU conversion for multiple devices
struct GammaToGpuClonerMultiple : faiss::Cloner, GpuMultipleClonerOptions {
    std::vector<GammaToGpuCloner> sub_cloners;
    
    // IVFPQ related methods
    Index *clone_Index(const GammaIVFPQIndex *index);
    void copy_ivf_shard(const GammaIVFPQIndex *index_ivf, IndexIVF *idx2, long n, long i);
    Index *clone_Index_to_shards(const GammaIVFPQIndex *index);
    
    // IVFFLAT related methods
    Index *clone_Index(const GammaIVFFlatIndex *index);
    void copy_ivf_shard(const GammaIVFFlatIndex *index_ivf, IndexIVF *idx2, long n, long i);
    Index *clone_Index_to_shards(const GammaIVFFlatIndex *index);
};

// Supported conversion functions
faiss::Index *gamma_index_cpu_to_gpu(StandardGpuResources *resources,
                                     int device, const GammaIVFPQIndex *index,
                                     const GpuClonerOptions *options = nullptr);

faiss::Index *gamma_index_cpu_to_gpu(StandardGpuResources *resources,
                                     int device, const GammaIVFFlatIndex *index,
                                     const GpuClonerOptions *options = nullptr);

faiss::Index *gamma_index_cpu_to_gpu_multiple(
    std::vector<StandardGpuResources *> &resources, std::vector<int> &devices,
    const GammaIVFPQIndex *index,
    const GpuMultipleClonerOptions *options = nullptr);

faiss::Index *gamma_index_cpu_to_gpu_multiple(
    std::vector<StandardGpuResources *> &resources, std::vector<int> &devices,
    const GammaIVFFlatIndex *index,
    const GpuMultipleClonerOptions *options = nullptr);
```

#### Sharding Strategy
- **Element Range Sharding** (`SUBSET_TYPE_ELEMENT_RANGE`): Distributes vectors by ID ranges
- **Modulo Sharding** (`SUBSET_TYPE_ID_MOD`): Distributes vectors using modulo operation

### 3. GPU IVFPQ Index (`gamma_index_ivfpq_gpu.*`)

#### Purpose
GPU-accelerated IVFPQ index providing high-performance vector search with async processing and reranking support.

#### Key Classes

```cpp
class GPURetrievalParameters : public GPURetrievalParametersBase {
 public:
  int RecallNum();
  void SetRecallNum(int recall_num);
  
 private:
  int recall_num_;  // Recall number for reranking support
};

class GammaIVFPQGPUIndex 
    : public GammaGPUSearchBase<GammaIVFPQIndex, GPURetrievalParameters> {
 public:
  Status Init(const std::string &model_parameters, int training_threshold) override;
  int Search(RetrievalContext *retrieval_context, int n, const uint8_t *x,
             int k, float *distances, int64_t *labels);
  
 protected:
  // Implement base class abstract methods
  faiss::Index *CreateGPUIndex() override;
  int CreateSearchThread() override;
  int GPUThread() override;
  
  // Implement search base abstract methods
  GPURetrievalParameters *CreateDefaultRetrievalParams(int default_nprobe) override;
  int GetRecallNum(GPURetrievalParameters *params, int k, bool enable_rerank) override;
  int GetNprobe(GPURetrievalParameters *params, int default_nprobe, size_t nlist) override;
};
```

### 4. GPU IVFFLAT Index (`gamma_index_ivfflat_gpu.*`)

#### Purpose
GPU-accelerated IVFFLAT index providing high-precision vector search with better accuracy than IVFPQ.

#### Key Classes

```cpp
class IVFFlatGPURetrievalParameters : public GPURetrievalParametersBase {
 public:
  bool ParallelOnQueries() const;
  void SetParallelOnQueries(bool parallel_on_queries);
  
 private:
  bool parallel_on_queries_;  // Whether to parallelize across queries
};

class GammaIVFFlatGPUIndex
    : public GammaGPUSearchBase<GammaIVFFlatIndex, IVFFlatGPURetrievalParameters> {
 public:
  Status Init(const std::string &model_parameters, int training_threshold) override;
  int Search(RetrievalContext *retrieval_context, int n, const uint8_t *x,
             int k, float *distances, long *labels);
  
 protected:
  // Implement base class abstract methods
  faiss::Index *CreateGPUIndex() override;
  int CreateSearchThread() override;
  int GPUThread() override;
  
  // Implement search base abstract methods  
  IVFFlatGPURetrievalParameters *CreateDefaultRetrievalParams(int default_nprobe) override;
  int GetRecallNum(IVFFlatGPURetrievalParameters *params, int k, bool enable_rerank) override;
  int GetNprobe(IVFFlatGPURetrievalParameters *params, int default_nprobe, size_t nlist) override;
};
```

## Search Flow

### 1. Search Request Processing

```mermaid
sequenceDiagram
    participant Client
    participant GammaIVFPQGPUIndex
    participant GPUSearchItem
    participant GPUThread
    participant FaissGPU
    
    Client->>GammaIVFPQGPUIndex: Search(n, x, k, distances, labels)
    GammaIVFPQGPUIndex->>GammaIVFPQGPUIndex: CommonSearch() common search logic
    GammaIVFPQGPUIndex->>GPUSearchItem: Create search item
    GammaIVFPQGPUIndex->>GPUSearchItem: Put in search_queue_
    
    loop GPU Processing
        GPUThread->>GPUSearchItem: Take from queue
        GPUThread->>FaissGPU: Batch search
        FaissGPU-->>GPUThread: Results
        GPUThread->>GPUSearchItem: Notify() completion
    end
    
    GPUSearchItem-->>GammaIVFPQGPUIndex: WaitForDone() wait for completion
    GammaIVFPQGPUIndex->>GammaIVFPQGPUIndex: ApplyFiltersAndCompute() apply filters
    GammaIVFPQGPUIndex-->>Client: Return final results
```

### 2. GPUSearchItem Class

The `GPUSearchItem` class encapsulates search requests for async processing:

```cpp
class GPUSearchItem {
public:
    GPUSearchItem(int n, const float *x, int k, float *dis, long *label, int nprobe);
    
    void Notify();        // Signal completion
    int WaitForDone();    // Wait for completion
    
    // Search parameters
    int n_, k_, nprobe_;
    const float *x_;
    float *dis_;
    long *label_;
    
private:
    std::condition_variable cv_;
    std::mutex mtx_;
    bool done_;
};
```

## Configuration Parameters

### Model Parameters (JSON)

#### IVFPQ Model Parameters
```json
{
    "ncentroids": 256,      // Number of clusters (IVF centroids)
    "nsubvector": 64,       // Number of PQ subvectors  
    "nbits_per_idx": 8,     // Bits per PQ code
    "metric_type": "L2"     // Distance metric: "L2" or "InnerProduct"
}
```

#### IVFFLAT Model Parameters
```json
{
    "ncentroids": 2048,     // Number of clusters (IVF centroids)
    "nprobe": 80,           // Default search clusters
    "metric_type": "L2",    // Distance metric: "L2" or "InnerProduct"
    "bucket_init_size": 1000,    // Initial bucket size
    "bucket_max_size": 1000000   // Maximum bucket size
}
```

### Retrieval Parameters (JSON)

#### IVFPQ Retrieval Parameters
```json
{
    "nprobe": 80,           // Number of clusters to search
    "recall_num": 100,      // Number of candidates to recall (supports reranking)
    "metric_type": "L2"     // Distance metric
}
```

#### IVFFLAT Retrieval Parameters
```json
{
    "nprobe": 80,               // Number of clusters to search
    "parallel_on_queries": true, // Whether to parallelize across queries
    "metric_type": "L2"         // Distance metric
}
```

### GPU Configuration

```cpp
faiss::gpu::GpuMultipleClonerOptions options;
options.indicesOptions = faiss::gpu::INDICES_64_BIT;
options.useFloat16CoarseQuantizer = false;
options.useFloat16 = true;                    // Use FP16 for memory efficiency
options.usePrecomputed = false;
options.reserveVecs = 0;
options.storeTransposed = true;
options.shard = true;                         // Enable multi-GPU sharding
options.shard_type = 1;                       // Modulo sharding
```

## Performance Optimizations

### 1. Batch Processing
- Groups multiple search requests for GPU efficiency
- Maximum batch size: `kMaxBatch = 200`
- Reduces GPU kernel launch overhead

### 2. Async Processing
- Non-blocking search API using `BlockingConcurrentQueue`
- Dedicated GPU threads for parallel processing
- Client threads wait only for their specific requests

### 3. Memory Optimizations
- **Float16 precision**: Reduces GPU memory usage by 50%
- **Transposed storage**: Optimizes memory access patterns
- **Pre-allocated buffers**: Reduces allocation overhead

### 4. Multi-GPU Support
- **Index sharding**: Distributes index across multiple GPUs
- **Load balancing**: Even distribution using modulo or range sharding
- **Parallel search**: Concurrent searches across GPU devices

## API Usage Examples

### 1. Basic Index Creation

#### IVFPQ GPU Index
```cpp
// Initialize IVFPQ GPU index
GammaIVFPQGPUIndex gpu_index;
std::string model_params = R"({
    "ncentroids": 256,
    "nsubvector": 64, 
    "nbits_per_idx": 8,
    "metric_type": "L2"
})";

Status status = gpu_index.Init(model_params, 10000);
```

#### IVFFLAT GPU Index
```cpp
// Initialize IVFFLAT GPU index
GammaIVFFlatGPUIndex gpu_index;
std::string model_params = R"({
    "ncentroids": 2048,
    "nprobe": 80,
    "metric_type": "L2",
    "bucket_init_size": 1000,
    "bucket_max_size": 1000000
})";

Status status = gpu_index.Init(model_params, 50000);
```

### 2. Search with Custom Parameters

#### IVFPQ Search (with reranking support)
```cpp
// Create IVFPQ retrieval parameters
std::string search_params = R"({
    "nprobe": 80,
    "recall_num": 100,
    "metric_type": "L2"
})";

RetrievalParameters *params = gpu_index.Parse(search_params);

// Perform search
std::vector<float> distances(k);
std::vector<int64_t> labels(k);

int result = gpu_index.Search(
    retrieval_context,
    n,                    // Number of query vectors
    query_vectors,        // Query data
    k,                    // Top-k results
    distances.data(),     // Output distances
    labels.data()         // Output labels
);
```

#### IVFFLAT Search (high precision)
```cpp
// Create IVFFLAT retrieval parameters
std::string search_params = R"({
    "nprobe": 80,
    "parallel_on_queries": true,
    "metric_type": "L2"
})";

RetrievalParameters *params = gpu_index.Parse(search_params);

// Perform search (returns exact results directly, no reranking needed)
int result = gpu_index.Search(
    retrieval_context, n, query_vectors, k, 
    distances.data(), labels.data()
);
```

### 3. Multi-GPU Setup

#### IVFPQ Multi-GPU Setup
```cpp
// Setup multiple GPU resources for IVFPQ
std::vector<faiss::gpu::StandardGpuResources *> resources;
std::vector<int> devices = {0, 1, 2, 3};  // Use 4 GPUs

for (int device : devices) {
    auto res = new faiss::gpu::StandardGpuResources();
    resources.push_back(res);
}

// Clone CPU IVFPQ index to multi-GPU
faiss::Index *gpu_index = gamma_index_cpu_to_gpu_multiple(
    resources, devices, cpu_ivfpq_index, &options
);
```

#### IVFFLAT Multi-GPU Setup
```cpp
// Setup multiple GPU resources for IVFFLAT
std::vector<faiss::gpu::StandardGpuResources *> resources;
std::vector<int> devices = {0, 1, 2, 3};  // Use 4 GPUs

for (int device : devices) {
    auto res = new faiss::gpu::StandardGpuResources();
    resources.push_back(res);
}

// Clone CPU IVFFLAT index to multi-GPU
faiss::Index *gpu_index = gamma_index_cpu_to_gpu_multiple(
    resources, devices, cpu_ivfflat_index, &options
);
```

## Error Handling

### Common Error Patterns

```cpp
// Check GPU availability
if (!faiss::gpu::getNumDevices()) {
    LOG(ERROR) << "No GPU devices available";
    return Status::IOError("GPU not available");
}

// Validate parameters
if (nprobe <= 0 || nprobe > nlist_) {
    LOG(ERROR) << "Invalid nprobe: " << nprobe;
    return Status::ParamError("Invalid nprobe parameter");
}

// Memory allocation checks
try {
    gpu_index_->search(n, x, k, distances, labels);
} catch (const std::exception &e) {
    LOG(ERROR) << "GPU search failed: " << e.what();
    return Status::IOError("GPU search error");
}
```

## Monitoring and Debugging

### Performance Metrics

```cpp
// Queue monitoring
size_t queue_size = id_queue_.size_approx();
LOG(INFO) << "GPU queue size: " << queue_size;

// Memory usage
long total_memory = gpu_index_->getMemoryUsage();
LOG(INFO) << "GPU memory usage: " << total_memory << " bytes";

// Search latency tracking
auto start = std::chrono::high_resolution_clock::now();
// ... perform search ...
auto end = std::chrono::high_resolution_clock::now();
auto duration = std::chrono::duration_cast<std::chrono::microseconds>(end - start);
LOG(INFO) << "Search latency: " << duration.count() << " μs";
```

### Debug Configuration

```cpp
// Enable verbose logging
options.verbose = true;

// GPU resource monitoring
for (auto &resource : resources_) {
    size_t free_mem, total_mem;
    resource->getMemoryInfo(&free_mem, &total_mem);
    LOG(INFO) << "GPU memory: " << free_mem << "/" << total_mem;
}
```

## Best Practices

### 1. Resource Management
- Always clean up GPU resources in destructors
- Use RAII patterns for automatic cleanup
- Monitor GPU memory usage to prevent OOM errors

### 2. Parameter Tuning
- **nprobe**: Start with 10% of ncentroids, tune based on recall/latency trade-off
- **batch_size**: Use larger batches for better GPU utilization
- **Float16**: Enable for memory-constrained scenarios

### 3. Multi-GPU Optimization
- Use modulo sharding for balanced load distribution
- Monitor individual GPU utilization
- Consider network topology for multi-node setups

### 4. Error Recovery
- Implement fallback to CPU index on GPU failures
- Add retry logic for transient GPU errors
- Use graceful degradation for partial GPU availability

## Architecture Improvements Summary

### Key Improvements in New Architecture

1. **Modular Design**: Introduced `GammaGPUIndexBase` and `GammaGPUSearchBase` base classes providing common GPU index functionality
2. **Multi-Index Type Support**: Now supports both IVFPQ and IVFFLAT GPU index types simultaneously
3. **Code Reuse**: Reduced duplicate code through templates and inheritance, improving maintainability
4. **Unified Search Interface**: `CommonSearch` method provides unified search logic with filter and reranking support
5. **Index Type Renaming**: Split "GPU" index type into "GPU_IVFPQ" and "GPU_IVFFLAT" for clearer functionality expression

### Migration Guide

#### Index Type Updates
- Old `"GPU"` index type has been renamed to `"GPU_IVFPQ"`
- New `"GPU_IVFFLAT"` index type added for high-precision search

#### Python SDK Updates
```python
# Old way
IndexType.GPU_IVFPQ = "GPU"

# New way
IndexType.GPU_IVFPQ = "GPU_IVFPQ"
```

## Dependencies

- **Faiss**: Core vector search library with GPU support
- **CUDA**: GPU computing platform
- **nlohmann/json**: JSON parsing library
- **moodycamel::BlockingConcurrentQueue**: High-performance concurrent queue

## Future Enhancements

1. **Dynamic GPU scaling**: Add/remove GPUs at runtime
2. **Memory optimization**: Implement GPU memory pooling
3. **Advanced sharding**: Support custom sharding strategies
4. **Monitoring integration**: Add Prometheus metrics
5. **Mixed precision**: Support for INT8 quantization
