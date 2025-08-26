# Vearch GPU索引架构

## 概述

Vearch的GPU索引实现提供了使用GPU加速的高性能向量搜索能力。该架构采用模块化设计，包含以下核心组件：

1. **GPU索引基础架构** (`gamma_gpu_index_base.h`, `gamma_gpu_search_base.h`) - 提供通用的GPU索引基类和搜索框架
2. **GPU索引克隆器** (`gamma_gpu_cloner.*`) - 处理CPU-GPU索引转换和多GPU分片，支持IVFPQ和IVFFLAT
3. **GPU IVFPQ索引** (`gamma_index_ivfpq_gpu.*`) - GPU加速的IVFPQ索引实现
4. **GPU IVFFLAT索引** (`gamma_index_ivfflat_gpu.*`) - GPU加速的IVFFLAT索引实现

## 架构图

```mermaid
graph TB
    subgraph "CPU端"
        A[GammaIVFPQIndex<br/>CPU IVFPQ索引] --> B[GammaToGpuClonerMultiple]
        A1[GammaIndexIVFFlat<br/>CPU IVFFLAT索引] --> B
        C[搜索请求] --> D[GPUSearchItem队列]
    end
    
    subgraph "GPU基础架构层"
        E[GammaGPUIndexBase<br/>GPU索引基类]
        F[GammaGPUSearchBase<br/>GPU搜索基类]
        E --> F
    end
    
    subgraph "GPU克隆层"
        B --> G[GPU资源管理器]
        B --> H[索引分片]
        H --> I[GPU设备 0]
        H --> J[GPU设备 1]
        H --> K[GPU设备 N]
    end
    
    subgraph "GPU索引实现"
        F --> L[GammaIVFPQGPUIndex]
        F --> M[GammaIVFFlatGPUIndex]
        L --> N[IVFPQ GPU搜索<br/>支持重排序]
        M --> O[IVFFLAT GPU搜索<br/>高精度]
    end
    
    subgraph "GPU搜索引擎"
        D --> P[GPU线程池]
        P --> Q[批处理]
        Q --> R[Faiss GPU搜索]
        R --> S[结果收集]
        I --> R
        J --> R
        K --> R
    end
    
    subgraph "结果处理"
        S --> T[过滤器应用]
        T --> U[重排序<br/>IVFPQ可选]
        U --> V[最终结果]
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

## 核心组件

### 1. GPU索引基础架构

#### GPU索引基类 (`gamma_gpu_index_base.h`)

提供所有GPU索引的通用基础功能：

```cpp
// GPU搜索项基类
class GPUSearchItem {
 public:
  GPUSearchItem(int n, const float *x, int k, float *dis, long *label, int nprobe);
  void Notify();    // 通知搜索完成
  int WaitForDone(); // 等待搜索完成
  
  // 搜索参数
  int n_, k_, nprobe_;
  const float *x_;
  float *dis_;
  long *label_;
};

// GPU检索参数基类
class GPURetrievalParametersBase : public RetrievalParameters {
 public:
  int Nprobe() const;
  void SetNprobe(int nprobe);
};

// GPU索引基类模板
template <typename CPUIndexType>
class GammaGPUIndexBase : public IndexModel {
 protected:
  virtual faiss::Index *CreateGPUIndex() = 0;
  virtual int CreateSearchThread() = 0;
  virtual int GPUThread() = 0;
  
  // GPU资源管理
  std::vector<StandardGpuResources *> resources_;
  moodycamel::BlockingConcurrentQueue<GPUSearchItem *> search_queue_;
};
```

#### GPU搜索基类 (`gamma_gpu_search_base.h`)

提供通用的搜索功能和过滤器支持：

```cpp
template <typename CPUIndexType, typename GPURetrievalParamsType>
class GammaGPUSearchBase : public GammaGPUIndexBase<CPUIndexType> {
 protected:
  // 通用搜索实现，支持过滤器和重排序
  int CommonSearch(RetrievalContext *retrieval_context, int n, const uint8_t *x,
                   int k, float *distances, long *labels, int default_nprobe,
                   size_t nlist, bool enable_rerank = false);
  
  // 子类需要实现的抽象方法
  virtual GPURetrievalParamsType *CreateDefaultRetrievalParams(int default_nprobe) = 0;
  virtual int GetRecallNum(GPURetrievalParamsType *params, int k, bool enable_rerank) = 0;
  virtual int GetNprobe(GPURetrievalParamsType *params, int default_nprobe, size_t nlist) = 0;
};
```

### 2. GPU索引克隆器 (`gamma_gpu_cloner.*`)

#### 目的
将基于CPU的索引转换为GPU格式，并处理多GPU分布。现已支持IVFPQ和IVFFLAT两种索引类型。

#### 关键类

```cpp
// 单设备CPU到GPU转换
struct GammaToGpuCloner : faiss::Cloner, GpuClonerOptions {
    StandardGpuResources *resources;
    int device;
    Index *clone_Index(const Index *index) override;
    Index *clone_Index(const GammaIVFPQIndex *index);      // IVFPQ专用
    Index *clone_Index(const GammaIndexIVFFlat *index);    // IVFFLAT专用
};

// 多设备CPU到GPU转换
struct GammaToGpuClonerMultiple : faiss::Cloner, GpuMultipleClonerOptions {
    std::vector<GammaToGpuCloner> sub_cloners;
    
    // IVFPQ相关方法
    Index *clone_Index(const GammaIVFPQIndex *index);
    void copy_ivf_shard(const GammaIVFPQIndex *index_ivf, IndexIVF *idx2, long n, long i);
    Index *clone_Index_to_shards(const GammaIVFPQIndex *index);
    
    // IVFFLAT相关方法
    Index *clone_Index(const GammaIndexIVFFlat *index);
    void copy_ivf_shard(const GammaIndexIVFFlat *index_ivf, IndexIVF *idx2, long n, long i);
    Index *clone_Index_to_shards(const GammaIndexIVFFlat *index);
};

// 支持的转换函数
faiss::Index *gamma_index_cpu_to_gpu(StandardGpuResources *resources,
                                     int device, const GammaIVFPQIndex *index,
                                     const GpuClonerOptions *options = nullptr);

faiss::Index *gamma_index_cpu_to_gpu(StandardGpuResources *resources,
                                     int device, const GammaIndexIVFFlat *index,
                                     const GpuClonerOptions *options = nullptr);

faiss::Index *gamma_index_cpu_to_gpu_multiple(
    std::vector<StandardGpuResources *> &resources, std::vector<int> &devices,
    const GammaIVFPQIndex *index,
    const GpuMultipleClonerOptions *options = nullptr);

faiss::Index *gamma_index_cpu_to_gpu_multiple(
    std::vector<StandardGpuResources *> &resources, std::vector<int> &devices,
    const GammaIndexIVFFlat *index,
    const GpuMultipleClonerOptions *options = nullptr);
```

#### 分片策略
- **元素范围分片** (`SUBSET_TYPE_ELEMENT_RANGE`): 按ID范围分布向量
- **取模分片** (`SUBSET_TYPE_ID_MOD`): 使用取模操作分布向量

### 3. GPU IVFPQ索引 (`gamma_index_ivfpq_gpu.*`)

#### 目的
提供高性能向量搜索的GPU加速IVFPQ索引，支持异步处理和重排序。

#### 关键类

```cpp
class GPURetrievalParameters : public GPURetrievalParametersBase {
 public:
  int RecallNum();
  void SetRecallNum(int recall_num);
  
 private:
  int recall_num_;  // 召回数量，支持重排序
};

class GammaIVFPQGPUIndex 
    : public GammaGPUSearchBase<GammaIVFPQIndex, GPURetrievalParameters> {
 public:
  Status Init(const std::string &model_parameters, int training_threshold) override;
  int Search(RetrievalContext *retrieval_context, int n, const uint8_t *x,
             int k, float *distances, int64_t *labels);
  
 protected:
  // 实现基类抽象方法
  faiss::Index *CreateGPUIndex() override;
  int CreateSearchThread() override;
  int GPUThread() override;
  
  // 实现搜索基类抽象方法
  GPURetrievalParameters *CreateDefaultRetrievalParams(int default_nprobe) override;
  int GetRecallNum(GPURetrievalParameters *params, int k, bool enable_rerank) override;
  int GetNprobe(GPURetrievalParameters *params, int default_nprobe, size_t nlist) override;
};
```

### 4. GPU IVFFLAT索引 (`gamma_index_ivfflat_gpu.*`)

#### 目的
提供高性能向量搜索的GPU加速IVFFLAT索引，相比IVFPQ具有更高的精度。

#### 关键类

```cpp
class IVFFlatGPURetrievalParameters : public GPURetrievalParametersBase {
 public:
  bool ParallelOnQueries() const;
  void SetParallelOnQueries(bool parallel_on_queries);
  
 private:
  bool parallel_on_queries_;  // 是否在查询间并行
};

class GammaIVFFlatGPUIndex
    : public GammaGPUSearchBase<GammaIndexIVFFlat, IVFFlatGPURetrievalParameters> {
 public:
  Status Init(const std::string &model_parameters, int training_threshold) override;
  int Search(RetrievalContext *retrieval_context, int n, const uint8_t *x,
             int k, float *distances, long *labels);
  
 protected:
  // 实现基类抽象方法
  faiss::Index *CreateGPUIndex() override;
  int CreateSearchThread() override;
  int GPUThread() override;
  
  // 实现搜索基类抽象方法  
  IVFFlatGPURetrievalParameters *CreateDefaultRetrievalParams(int default_nprobe) override;
  int GetRecallNum(IVFFlatGPURetrievalParameters *params, int k, bool enable_rerank) override;
  int GetNprobe(IVFFlatGPURetrievalParameters *params, int default_nprobe, size_t nlist) override;
};
```

## 搜索流程

### 1. 搜索请求处理

```mermaid
sequenceDiagram
    participant 客户端
    participant GammaIVFPQGPUIndex
    participant GPUSearchItem
    participant GPU线程
    participant FaissGPU
    
    客户端->>GammaIVFPQGPUIndex: Search(n, x, k, distances, labels)
    GammaIVFPQGPUIndex->>GammaIVFPQGPUIndex: CommonSearch() 通用搜索逻辑
    GammaIVFPQGPUIndex->>GPUSearchItem: 创建搜索项
    GammaIVFPQGPUIndex->>GPUSearchItem: 放入search_queue_
    
    loop GPU处理
        GPU线程->>GPUSearchItem: 从队列取出
        GPU线程->>FaissGPU: 批量搜索
        FaissGPU-->>GPU线程: 返回结果
        GPU线程->>GPUSearchItem: Notify()通知完成
    end
    
    GPUSearchItem-->>GammaIVFPQGPUIndex: WaitForDone()等待完成
    GammaIVFPQGPUIndex->>GammaIVFPQGPUIndex: ApplyFiltersAndCompute()应用过滤器
    GammaIVFPQGPUIndex-->>客户端: 返回最终结果
```

### 2. GPUSearchItem类

`GPUSearchItem`类封装了用于异步处理的搜索请求：

```cpp
class GPUSearchItem {
public:
    GPUSearchItem(int n, const float *x, int k, float *dis, long *label, int nprobe);
    
    void Notify();    // 信号完成
    int WaitForDone(); // 等待完成
    
    // 搜索参数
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

## 配置参数

### 模型参数 (JSON)

#### IVFPQ模型参数
```json
{
    "ncentroids": 256,      // 聚类数量（IVF中心点）
    "nsubvector": 64,       // PQ子向量数量
    "nbits_per_idx": 8,     // 每个PQ码的位数
    "metric_type": "L2"     // 距离度量："L2"或"InnerProduct"
}
```

#### IVFFLAT模型参数
```json
{
    "ncentroids": 2048,     // 聚类数量（IVF中心点）
    "nprobe": 80,           // 默认搜索聚类数
    "metric_type": "L2",    // 距离度量："L2"或"InnerProduct"
    "bucket_init_size": 1000,    // 桶初始大小
    "bucket_max_size": 1000000   // 桶最大大小
}
```

### 检索参数 (JSON)

#### IVFPQ检索参数
```json
{
    "nprobe": 80,           // 搜索的聚类数量
    "recall_num": 100,      // 召回的候选数量（支持重排序）
    "metric_type": "L2"     // 距离度量
}
```

#### IVFFLAT检索参数
```json
{
    "nprobe": 80,               // 搜索的聚类数量
    "parallel_on_queries": true, // 是否在查询间并行
    "metric_type": "L2"         // 距离度量
}
```

### GPU配置

```cpp
faiss::gpu::GpuMultipleClonerOptions options;
options.indicesOptions = faiss::gpu::INDICES_64_BIT;
options.useFloat16CoarseQuantizer = false;
options.useFloat16 = true;                    // 使用FP16提高内存效率
options.usePrecomputed = false;
options.reserveVecs = 0;
options.storeTransposed = true;
options.shard = true;                         // 启用多GPU分片
options.shard_type = 1;                       // 取模分片
```

## 性能优化

### 1. 批处理
- 将多个搜索请求分组以提高GPU效率
- 最大批处理大小：`kMaxBatch = 200`
- 减少GPU内核启动开销

### 2. 异步处理
- 使用`BlockingConcurrentQueue`的非阻塞搜索API
- 专用GPU线程进行并行处理
- 客户端线程仅等待其特定请求

### 3. 内存优化
- **Float16精度**：减少50%的GPU内存使用
- **转置存储**：优化内存访问模式
- **预分配缓冲区**：减少分配开销

### 4. 多GPU支持
- **索引分片**：在多个GPU之间分布索引
- **负载均衡**：使用取模或范围分片的均匀分布
- **并行搜索**：跨GPU设备的并发搜索

## API使用示例

### 1. 基本索引创建

#### IVFPQ GPU索引
```cpp
// 初始化IVFPQ GPU索引
GammaIVFPQGPUIndex gpu_index;
std::string model_params = R"({
    "ncentroids": 256,
    "nsubvector": 64, 
    "nbits_per_idx": 8,
    "metric_type": "L2"
})";

Status status = gpu_index.Init(model_params, 10000);
```

#### IVFFLAT GPU索引
```cpp
// 初始化IVFFLAT GPU索引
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

### 2. 自定义参数搜索

#### IVFPQ搜索（支持重排序）
```cpp
// 创建IVFPQ检索参数
std::string search_params = R"({
    "nprobe": 80,
    "recall_num": 100,
    "metric_type": "L2"
})";

RetrievalParameters *params = gpu_index.Parse(search_params);

// 执行搜索
std::vector<float> distances(k);
std::vector<int64_t> labels(k);

int result = gpu_index.Search(
    retrieval_context,
    n,                    // 查询向量数量
    query_vectors,        // 查询数据
    k,                    // Top-k结果
    distances.data(),     // 输出距离
    labels.data()         // 输出标签
);
```

#### IVFFLAT搜索（高精度）
```cpp
// 创建IVFFLAT检索参数
std::string search_params = R"({
    "nprobe": 80,
    "parallel_on_queries": true,
    "metric_type": "L2"
})";

RetrievalParameters *params = gpu_index.Parse(search_params);

// 执行搜索（直接返回精确结果，无需重排序）
int result = gpu_index.Search(
    retrieval_context, n, query_vectors, k, 
    distances.data(), labels.data()
);
```

### 3. 多GPU设置

#### IVFPQ多GPU设置
```cpp
// 设置多个GPU资源用于IVFPQ
std::vector<faiss::gpu::StandardGpuResources *> resources;
std::vector<int> devices = {0, 1, 2, 3};  // 使用4个GPU

for (int device : devices) {
    auto res = new faiss::gpu::StandardGpuResources();
    resources.push_back(res);
}

// 将CPU IVFPQ索引克隆到多GPU
faiss::Index *gpu_index = gamma_index_cpu_to_gpu_multiple(
    resources, devices, cpu_ivfpq_index, &options
);
```

#### IVFFLAT多GPU设置
```cpp
// 设置多个GPU资源用于IVFFLAT
std::vector<faiss::gpu::StandardGpuResources *> resources;
std::vector<int> devices = {0, 1, 2, 3};  // 使用4个GPU

for (int device : devices) {
    auto res = new faiss::gpu::StandardGpuResources();
    resources.push_back(res);
}

// 将CPU IVFFLAT索引克隆到多GPU
faiss::Index *gpu_index = gamma_index_cpu_to_gpu_multiple(
    resources, devices, cpu_ivfflat_index, &options
);
```

## 错误处理

### 常见错误模式

```cpp
// 检查GPU可用性
if (!faiss::gpu::getNumDevices()) {
    LOG(ERROR) << "没有可用的GPU设备";
    return Status::IOError("GPU不可用");
}

// 验证参数
if (nprobe <= 0 || nprobe > nlist_) {
    LOG(ERROR) << "无效的nprobe: " << nprobe;
    return Status::ParamError("无效的nprobe参数");
}

// 内存分配检查
try {
    gpu_index_->search(n, x, k, distances, labels);
} catch (const std::exception &e) {
    LOG(ERROR) << "GPU搜索失败: " << e.what();
    return Status::IOError("GPU搜索错误");
}
```

## 监控和调试

### 性能指标

```cpp
// 队列监控
size_t queue_size = id_queue_.size_approx();
LOG(INFO) << "GPU队列大小: " << queue_size;

// 内存使用
long total_memory = gpu_index_->getMemoryUsage();
LOG(INFO) << "GPU内存使用: " << total_memory << " 字节";

// 搜索延迟跟踪
auto start = std::chrono::high_resolution_clock::now();
// ... 执行搜索 ...
auto end = std::chrono::high_resolution_clock::now();
auto duration = std::chrono::duration_cast<std::chrono::microseconds>(end - start);
LOG(INFO) << "搜索延迟: " << duration.count() << " μs";
```

### 调试配置

```cpp
// 启用详细日志
options.verbose = true;

// GPU资源监控
for (auto &resource : resources_) {
    size_t free_mem, total_mem;
    resource->getMemoryInfo(&free_mem, &total_mem);
    LOG(INFO) << "GPU内存: " << free_mem << "/" << total_mem;
}
```

## 最佳实践

### 1. 资源管理
- 始终在析构函数中清理GPU资源
- 使用RAII模式进行自动清理
- 监控GPU内存使用以防止OOM错误

### 2. 参数调优
- **nprobe**：从ncentroids的10%开始，基于召回率/延迟权衡进行调整
- **batch_size**：使用较大的批次以获得更好的GPU利用率
- **Float16**：在内存受限场景中启用

### 3. 多GPU优化
- 使用取模分片实现平衡负载分布
- 监控各个GPU利用率
- 考虑多节点设置的网络拓扑

### 4. 错误恢复
- 在GPU故障时实现CPU索引回退
- 为瞬态GPU错误添加重试逻辑
- 对部分GPU可用性使用优雅降级

## 架构改进总结

### 新架构的主要改进

1. **模块化设计**：引入了`GammaGPUIndexBase`和`GammaGPUSearchBase`基类，提供通用的GPU索引功能
2. **多索引类型支持**：现在同时支持IVFPQ和IVFFLAT两种GPU索引类型
3. **代码重用**：通过模板和继承减少了重复代码，提高了可维护性
4. **统一的搜索接口**：`CommonSearch`方法提供了统一的搜索逻辑，支持过滤器和重排序
5. **索引类型重命名**：将"GPU"索引类型拆分为"GPU_IVFPQ"和"GPUIVF_FLAT"，更清晰地表达功能

### 迁移指南

#### 索引类型更新
- 旧的`"GPU"`索引类型已更名为`"GPU_IVFPQ"`
- 新增`"GPUIVF_FLAT"`索引类型用于高精度搜索

#### Python SDK更新
```python
# 旧方式
IndexType.GPU_IVFPQ = "GPU"

# 新方式
IndexType.GPU_IVFPQ = "GPU_IVFPQ"
```

## 依赖项

- **Faiss**：支持GPU的核心向量搜索库
- **CUDA**：GPU计算平台
- **nlohmann/json**：JSON解析库
- **moodycamel::BlockingConcurrentQueue**：高性能并发队列

## 未来增强

1. **动态GPU扩展**：运行时添加/删除GPU
2. **内存优化**：实现GPU内存池
3. **高级分片**：支持自定义分片策略
4. **监控集成**：添加Prometheus指标
5. **混合精度**：支持INT8量化
