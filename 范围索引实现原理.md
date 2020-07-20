
## 背景
本文主要讲述vearch的范围索引实现原理，vearch在建表的时候，支持对非向量字段建立范围索引，当Vearch进行向量搜索时，会先调用范围过滤，将符合过滤条件的doc输出成bitmap，供下一步向量搜索使用。

## 关键概念
1.LSM树，将对数据的修改增量保存在内存中，达到指定大小限制之后批量把数据flush到磁盘中，磁盘中树定期可以做merge操作，合并成一棵大树，以优化读性能，范围索引基于LSM树开发。
2.稀疏节点和稠密节点：范围索引的存储方式分为两种，稀疏节点采用数组实现，存储重复性不高的字段，稠密节点采用bitmap实现，存储重复性高的字段。
3.稀疏节点和稠密节点可以相互转换，当稠密节点字段数据密度降低到阈值后，将转化为稀疏节点，稀疏节点密度到达阈值后，将转化为稠密节点。
4.字节序，范围索引存储的节点按照大端序存储，所以数值类型需要由小端序转化为大端序，字符串类型则不用转化。
5.数值类型索引用来做范围查询，字符串类型索引又称为标签索引，用来做单点查询
## 创建范围索引
`int AddField(int field, enum DataType field_type)`
## 插入字段数据

为了不阻塞主线程插入操作，范围索引的插入为异步插入
### 稠密字段存储模型
 
稠密节点采用bitmap存储docid，1个字节最多可以存储8个docid，按照64进行对齐，在插入的过程中，如果数据密度(max – min) / size < 0.08，则该节点会转化为稀疏节点
### 稀疏字段存储模型
 
稀疏节点采用数组存储docid，capacity为数组的容量，size为数组的元素个数，在插入的过程中，如果数据密度(max – min) / size > 0.1，则该节点会转化为稠密节点

稀疏节点和稠密节点相互转化的密度为0.1和0.08，之所以设置成不一样，是为了防止插入过程中两者频繁转化
### 范围过滤
 
### 单个条件节点结果求并

```
BM_OPERATE_TYPE *op_data_dst = (BM_OPERATE_TYPE *)bitmap;
BM_OPERATE_TYPE *op_data_ori = (BM_OPERATE_TYPE *)data;
int offset = (min - min_aligned) / op_len;
for (int j = 0; j < (max - min + 1) / op_len; ++j) {
  op_data_dst[j + offset] |= op_data_ori[j];
}
```

范围过滤最终输出的结果为一个bitmap，如果要合并的结果为稠密节点，则该节点存储的也是bitmap，设置操作步长为sizeof(BM_OPERATE_TYPE) * 8，BM_OPERATE_TYPE为long，所以实际步长为8 * 8 = 64，即每次为64个元素复制，由于该循环内容很简单，编译器O3级优化，该for循环会自动展开，每个CPU周期能对大量元素进行复制

### 多个条件结果求交
```
for (int i = 0; i < j; ++i) {
  if (i == shortest_idx) {
    continue;
  }
  char *data = results[i].Ref();
  BM_OPERATE_TYPE *op_data_ori = (BM_OPERATE_TYPE *)data;
  int min = results[i].MinAligned();
  int max = results[i].MaxAligned();

  if (min < min_doc) {
    int offset = (min_doc - min) / op_len;
    if (max > max_doc) {
      for (int k = 0; k < (max_doc - min_doc + 1) / op_len; ++k) {
        op_data_dst[k] &= op_data_ori[k + offset];
      }
    } else {
      for (int k = 0; k < (max - min_doc + 1) / op_len; ++k) {
        op_data_dst[k] &= op_data_ori[k + offset];
      }
    }
  } else {
    int offset = (min - min_doc) / op_len;
    if (max > max_doc) {
      for (int k = 0; k < (max_doc - min_doc + 1) / op_len; ++k) {
        op_data_dst[k + offset] &= op_data_ori[k];
      }
    } else {
      for (int k = 0; k < (max - min_doc + 1) / op_len; ++k) {
        op_data_dst[k + offset] &= op_data_ori[k];
      }
    }
  }
}
```
多个结果求交时，先选取最短的bitmap，然后依此与其他bitmap进行就交，操作步长为64，注意结果对齐
## 删除元素
### 稠密节点删除元素
直接在bitmap执行unset即可

### 稀疏节点删除元素
遍历数组，找到该节点，将后面的节点依次覆盖前面的节点
