# Vearch GPU索引架构

## 概述

Vearch的GPU索引实现提供了使用GPU加速的高性能向量搜索能力。该架构由两个主要组件组成：

1. **GPU索引克隆器** (`gamma_gpu_cloner.*`) - 处理CPU-GPU索引转换和多GPU分片
2. **GPU IVFPQ索引** (`gamma_index_ivfpq_gpu.*`) - 主要的GPU加速IVFPQ索引实现

## 架构图

```mermaid
graph TB
    subgraph "CPU端"
        A[GammaIVFPQIndex<br/>CPU索引] --> B[GammaToGpuClonerMultiple]
        C[搜索请求] --> D[GPUItem队列]
    end
    
    subgraph "GPU克隆层"
        B --> E[GPU资源管理器]
        B --> F[索引分片]
        F --> G[GPU设备 0]
        F --> H[GPU设备 1]
        F --> I[GPU设备 N]
    end
    
    subgraph "GPU搜索引擎"
        D --> J[GPU线程池]
        J --> K[批处理]
        K --> L[Faiss GPU搜索]
        L --> M[结果收集]
        G --> L
        H --> L
        I --> L
    end
    
    subgraph "结果处理"
        M --> N[重排序<br/>可选]
        N --> O[最终结果]
    end
    
    style A fill:#e1f5fe
    style G fill:#c8e6c9
    style H fill:#c8e6c9
    style I fill:#c8e6c9
    style O fill:#fff3e0
```

## 核心组件

### 1. GPU索引克隆器 (`gamma_gpu_cloner.*`)

#### 目的
将基于CPU的IVFPQ索引转换为GPU格式，并处理多GPU分布。

#### 关键类

```cpp
// 单设备CPU到GPU转换
struct GammaToGpuCloner : faiss::Cloner, GpuClonerOptions {
    StandardGpuResources *resources;
    int device;
    Index *clone_Index(const Index *index) override;
};

// 多设备CPU到GPU转换
struct GammaToGpuClonerMultiple : faiss::Cloner, GpuMultipleClonerOptions {
    std::vector<GammaToGpuCloner> sub_cloners;
    Index *clone_Index(const GammaIVFPQIndex *index);
    void copy_ivf_shard(const GammaIVFPQIndex *index_ivf, IndexIVF *idx2, long n, long i);
};
```

#### 分片策略
- **元素范围分片** (`SUBSET_TYPE_ELEMENT_RANGE`): 按ID范围分布向量
- **取模分片** (`SUBSET_TYPE_ID_MOD`): 使用取模操作分布向量

### 2. GPU IVFPQ索引 (`gamma_index_ivfpq_gpu.*`)

#### 目的
提供高性能向量搜索的主要GPU加速索引，支持异步处理。

#### 关键类

```cpp
class GammaIVFPQGPUIndex : public IndexModel {
public:
    // 核心方法
    Status Init(const std::string &model_parameters, int training_threshold);
    int Search(RetrievalContext *retrieval_context, int n, const uint8_t *x,
               int k, float *distances, int64_t *labels);
    int Indexing() override;
    
private:
    // GPU处理
    int GPUThread();
    faiss::Index *CreateGPUIndex();
    
    // 多GPU资源
    std::vector<faiss::gpu::StandardGpuResources *> resources_;
    std::vector<std::thread> gpu_threads_;
    
    // 搜索请求异步队列
    moodycamel::BlockingConcurrentQueue<GPUItem *> id_queue_;
};
```

## 搜索流程

### 1. 搜索请求处理

```mermaid
sequenceDiagram
    participant 客户端
    participant GammaIVFPQGPUIndex
    participant GPUItem
    participant GPU线程
    participant FaissGPU
    
    客户端->>GammaIVFPQGPUIndex: Search(n, x, k, distances, labels)
    GammaIVFPQGPUIndex->>GPUItem: 创建搜索项
    GammaIVFPQGPUIndex->>GPUItem: 放入队列
    
    loop GPU处理
        GPU线程->>GPUItem: 从队列取出
        GPU线程->>FaissGPU: 批量搜索
        FaissGPU-->>GPU线程: 返回结果
        GPU线程->>GPUItem: 通知完成
    end
    
    GPUItem-->>GammaIVFPQGPUIndex: 等待完成
    GammaIVFPQGPUIndex-->>客户端: 返回结果
```

### 2. GPUItem类

`GPUItem`类封装了用于异步处理的搜索请求：

```cpp
class GPUItem {
public:
    GPUItem(int n, const float *x, int k, float *dis, long *label, int nprobe);
    
    void Notify();  // 信号完成
    void Wait();    // 等待完成
    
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

```json
{
    "ncentroids": 256,      // 聚类数量（IVF中心点）
    "nsubvector": 64,       // PQ子向量数量
    "nbits_per_idx": 8,     // 每个PQ码的位数
    "metric_type": "L2"     // 距离度量："L2"或"InnerProduct"
}
```

### 检索参数 (JSON)

```json
{
    "nprobe": 80,           // 搜索的聚类数量
    "recall_num": 100,      // 召回的候选数量
    "metric_type": "L2"     // 距离度量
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

```cpp
// 初始化GPU索引
GammaIVFPQGPUIndex gpu_index;
std::string model_params = R"({
    "ncentroids": 256,
    "nsubvector": 64, 
    "nbits_per_idx": 8,
    "metric_type": "L2"
})";

Status status = gpu_index.Init(model_params, 10000);
```

### 2. 自定义参数搜索

```cpp
// 创建检索参数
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

### 3. 多GPU设置

```cpp
// 设置多个GPU资源
std::vector<faiss::gpu::StandardGpuResources *> resources;
std::vector<int> devices = {0, 1, 2, 3};  // 使用4个GPU

for (int device : devices) {
    auto res = new faiss::gpu::StandardGpuResources();
    resources.push_back(res);
}

// 将CPU索引克隆到多GPU
faiss::Index *gpu_index = gamma_index_cpu_to_gpu_multiple(
    resources, devices, cpu_index, &options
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
