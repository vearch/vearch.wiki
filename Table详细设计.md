## 整体结构
正排索引按行存放在内存中，定长字段和变长字段分别在两个内存块存储，整体结构如下
 ![](./img/table/profile_structure.png)

## 正排支持的类型

名称|长度bit|是否定长
----|-------|------
INT|32|是
LONG|64|是
FLOAT|32|是
DOUBLE|64|是
STRING|64+16+str_len|否

正排索引使用整块内存存储，程序启动时根据max_size和doc_size申请内存，max_size为最大文档数，doc_size为定长字段的doc大小，doc使用行存储，每个doc长度固定，根据docid可以直接取出doc，变长string存储在独立的空间，doc中存放string的起始位置和长度

## 插入doc
根据max_docid找到最后大的docid，max_docid*doc_size即为该doc的插入位置，插入该doc，max_docid加1

## 查找doc
根据docid*doc_size计算出内存偏移量，取出doc，读取doc中变长字段的起始位置和长度，读出变长字段的内容
## 删除doc
在engine中采用标记删除，正排无需操作
