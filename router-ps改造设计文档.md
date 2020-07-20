# 背景
 router客户端提供insert和search服务整条调用链性能较差，整体耗时较大。引擎gamma端性能较好，通过排查发现router和ps中使用了大量的json序列化和反序列化影响了整体性能，此外流程调用过于冗长，好多功能没有使用，增加了代码阅读复杂度，例如支持多库多表的查询，目前只有一库一表查询。此外插入数据以及搜索条件数据解析都在ps端，由于ps端主要是gamma引擎使用cpu和内存较高，数据解析也会占用cpu，影响gamma引擎计算。
# 优化内容	
## 通信协议更改
1. router调用ps用的是rpcx 服务框架，该协议用的是msgpack，修改成protobuf
2. json修改成protobuf
## 插入数据和查询参数解析
1. 插入数据在router端进行解析并把数据赋值到pb
2. 查询参数在router端进行解析并把数据赋值到pb
## 减少ps的逻辑
1. ps端只负责调用gamma引擎api，其他逻辑放到router
2. 返回给客户端数据在router端拼装
## 调用新gamma引擎api
1. 插入数据的pb赋值给新gamma引擎api的入参
2. 查询参数的pb赋值给新gamma引擎api的入参
# 设计方案
## router与ps交互模块

![](./img/router与ps交互模块.png)

## router与ps重构流程

![](./img/vearch重构router与ps交互.png)