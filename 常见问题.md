# Vearch-QA

## 一、已解决问题

### 1、vearch在查询量突然增大的情况，偶尔会崩溃，崩溃时日志显示:   *libgomp: Thread creation failed: Resource temporarily unavailable, fatal error: unexpected signal during runtime execution.*进而程序异常退出。

A：经过排查服务器openmp库，发现服务器libgomp库版本为4.8.5-4，然而在编译gamma的服务器上libgomp版本为4.8.5-39，也就是说编译gamma时用的是新版库，部署到服务器上时链接了老库，且新老两库版本相差比较多，导致服务在高并发时崩溃。

libgomp向后兼容，用4.8.5-39编译出来的程序在4.8.5-4版本下运行可能崩溃，但反过来暂时没发现问题，该现象可以通过使用ab将并发量设置成20000来复现。

如何避免这种情况：

1）程序的编译可以放到部署机上编译，这样出问题的概率最低

2）如果编译的服务器和部署的服务器不是同一台服务器，那么需要将编译服务器的libgomp一同打包放到部署服务器

### 2、删除大量的key，会造成写阻塞吗？

​    A：不会有太大影响。

### 3、vearch怎么查看某个表空间下有多少特征值？

​    A：库和表可以类比 mysql中库、表概念，或者elasticsearch 中的index和type。可以从：查看健康状态返回值中获得，`curl -XGET  http://$master_server/_cluster/health`，`master_server`为服务器地址。

### 4、批量插入接口中每行json末尾加上换行符，这是接口要求的吗？这个是怎么实现的？我觉得应该定义一个新的 content-type, 而不是直接写 application/json。

​    A：服务端解析的时候按行解析，每一行是json字符串。所以参数需要构造成这种格式。目前这个格式参照的是比较流行的elasticsearch格式 https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-bulk.html。之后版本可以参考改进一下。

### 5、vearch中删除某个id ，再次插入该id，显示成功，但是查询该id时，提示'found': False, 这个是bug？使用的是github tags v0.3.0版本。

​     A：vearch使用的标记删除，实际并未真正删除，再次插入该id后标记并未去掉，所以会产生该问题。之后版本会修复该问题。

### 6、删除数据库的数据以后磁盘占用并没有减少？什么原因？

​    A：目前删除只是做标记删除，所以空间没有减少。真正的物理删除功能我们正在开发。

### 7、插入报错*'gamma create doc err code:[4294967295]'*？

​    A：插入doc数大于max size也会报错。

### 8、批量插入，一次最多允许插入多少条？我写一个很长的curl命令，大约2w行，执行时报： *insert_0.sh:1:insert_0.sh:curl:Argument list too long*。

​    A：不支持那么长的参数。建议批量插入量100、200、500、1000。可以启动多个客户端加快插入速度。

### 9、3亿256维数据，分片数量多少合适？最终系统性能和分区个数是怎样的关系？

​    A：一般一个服务器配置一个计算分片节点PS，每台机器上分配的数据量越少计算速度越快。3亿数据具体怎么分配，首先确定每台PS计算节点最多存储多少数据(ps节点服务器物理配置尽量相同或相似)，比如每台机器最多存储1亿数据，那么则至少需要3台机器使用3个分片。如果机器数量大于3，将分片数量设置为PS服务节点的数量，服务节点越多，每个节点的数据量越少，计算速度越快。

 每台服务器存储多少数据大概估算方法:1、特征磁盘存储，容量和磁盘大小有关，速度相对慢。2、特征内存存储，内存占用可以用特征转换为字节的大小再乘以20％。具体需要实际测试验证。

### 10、Linux下pip install vearch 出现 *“Could not find a version that satisfies the requirement vearch (from versions: )。 No matching distribution found for vearch”* 错误？

​    A：pip版本过低，升级pip。

### 11、提升QPS有什么方法？

​     A：建表的时候，`partition_num`指定分片数量，`replica_num`指定副本数量，在副本数量大于1的情况下，默认搜索主节点，可以在请求参数中加上`client_type=random`，使主从节点都可以接受查询请求。数据量比较大的情况下可以扩大分片数量，增加ps节点，缩小每个ps节点上的数据量减少计算，增加速度。

### 12、编译gpu版本的时候提示不能找到*cuda_runtime.h*，但是我`locate`这个文件的时候提示 */usr/local/cuda-10.0/include*里有这个文件，这个怎么解决？

​    A：`export CPLUS_INCLUDE_PATH =$CPLUS_INCLUDE_PATH:/usr/local/cuda/include/`

### 13、vearch的副本机制，如果`replica_num=1`，在存储数据时会把数据存储2份吗？

​    A：`replica_num=1`时数据存储1份，设置成2为存储2份。

### 14、插入数据时报错：*E0526 02:12:02.358861  30117 ps_space_service.go:659] [ERROR] client ps write doc error: process vectory err:[field:[embed] vector_length err ,schema is:[768] but input :[0]] m value:[[]]*。

​    A：插入时，有为空的特征。

### 15、master节点容器重启后，router节点获取不到master节点信息，查询显示*master server is not running*？

​    A：重新部署master后需要重启ps和router，ps和master需要重新注册。

### 16、带有过滤条件的搜索，搜索是怎么进行的？先从inverted index找到topk图片再根据条件过滤么？

​    A：除了gpu索引，都是先过滤出符合条件的图片，然后再从inverted index找到topk。

### 17、如何配置rocksDB做存储?

​    A：1）先下载并编译rocksdb；2）编译gamma之前，`export ROCKSDB HOME`目录。这样gamma就会动态链接上rocksdb的so。

### 18、向vearch 索引中写入20多W条数据后，重启服务后，索引中只剩下1w9多条数据，这个是因为什么原因？

​    A：1）.最新版持久化需要编译的时候指定rocksdb。2）.如果指定了rocksdb，避免连接到tcmalloc，目前还没在tcmalloc做完整的测试。你的情况应该是编译时没有指定rocksdb，结果连接到tcmalloc上了。

### 19、为何搜索出来的评分会大于1？

​    A：库中的向量没有norm归一化。

### 20、vearch支持faiss的二进制汉明距离和余弦相似度？

​    A：汉明距离支持。

### 21、*Accept error: accept tcp [::]:9001: accept4: too many open files; retrying in 5ms*？

​    A：系统文件句柄配置太少。

### 22、创建表的过程中。集群挂过一次。导致锁住5分钟。

​    A：1）.如果没数据就全部重新部署，重新部署一定要清历史数据。 2）. 用 “` curl $master:$port/clean_lock` ”，`master` 和`port`换成你的的地址和端口。锁被清空了。

### 23、vearch支持的模型与召回率？

​    A： 暂时支持五种模型：`IVFPQ`，`GPU`，`BINARYIVF`， `HNSW`，`FLAT`。`IVFPQ`一般召回95%左右，看数据情况；`HNSW`召回97%-99%，耗内存；`FLAT`暴力搜索能100%，但对性能有影响。

### 24、HNSW的建表参数？各参数的意义，以及对性能的影响？

​    A：`{`   

​            `"name":"ts_space",    "partition_num": 1,    "replica_num": 1,`    

​            `"engine": { "name": "gamma",   "index_size": 1,   "max_size": 20000000,   "retrieval_type": "HNSW",`  

​            `"retrieval_param": {  "metric_type": "L2",   "nlinks": 32,   "efSearch": 64,   "efConstruction": 40  }   },`    

​            `"properties": {   "img_url": {  "type": "string"  },  "feature": {  "type": "vector",   "dimension": 128,         	                      "store_type" : "Mmap"  }   }` 

​       `}`

​      `nlinks`：hnsw图每个节点的邻居数。`efConstruction`：构建图的参数，用来控制构建图的搜索的邻接点的次数。`efSearch`：搜索时候的参数，用来控制搜索的时候遍历的邻接点的次数。

​      其中`nlinks`、`efSearch`和`efConstruction`都是数值越大，搜索效果越好，但是相应的耗时会增加。

### 25、可以在一个vearch下建立多个不同参数的表吗?

​    A：可以

### 26、vearch支持实时索引，实时插入，实时查询吗？

​    A：支持

### 27、请问实时插入，索引的更新性能怎么样？

​    A：很快，都是无锁实现，十亿量级数据量，毫秒级更新，百万以数据量，更新延时应该基本可以忽略。

### 28、插入数据时错误？日志如下：

​     *E0702 14:52:28.842144  37842 handler_document.go:247] [ERROR]  type: [REPLACE] doc err :[raft is already shutdown.]*     

​     *runtime/debug.Stack(0xc0011a4a28, 0x409020, 0xc00097ef58)*

​               *...*

​               *...*

​               *...*

​     *E0702 14:52:28.849894  37842 raft_state_machine.go:158] [ERROR] partition[2] occur fatal error: raft[2] occur panic `error`: [[raft->persist][2] storage storeEntries err: [writeZ                  /export/Data/baud/datas/raft/2/000000000000054d-0000000001f016b2.log: no space left on device].]*

​     A：磁盘写满了。

### 29、`sudo docker run -p 8817:8817 -p 9001:9001 -v *$PWD/config/config.[toml:/vearch/config.toml](http://toml/vearch/config.toml) vearch/vearch:0.5.1 all*` ，直接就退出了，没有日志？

​     A：启动命令问题。

### 30、`“term“：{”field_name“：["100","200","300"]，”operator“：”or“}`，`operator`的参数可以是`not`吗？

​    A：`operator`的参数选项是`or`和`and`。

### 31、压测时gamma.log和master.log没报错，shell报错如下，服务器崩溃，

​     **goroutine 391 [IO wait, 5003 minutes]:*
​     *internal/poll.runtime_pollWait(0x7f4cd9c3f968, 0x72, 0x0)*
​     */data/rrjia/project/go/src/runtime/netpoll.go:203 +0x55*
​     *internal/poll.(*pollDesc).wait(0xc000c1e398, 0x72, 0x0, 0x0, 0x1520d63)*
​     /data/rrjia/project/go/src/*

​     创建1000个space。

​    A：space创建数量没上线，太多了，建议10个一下，否则浪费大量内存。可以加一个位置的字段，然后对位置的字段建索引，检索的时候按照位置去过滤就可以了，没必要建太多space的。

### 32、vearch gpu的索引存在哪里？

​    A：为了支持原地更新，新版本3.1，CPU版本索引dump关闭了，gpu索引本身不会dump，依赖的是CPU的dump。

### 33、编译gamma时候出现关于faiss的错误，但是已经编译了faiss，可能原因是？

​     A：使用旧版本的faiss，需要重新编译faiss。faiss的1.6.3gpu有bug。

### 34、在query语句中加入fiter语句搜索时，vearch返回"errors": "internal error"的错误？

​     A：建表时要filter的字段加上is_index: true。

### 35、master 启动失败?

错误日志：*"find local master failed:master's name:[%s] master's ip:[%s] and local master's name:[%s]"*

问题描述：用户在docker 容器启动vearch服务，配置master ip采用的物理机ip地址，导致master程序无法启动，找不到匹配的master配置。

A：master 配置文件的ip，一定要与启动的容器ip一致。如果出现上述问题，检查一下，是否master ip配置正确。

### 36、veach的检索过程？

A：各PS查询一个分片中的结果，router对各分片得到的结果进行汇总，和ES相似。

### 37、编译报错："error：‘DirectMap' in namespace 'faiss' does not name a type static void write_direct_map(const faiss::DirectMap *dm, faiss::IOWriter *f) {"

A：使用最新版本faiss，去掉env.sh文件中的第27行。  `git checkout v1.6.0`。

### 38、vearch服务停止时，是否会自动调用profile中的dump方法保存全量的标量原始数据？

A：停止服务时不会调用dump，可以通过配置设置dump时间间隔。

### 39、rpc是新增grpc接口了吗?

A：客户端tcp接口是grpc接口，rpc是router和ps之间调用服务。

### 40、vector使用ivfpq做索引时，如果查询条件包含其余字段的RangeFilter，这时候的算法是怎样的？因为ivfpq是通过聚类来做搜索的，如果RangeFilter过滤了大部分数据，感觉ivfpq搜索时会出问题吧。

A：不会出问题的，ivfpq在计算相似度前，会先判断doc是否被RangeFilter过滤掉，如果被过滤掉了，就不会计算该doc的相似度了，可以参见 https://github.com/vearch/gamma/blob/master/index/gamma_index_ivfpq.h:629

### 41、启动容器的时候报错，vearch知道有space，但找不到数据，显示数据为零。

A: 不同的版本之间的数据格式不同，不能之间加载。

### 42、docker启动vearch的数据持久化问题

说明：docker容器是无状态的，重启后之前的所有数据都消失了。

解决办法：docker提供了挂载物理机目录到容器的功能，具体参照：[http://www.dockerinfo.net/%e6%95%b0%e6%8d%ae%e5%8d%b7volumes](http://www.dockerinfo.net/数据卷volumes) 。通过该功能，挂载一个本地目录A 作为vearch config.toml中配置的data目录使用，这样vearch所有的数据其实都存放到目录A中了，重启docker容器的时候，通过重新挂载目录A，就能读取重启前的数据。

### 43、建表报错如下：

*{"code":550,"msg":"create partition err: create gamma table has err:[4294967294] "}*

A：内存过小。





## 二、待解决问题

### 1、gpu模式目前不支持flat。

​    A：后续可能会实现。

### 2、vearch中可以获取space中样本数目和id的列表吗？

​    A：目前不支持。

### 3、https://vearch.readthedocs.io/en/latest/use_op/op_doc.html#delete 文档里写的批量删除不工作，请问正确的批量删除JSON应该是什么呀？

​    A：目前暂时不支持，后续应该会有计划，可以使用单个删除或者根据查询删除。

### 4、API调用的介绍文档没有返回值介绍？

​    A：新版本会加。

### 5、批量插入，插入的数据中一部分是数据库存在的，插入的返回结果似乎都是一样的。有的就覆盖，没有的新建，返回结果中也都是成功。如果id在数据库中已存在，能否阻止这样的插入操作，只对不存在的id进行新建？

​    A：目前暂时不支持对已经存在的id再次插入时打标。

### 6、物理删除功能开发后，当前版本中标记删除部分可以兼容进行物理删除吗？

​    A：目前暂时不支持。

### 7、GPU不支持实时添加数据到索引，新增数据只有重建索引以后才生效。（重建索引：`curl -XPOST http://router_server/$db_name/$space_name/_forcemerge`）

​    A：不支持。gpu索引在创建索引后就可以搜索，后续的数据更新是CPU中执行的，通过forcemerge同步到GPU，期间是不影响查询。

### 8、建表时返回：{"*code":550,"msg":"revoke lease 6074074183416770188 error :context deadline exceeded*"}。这个是什么原因呢？

​    A：出现这个问题原因是master调用ps，ps调用gamma引擎接口超时造成的，后期会对创建表进行优化。

### 9、支持单字段更新吗？

​    A：不支持。

### 10、请问利用pythonSDK，写入引擎的检索后，程序运行结束，在硬盘生成了一些数据，如何从硬盘恢复索引呢？调用load方法，显示*No such file or directory: 'files/table.pickle'*错误。

​     A：需要手动调用dump，有些文件会先dump下来，比如特征，因为特征会比较大，等后面一起dump的话会比较耗时，因为之前python sdk设计的初衷是单机场景，一般考虑到的数据集大小是千万级别的，没有对亿级别的数据进行过测试，按照之前的使用经验，写的速度在5000条/s左右，如果量级比较大的话还是建议使用restful接口。

### 11、mmap版不支持load和lump。

​    A：不支持

### 12、对稀疏向量有支持和优化吗？

​    A：不支持

### 13、回调目前不支持？

​    A：不支持

### 14、vearch支持只保持索引，不保存原始向量？

​    A：不支持

### 15、vearch支持must_not过滤吗？

​    A：不支持

### 16、使用“retrieval_type”: "BINARYIVF"检索时返回的score不再是0-1的小数，设置min_score和max_score，返回值依然有之外的结果？而且返回的score也没有按照正 序或倒序排列？

​    A：BINARYIVF是汉明距离，完全相同的向量得分是0，但是这个版本的min_score和max_score还没生效，下一个版本会修复该问题，score的顺序是从小到大，最相似的在前面。

### 17、partition_num分片数量可以动态添加吗？

​    A：不支持

### 18、建表时确定的字段，插入数据和搜索时少传一个字段都会报错吗？

A、是