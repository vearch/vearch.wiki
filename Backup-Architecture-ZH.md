# Vearch 备份架构

## 概述

Vearch的备份系统提供了完整的数据备份和恢复解决方案，支持向量数据和元数据的持久化存储。该架构采用分布式设计，集成了S3兼容的对象存储，提供了灵活的备份策略和可靠的数据恢复机制。

核心组件包括：

1. **备份服务** (`backup_service.go`) - 提供备份和恢复的核心逻辑
2. **备份处理器** (`handler_admin.go`) - 处理分区级别的数据备份操作
3. **集群API** (`cluster_api.go`) - 提供HTTP API接口
4. **S3集成** - 使用MinIO客户端进行对象存储操作

## 架构图

```mermaid
graph TB
    subgraph "客户端层"
        A[HTTP客户端] --> B[备份API请求]
        A1[Python SDK] --> B
        A2[Go SDK] --> B
    end
    
    subgraph "Master节点"
        B --> C[cluster_api.go<br/>backupSpace/backupDb]
        C --> D[BackupService<br/>备份服务]
        D --> E[Schema备份<br/>元数据处理]
        D --> F[分区分发<br/>数据备份协调]
    end
    
    subgraph "备份命令类型"
        G[create - 创建备份]
        H[restore - 恢复备份]
        I[export - 导出数据]
        J[list - 列出备份]
    end
    
    subgraph "PS节点集群"
        F --> K[PS节点1<br/>BackupHandler]
        F --> L[PS节点2<br/>BackupHandler]
        F --> M[PS节点N<br/>BackupHandler]
        
        K --> N[分区数据备份]
        L --> O[分区数据备份]
        M --> P[分区数据备份]
    end
    
    subgraph "S3对象存储"
        Q[MinIO客户端] --> R[S3兼容存储]
        E --> Q
        N --> Q
        O --> Q
        P --> Q
        
        R --> S[备份数据结构<br/>cluster/backup/db/space/]
        R --> T[导出数据结构<br/>cluster/export/db/space/]
    end
    
    subgraph "备份数据类型"
        U[Schema文件<br/>*.schema]
        V[分区数据<br/>二进制文件]
        W[压缩文件<br/>*.zst]
        X[JSON导出<br/>文档数据]
    end
    
    style D fill:#e1f5fe
    style K fill:#f3e5f5
    style L fill:#f3e5f5
    style M fill:#f3e5f5
    style Q fill:#c8e6c9
    style R fill:#fff3e0
```

## 核心组件

### 1. 备份服务 (`BackupService`)

#### 主要职责
- 协调整个备份流程
- 管理Schema备份和恢复
- 处理S3客户端连接
- 分发任务到各个分区

#### 关键方法

```go
type BackupService struct {
    client *client.Client
}

// 主要备份方法
func (s *BackupService) BackupSpace(ctx context.Context, 
    dbService *DBService, spaceService *SpaceService, 
    configService *ConfigService, dbName, spaceName string, 
    req *entity.BackupSpaceRequest) (*entity.BackupSpaceResponse, error)

// Schema备份
func (s *BackupService) backupSchema(ctx context.Context, 
    dbName, spaceName string, backup *entity.BackupSpaceRequest) (*entity.BackupSpaceResponse, error)

// Schema恢复
func (s *BackupService) restoreSchema(ctx context.Context, 
    dbService *DBService, spaceService *SpaceService, 
    configService *ConfigService, dbName, spaceName string, 
    backup *entity.BackupSpaceRequest) (*entity.BackupSpaceResponse, error)
```

### 2. 备份处理器 (`BackupHandler`)

#### 主要职责
- 处理分区级别的数据备份
- 管理本地文件和S3的同步
- 执行数据压缩和解压缩
- 处理导出和恢复操作

#### 关键方法

```go
type BackupHandler struct {
    server *Server
}

// 创建备份
func (bh *BackupHandler) create(ctx context.Context, pid uint32, 
    backup *entity.BackupSpaceRequest, minioClient *minio.Client, 
    dbName, spaceName string, path string)

// 恢复备份
func (bh *BackupHandler) restore(ctx context.Context, pid uint32, 
    backup *entity.BackupSpaceRequest, minioClient *minio.Client, 
    dbName, spaceName string, path string)

// 导出数据
func (bh *BackupHandler) export(ctx context.Context, pid uint32, 
    backup *entity.BackupSpaceRequest, minioClient *minio.Client, 
    dbName string, path string)

// 同步备份文件
func (bh *BackupHandler) syncBackupFiles(ctx context.Context, 
    minioClient *minio.Client, bucketName, backupPath, s3Path string) error
```

### 3. S3路径构建器 (`S3PathBuilder`)

#### 主要职责
- 标准化S3对象路径
- 管理不同类型备份的路径结构
- 确保路径的一致性

```go
type S3PathBuilder struct {
    clusterName string
}

// 构建备份路径
func (b *S3PathBuilder) BuildBackupPath(dbName, spaceName string, 
    backupID, pid uint32) string

// 构建导出路径
func (b *S3PathBuilder) BuildExportPath(dbName, spaceName string, 
    backupID int, fileName string) string
```

## 备份流程

### 1. 创建备份流程

```mermaid
sequenceDiagram
    participant 客户端
    participant ClusterAPI
    participant BackupService
    participant PS节点
    participant S3存储
    
    客户端->>ClusterAPI: POST /backup/dbs/{db}/spaces/{space}
    ClusterAPI->>BackupService: BackupSpace(command="create")
    
    BackupService->>BackupService: 查询Space元数据
    BackupService->>S3存储: 备份Schema文件
    
    BackupService->>PS节点: 分发备份任务到各分区
    
    loop 每个分区
        PS节点->>PS节点: 创建本地备份
        PS节点->>S3存储: 上传分区数据
    end
    
    BackupService-->>ClusterAPI: 返回备份ID
    ClusterAPI-->>客户端: 备份完成响应
```

### 2. 恢复备份流程

```mermaid
sequenceDiagram
    participant 客户端
    participant ClusterAPI
    participant BackupService
    participant PS节点
    participant S3存储
    
    客户端->>ClusterAPI: POST /backup/dbs/{db}/spaces/{space}
    ClusterAPI->>BackupService: BackupSpace(command="restore")
    
    BackupService->>S3存储: 下载Schema文件
    BackupService->>BackupService: 验证分区目录完整性
    BackupService->>BackupService: 重建Space结构
    
    BackupService->>PS节点: 分发恢复任务到各分区
    
    loop 每个分区
        PS节点->>S3存储: 下载分区数据
        PS节点->>PS节点: 恢复本地数据
    end
    
    BackupService-->>ClusterAPI: 恢复完成
    ClusterAPI-->>客户端: 恢复成功响应
```

### 3. 导出数据流程

```mermaid
sequenceDiagram
    participant 客户端
    participant ClusterAPI
    participant BackupService
    participant PS节点
    participant S3存储
    
    客户端->>ClusterAPI: POST /backup/dbs/{db}/spaces/{space}
    ClusterAPI->>BackupService: BackupSpace(command="export")
    
    BackupService->>BackupService: 生成时间戳作为导出ID
    BackupService->>S3存储: 备份Schema文件到export路径
    
    BackupService->>PS节点: 分发导出任务到各分区
    
    loop 每个分区
        PS节点->>PS节点: 遍历所有文档
        PS节点->>PS节点: 压缩为zst格式
        PS节点->>S3存储: 上传压缩文件
    end
    
    BackupService-->>ClusterAPI: 返回导出ID
    ClusterAPI-->>客户端: 导出完成响应
```

## 数据结构

### 1. 备份请求结构

```go
type BackupSpaceRequest struct {
    Command  string      `json:"command,omitempty"`     // create/restore/export/list
    BackupID int         `json:"backup_id,omitempty"`   // 备份ID
    Part     PartitionID `json:"part"`                  // 分区ID映射
    S3Param  struct {
        Region     string `json:"region"`               // S3区域
        BucketName string `json:"bucket_name"`          // 存储桶名称
        EndPoint   string `json:"endpoint"`             // S3端点
        AccessKey  string `json:"access_key"`           // 访问密钥
        SecretKey  string `json:"secret_key"`           // 密钥
        UseSSL     bool   `json:"use_ssl"`              // 是否使用SSL
    } `json:"s3_param,omitempty"`
}

type BackupSpaceResponse struct {
    BackupID  int   `json:"backup_id,omitempty"`       // 单个备份ID
    BackupIDs []int `json:"backup_ids,omitempty"`      // 备份ID列表（list命令）
}
```

### 2. S3存储结构

#### 备份数据路径结构
```
bucket/
├── {cluster_name}/
    ├── backup/                    # 备份数据
    │   └── {db_name}/
    │       └── {space_name}/
    │           └── {backup_id}/
    │               ├── {space_name}.schema     # Schema文件
    │               ├── {partition_id_1}/       # 分区1数据
    │               ├── {partition_id_2}/       # 分区2数据
    │               └── ...
    └── export/                    # 导出数据
        └── {db_name}/
            └── {space_name}/
                └── {timestamp}/
                    ├── {space_name}.schema     # Schema文件
                    ├── {partition_id}_0.zst    # 压缩的JSON数据
                    ├── {partition_id}_1.zst
                    └── ...
```

## 配置参数

### 1. S3连接参数

```json
{
    "s3_param": {
        "region": "us-east-1",              // S3区域
        "bucket_name": "vearch-backup",     // 存储桶名称
        "endpoint": "s3.amazonaws.com",     // S3端点URL
        "access_key": "your_access_key",    // 访问密钥
        "secret_key": "your_secret_key",    // 密钥
        "use_ssl": true                     // 是否使用HTTPS
    }
}
```

### 2. 备份命令参数

#### 创建备份
```json
{
    "command": "create",
    "backup_id": 1,                         // 可选，自动生成
    "s3_param": { ... }
}
```

#### 恢复备份
```json
{
    "command": "restore",
    "backup_id": 1,                         // 必需，指定要恢复的备份
    "s3_param": { ... }
}
```

#### 导出数据
```json
{
    "command": "export",
    "s3_param": { ... }                     // backup_id自动生成为时间戳
}
```

#### 列出备份
```json
{
    "command": "list",
    "s3_param": { ... }
}
```

## API接口

### 1. 空间备份接口

```http
POST /backup/dbs/{db_name}/spaces/{space_name}
Content-Type: application/json

{
    "command": "create",
    "s3_param": {
        "bucket_name": "vearch-backup",
        "endpoint": "minio:9000",
        "access_key": "minioadmin",
        "secret_key": "minioadmin",
        "use_ssl": false
    }
}
```

**响应示例：**
```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "backup_id": 1
    }
}
```

### 2. 数据库备份接口

```http
POST /backup/dbs/{db_name}
Content-Type: application/json

{
    "command": "create",
    "s3_param": { ... }
}
```

此接口会备份数据库下的所有空间。

## 使用示例

### 1. Python SDK示例

```python
import requests
import os

# 备份配置
backup_config = {
    "command": "create",
    "s3_param": {
        "bucket_name": os.getenv("S3_BUCKET_NAME", "test"),
        "endpoint": os.getenv("S3_ENDPOINT", "minio:9000"),
        "access_key": os.getenv("S3_ACCESS_KEY", "minioadmin"),
        "secret_key": os.getenv("S3_SECRET_KEY", "minioadmin"),
        "use_ssl": False,
        "region": ""
    }
}

# 创建备份
def create_backup(router_url, db_name, space_name):
    url = f"{router_url}/backup/dbs/{db_name}/spaces/{space_name}"
    response = requests.post(url, json=backup_config, auth=(username, password))
    return response.json()

# 恢复备份
def restore_backup(router_url, db_name, space_name, backup_id):
    config = backup_config.copy()
    config["command"] = "restore"
    config["backup_id"] = backup_id
    
    url = f"{router_url}/backup/dbs/{db_name}/spaces/{space_name}"
    response = requests.post(url, json=config, auth=(username, password))
    return response.json()

# 导出数据
def export_data(router_url, db_name, space_name):
    config = backup_config.copy()
    config["command"] = "export"
    
    url = f"{router_url}/backup/dbs/{db_name}/spaces/{space_name}"
    response = requests.post(url, json=config, auth=(username, password))
    return response.json()

# 列出备份
def list_backups(router_url, db_name, space_name):
    config = backup_config.copy()
    config["command"] = "list"
    
    url = f"{router_url}/backup/dbs/{db_name}/spaces/{space_name}"
    response = requests.post(url, json=config, auth=(username, password))
    return response.json()
```

### 2. cURL示例

```bash
# 创建备份
curl -X POST "http://localhost:9001/backup/dbs/test_db/spaces/test_space" \
  -H "Content-Type: application/json" \
  -u "root:secret" \
  -d '{
    "command": "create",
    "s3_param": {
      "bucket_name": "vearch-backup",
      "endpoint": "minio:9000",
      "access_key": "minioadmin",
      "secret_key": "minioadmin",
      "use_ssl": false
    }
  }'

# 恢复备份
curl -X POST "http://localhost:9001/backup/dbs/test_db/spaces/test_space" \
  -H "Content-Type: application/json" \
  -u "root:secret" \
  -d '{
    "command": "restore",
    "backup_id": 1,
    "s3_param": {
      "bucket_name": "vearch-backup",
      "endpoint": "minio:9000",
      "access_key": "minioadmin",
      "secret_key": "minioadmin",
      "use_ssl": false
    }
  }'

# 导出数据
curl -X POST "http://localhost:9001/backup/dbs/test_db/spaces/test_space" \
  -H "Content-Type: application/json" \
  -u "root:secret" \
  -d '{
    "command": "export",
    "s3_param": {
      "bucket_name": "vearch-backup",
      "endpoint": "minio:9000",
      "access_key": "minioadmin",
      "secret_key": "minioadmin",
      "use_ssl": false
    }
  }'

# 列出备份
curl -X POST "http://localhost:9001/backup/dbs/test_db/spaces/test_space" \
  -H "Content-Type: application/json" \
  -u "root:secret" \
  -d '{
    "command": "list",
    "s3_param": {
      "bucket_name": "vearch-backup",
      "endpoint": "minio:9000",
      "access_key": "minioadmin",
      "secret_key": "minioadmin",
      "use_ssl": false
    }
  }'
```

## 性能优化

### 1. 并行处理
- **分区级并行**：每个分区独立备份，提高整体效率
- **异步操作**：使用goroutine进行异步文件操作
- **批量上传**：支持多文件并行上传到S3

### 2. 压缩优化
- **Zstandard压缩**：导出数据使用zst格式，提供高压缩比
- **流式处理**：边读取边压缩，减少内存占用
- **分块压缩**：大文件分块处理，控制内存使用

### 3. 增量同步
```go
// 强制上传模式正则表达式
const forceUploadPattern = `\.(log|sst|MANIFEST|CURRENT)$`

// 智能同步：只上传变更的文件
func (bh *BackupHandler) syncBackupFiles(ctx context.Context, 
    minioClient *minio.Client, bucketName, backupPath, s3Path string) error {
    // 比较本地文件和S3对象
    // 上传新增或修改的文件
    // 删除S3中多余的文件
}
```

### 4. 内存管理
- **流式读写**：避免将整个文件加载到内存
- **缓冲区复用**：重用读写缓冲区
- **及时清理**：完成操作后立即释放资源

## 监控和日志

### 1. 备份状态监控

```go
// 备份状态跟踪
type Server struct {
    backupStatus map[uint32]int  // 分区ID -> 备份状态
}

// 状态值定义
const (
    BackupStatusIdle    = 0  // 空闲
    BackupStatusRunning = 1  // 进行中
    BackupStatusError   = 2  // 错误
)
```

### 2. 日志记录

```go
// 关键操作日志
log.Info("backup schema success, file is [%s]", backupFileName)
log.Info("uploaded file to S3: %s", localPath)
log.Info("export completed successfully. Total documents: %d", total)
log.Error("failed to create minio client: %+v", err)
log.Error("failed to backup space: %+v", err)
```

### 3. 进度跟踪

```go
// 导出进度监控
func (bh *BackupHandler) export(ctx context.Context, ...) {
    total := 0
    part := 0
    
    for {
        // 处理文档
        total++
        
        // 定期报告进度
        if total%10000 == 0 {
            log.Info("exported %d documents so far", total)
        }
    }
    
    log.Info("export completed successfully. Total documents: %d", total)
}
```

## 错误处理

### 1. 常见错误类型

```go
// S3连接错误
if err != nil {
    err = fmt.Errorf("failed to create minio client: %+v", err)
    log.Error(err)
    return res, err
}

// 空间重复错误
_, err = mc.QuerySpaceByName(ctx, dbID, spaceName)
if err == nil {
    err = fmt.Errorf("space duplicate")
    return res, err
}

// 分区数量不匹配错误
if len(partitionDirs) != partitionNum {
    err = fmt.Errorf("S3 partition directory count %d does not match schema partition count %d",
        len(partitionDirs), partitionNum)
    return res, err
}
```

### 2. 重试机制

```go
// 文件上传重试
func uploadWithRetry(minioClient *minio.Client, bucketName, objectName, filePath string, maxRetries int) error {
    for i := 0; i < maxRetries; i++ {
        _, err := minioClient.FPutObject(ctx, bucketName, objectName, filePath,
            minio.PutObjectOptions{ContentType: "application/octet-stream"})
        if err == nil {
            return nil
        }
        
        log.Warn("upload failed, retrying (%d/%d): %v", i+1, maxRetries, err)
        time.Sleep(time.Duration(i+1) * time.Second)
    }
    return fmt.Errorf("upload failed after %d retries", maxRetries)
}
```

### 3. 数据一致性检查

```go
// 备份完整性验证
func (s *BackupService) validateBackup(ctx context.Context, backup *entity.BackupSpaceRequest, 
    space *entity.Space) error {
    // 检查Schema文件存在性
    // 验证分区目录完整性
    // 确认文件大小合理性
    return nil
}
```

## 最佳实践

### 1. 备份策略
- **定期备份**：建议建立定期备份计划
- **增量备份**：对于大数据集，考虑增量备份策略
- **多地备份**：重要数据应备份到多个区域

### 2. 恢复验证
- **测试恢复**：定期测试备份的可恢复性
- **数据验证**：恢复后验证数据完整性
- **性能测试**：确认恢复后的性能表现

### 3. 存储管理
- **生命周期管理**：设置S3对象的生命周期策略
- **访问控制**：严格控制备份数据的访问权限
- **成本优化**：根据访问频率选择合适的存储类型

### 4. 安全考虑
```json
{
    "s3_param": {
        "access_key": "使用IAM角色而非硬编码密钥",
        "secret_key": "使用密钥管理服务",
        "use_ssl": true,                    // 始终使用HTTPS
        "region": "选择合规的数据中心区域"
    }
}
```

## 故障排除

### 1. 常见问题

**S3连接失败**
```bash
# 检查网络连通性
telnet minio-server 9000

# 验证凭据
aws s3 ls s3://bucket-name --endpoint-url=http://minio-server:9000
```

**备份不完整**
```bash
# 检查分区状态
curl -X GET "http://localhost:9001/dbs/test_db/spaces/test_space" -u "root:secret"

# 查看备份状态日志
grep "backup" /var/log/vearch/ps.log
```

**恢复失败**
```bash
# 验证备份文件存在
aws s3 ls s3://bucket/cluster/backup/db/space/1/ --recursive

# 检查Schema文件完整性
aws s3 cp s3://bucket/cluster/backup/db/space/1/space.schema /tmp/
cat /tmp/space.schema | jq .
```

### 2. 调试工具

```bash
# 启用详细日志
export VEARCH_LOG_LEVEL=DEBUG

# 监控备份进度
watch -n 5 'curl -s -X GET "http://localhost:9001/dbs/test_db/spaces/test_space" -u "root:secret" | jq .data.partitions[].backup_status'

# 检查S3存储使用情况
aws s3api list-objects-v2 --bucket vearch-backup --prefix cluster/backup/ --query 'sum(Contents[].Size)'
```

## 依赖项

- **MinIO客户端**：S3兼容的对象存储客户端
- **Zstandard**：高性能压缩库
- **Go Context**：异步操作和超时控制
- **JSON序列化**：Schema和配置的序列化

## 未来增强

1. **增量备份**：支持基于时间戳的增量备份
2. **备份加密**：添加客户端加密支持
3. **多云支持**：支持AWS S3、Azure Blob、Google Cloud Storage
4. **备份验证**：自动验证备份文件的完整性
5. **备份压缩**：优化备份文件的压缩算法
6. **自动清理**：基于策略的旧备份自动清理
7. **跨集群备份**：支持跨Vearch集群的备份和恢复

## 总结

Vearch的备份架构提供了一个完整、可靠、高性能的数据备份解决方案。通过分布式处理、S3集成和灵活的命令系统，用户可以轻松地保护其向量数据和元数据。该架构支持多种备份模式，满足不同场景的需求，为企业级应用提供了强有力的数据保护能力。
