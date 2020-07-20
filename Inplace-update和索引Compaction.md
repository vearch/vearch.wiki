# 背景
一般地，update是通过delete+add实现，而delete也只是标记删除。当用户存在大量更新时，系统中会保存大量的无效数据，这带来两个问题：1. 浪费内存资源；2. 倒排索引中也有大量无效索引，检索的性能随着update的次数下降。为了解决这两个问题，设计并实现了inplace-update+compaction的方案。

# 设计原则
1. 固定长度的数据，直接用新值覆盖旧值；
2. 变长数据，标记原有旧值为无效状态，增加新值，并定期做compaction，清理无效的旧值

# Profile中的实现
Profile中包括定长字段，比如Int、Long、Double等，以及string这种变长字段。
* 定长字段更新，则直接拷贝新值到字段存储地址，覆盖旧值。
* 如果更新的是string字段，有两种情况
  1. 新值的长度小于等于旧值，那说明旧值的空间能存放下新值，则直接将新值拷贝到旧值的地址，并更新字段s的长度；
  2. 新值的长度大于旧值，则拷贝新值到string字段内存块（str_mem）的尾部，然后更新string字段的地址偏移和长度
![profile_update.jpg](img/inplace-update/profile_update.jpg "图1")

# Raw vector中的实现
因为向量更新的时候维度是不会变的，所以向量的更新是直接覆盖旧值。但是向量更新后，需要重新建索引才能在搜索结果中生效，所以将更新的向量id push到一个队列中，实时索引线程从该队列中pop更新的向量id，然后计算索引，并添加到倒排索引中。
![vector_update.jpg](img/inplace-update/vector_update.jpg "图2")

# 倒排索引中的实现
更新倒排索引的时候，首先判断新索引所属的倒排桶new_bucket是否跟旧索引的old_bucket相同，如果是，则直接用新索引覆盖旧的索引；如果不是，则将新索引添加到new_buckt尾部，更新索引的桶号和位置偏移，并标记old_bucket中的旧索引为已删除（vid | 0x80000000）。
![index_update.jpg](img/inplace-update/index_update.jpg "图3")

Compaction按桶进行，具体步骤如下
1. 创建新的内存空间
2. 遍历桶内所有的vid，判断其是否标记为删除
3. 如果vid没有被删除，拷贝其索引到新的内存空间，并更新其位置偏移
![index_compaction.jpg](img/inplace-update/index_compaction.jpg "图4")

# 性能评测
## 测试环境
两台CPU机器，机器的配置：Intel(R) Xeon(R) CPU E5-2620 v4 @ 2.10GHz 32核，内存：64G
## 部署方式
* 机器1：master、router
* 机器2：ps
## 测试方法
将本文实现的版本，接下来都统一叫compact版，与之前的稳定版本v1.0.2进行对比测试。每个版本执行3次测试：1.add 30万文档；2.更新10次全量文档，相当于300万插入操作；3.更新30次全量文档，相当于900万插入操作。

建表语句：
```JSON
{
    "name":"space_re",
    "partition_num": 1,
    "replica_num": 1,
    "engine": {
        "name": "gamma",
        "index_size": 10000,
        "max_size": 20000000,
        "nprobe": 10,
    "metric_type": "InnerProduct",
    "ncentroids": 256,
    "nsubvector": 4
    },
    "properties": {
        "article_type": {
            "type": "string",
            "index": false
        },
        "article_vector": {
            "type": "vector",
            "dimension": 128
        }
    }
}
```


性能测试工具采用ab，测试的参数如下，param.json中是5个128维向量的批量查询
ab -n 100000 -c 80 -p param.json -T application/json http://ip:port/db_re/space_re/_msearch

# 测试结果及分析
由图5和图6可以看出，compact版在30万、300万和900万数据量的情况下，QPS稳定在1700，tp99稳定在141ms，而随着数据量的增加，v1.0.2版本的QPS明显下降，latency急剧上升。总结，本文实现的compact版本使检索性能不会随着update的数据增加而降低。

![qps.jpg](img/inplace-update/qps.jpg "图5")

![tp99.jpg](img/inplace-update/tp99.jpg "图6")