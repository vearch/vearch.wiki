# Vearch GPU Index Architecture

## Overview

Vearch's GPU index implementation provides high-performance vector search capabilities using GPU acceleration. The architecture consists of two main components:

1. **GPU Index Cloner** (`gamma_gpu_cloner.*`) - Handles CPU-GPU index conversion and multi-GPU sharding
2. **GPU IVFPQ Index** (`gamma_index_ivfpq_gpu.*`) - Main GPU-accelerated IVFPQ index implementation

## Architecture Diagram

```mermaid
graph TB
    subgraph "CPU Side"
        A[GammaIVFPQIndex<br/>CPU Index] --> B[GammaToGpuClonerMultiple]
        C[Search Request] --> D[GPUItem Queue]
    end
    
    subgraph "GPU Cloner Layer"
        B --> E[GPU Resource Manager]
        B --> F[Index Sharding]
        F --> G[GPU Device 0]
        F --> H[GPU Device 1]
        F --> I[GPU Device N]
    end
    
    subgraph "GPU Search Engine"
        D --> J[GPU Thread Pool]
        J --> K[Batch Processing]
        K --> L[Faiss GPU Search]
        L --> M[Result Collection]
        G --> L
        H --> L
        I --> L
    end
    
    subgraph "Results"
        M --> N[Reranking<br/>Optional]
        N --> O[Final Results]
    end
    
    style A fill:#e1f5fe
    style G fill:#c8e6c9
    style H fill:#c8e6c9
    style I fill:#c8e6c9
    style O fill:#fff3e0
```

## Core Components

### 1. GPU Index Cloner (`gamma_gpu_cloner.*`)

#### Purpose
Converts CPU-based IVFPQ indexes to GPU format and handles multi-GPU distribution.

#### Key Classes

```cpp
// CPU to GPU conversion for single device
struct GammaToGpuCloner : faiss::Cloner, GpuClonerOptions {
    StandardGpuResources *resources;
    int device;
    Index *clone_Index(const Index *index) override;
};

// CPU to GPU conversion for multiple devices
struct GammaToGpuClonerMultiple : faiss::Cloner, GpuMultipleClonerOptions {
    std::vector<GammaToGpuCloner> sub_cloners;
    Index *clone_Index(const GammaIVFPQIndex *index);
    void copy_ivf_shard(const GammaIVFPQIndex *index_ivf, IndexIVF *idx2, long n, long i);
};
```

#### Sharding Strategy
- **Element Range Sharding** (`SUBSET_TYPE_ELEMENT_RANGE`): Distributes vectors by ID ranges
- **Modulo Sharding** (`SUBSET_TYPE_ID_MOD`): Distributes vectors using modulo operation

### 2. GPU IVFPQ Index (`gamma_index_ivfpq_gpu.*`)

#### Purpose
Main GPU-accelerated index providing high-performance vector search with async processing.

#### Key Classes

```cpp
class GammaIVFPQGPUIndex : public IndexModel {
public:
    // Core methods
    Status Init(const std::string &model_parameters, int training_threshold);
    int Search(RetrievalContext *retrieval_context, int n, const uint8_t *x,
               int k, float *distances, int64_t *labels);
    int Indexing() override;
    
private:
    // GPU processing
    int GPUThread();
    faiss::Index *CreateGPUIndex();
    
    // Multi-GPU resources
    std::vector<faiss::gpu::StandardGpuResources *> resources_;
    std::vector<std::thread> gpu_threads_;
    
    // Async queue for search requests
    moodycamel::BlockingConcurrentQueue<GPUItem *> id_queue_;
};
```

## Search Flow

### 1. Search Request Processing

```mermaid
sequenceDiagram
    participant Client
    participant GammaIVFPQGPUIndex
    participant GPUItem
    participant GPUThread
    participant FaissGPU
    
    Client->>GammaIVFPQGPUIndex: Search(n, x, k, distances, labels)
    GammaIVFPQGPUIndex->>GPUItem: Create search item
    GammaIVFPQGPUIndex->>GPUItem: Put in queue
    
    loop GPU Processing
        GPUThread->>GPUItem: Take from queue
        GPUThread->>FaissGPU: Batch search
        FaissGPU-->>GPUThread: Results
        GPUThread->>GPUItem: Notify completion
    end
    
    GPUItem-->>GammaIVFPQGPUIndex: Wait for completion
    GammaIVFPQGPUIndex-->>Client: Return results
```

### 2. GPUItem Class

The `GPUItem` class encapsulates search requests for async processing:

```cpp
class GPUItem {
public:
    GPUItem(int n, const float *x, int k, float *dis, long *label, int nprobe);
    
    void Notify();  // Signal completion
    void Wait();    // Wait for completion
    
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

```json
{
    "ncentroids": 256,      // Number of clusters (IVF centroids)
    "nsubvector": 64,       // Number of PQ subvectors  
    "nbits_per_idx": 8,     // Bits per PQ code
    "metric_type": "L2"     // Distance metric: "L2" or "InnerProduct"
}
```

### Retrieval Parameters (JSON)

```json
{
    "nprobe": 80,           // Number of clusters to search
    "recall_num": 100,      // Number of candidates to recall
    "metric_type": "L2"     // Distance metric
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

```cpp
// Initialize GPU index
GammaIVFPQGPUIndex gpu_index;
std::string model_params = R"({
    "ncentroids": 256,
    "nsubvector": 64, 
    "nbits_per_idx": 8,
    "metric_type": "L2"
})";

Status status = gpu_index.Init(model_params, 10000);
```

### 2. Search with Custom Parameters

```cpp
// Create retrieval parameters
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

### 3. Multi-GPU Setup

```cpp
// Setup multiple GPU resources
std::vector<faiss::gpu::StandardGpuResources *> resources;
std::vector<int> devices = {0, 1, 2, 3};  // Use 4 GPUs

for (int device : devices) {
    auto res = new faiss::gpu::StandardGpuResources();
    resources.push_back(res);
}

// Clone CPU index to multi-GPU
faiss::Index *gpu_index = gamma_index_cpu_to_gpu_multiple(
    resources, devices, cpu_index, &options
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
