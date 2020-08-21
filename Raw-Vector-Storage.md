# Introduction
Vearch raw vector storage is divided into three versions: MemoryOnly, Mmap and RockDB. The MemoryOnly version is a pure memory version, all raw vectors are stored in memory. The Mmap version stores the raw vector in a disk file, and then maps the content of the file to the memory address space through mmap system calls. The RocksDB version is based on the RocksDB open source database, which stores all the raw vectors in the underlying RocksDB database.

# Advantages and disadvantages analysis
|media type| version |advantages |disadvantages|
|---|---|---|---|
|memory	|MemoryOnly	|Sequential and random access performance are both high | High memory usage, small amount of raw vectors (single machine tens of millions)|
|disk	|Mmap	|Only occupy a small amount of memory buffer, large amount of raw vectors (single machine 100 million), does not rely on third-party libraries | Random access performance is low, currently does not support inplace-update|
|	|RocksDB	|Only occupy a small amount of memory buffer, large amount of raw vectors (single machine 100 million) | Random access performance is low, rely on third-party libraries |

# MemoryOnly
The MemoryOnly version stores the raw vector in a continuous memory space and supports random access to the raw vector according to vector_id.

The old version of MemoryOnly allocates a large enough continuous memory space at one time when it is initialized, which brings two problems: 1. The maximum capacity of the raw vector is fixed at the time of initialization (max size), and it cannot be dynamically expanded later; 2. Generally speaking, the amount of business data grows slowly, and most of the memory cannot be used for a long period of time, which wastes memory space.

The new version of MemoryOnly uses a segmented continuous storage scheme, the specific scheme is shown in the figure below. It is mainly to segment the memory space, each segment stores a fixed number of original vectors (such as 1 million), and the segment is still a continuous memory. During initialization, only one segment 0 is created. When segment 0 is full, segment 1 is allocated, and segments are sequentially added as needed. In this way, a solution to allocate memory on demand is realized, which solves the above two problems. And the new version still retains the feature of random access to the raw vector, but before random access, segment_id and offset need to be calculated by vector_id. The specific calculation method is as follows, where segment_size is the size of each segment.

1. segment_id = vector_id / segment_size
2. offset = vector_id % segment_size

![memory_only_raw_vector.jpg](img/raw-vector/memory_only_raw_vector.jpg "picture 1")

# Mmap
The Mmap version is a disk version of the raw vector storage solution developed by Vearch. It does not rely on any third-party libraries or packages, and is available out of the box. The business scenario it mainly solves is: the memory capacity is limited, the data volume is particularly large (100 million), and it is not sensitive to the performance of random access to the raw vector.

The scheme implemented by the Mmap version is shown below. When inserting the raw vector, the raw vector is first inserted into the high-speed circular buffer queue in the memory, and then the asynchronous thread flushes the raw vector to the disk file by batches. The purpose of this is to use batch writes to reduce disk io and improve write performance, thereby improving the performance of inserting raw vectors.

When the system is initialized, the disk file is mapped to a (logical) memory address through the mmap system call, so that the raw vector can be accessed through the memory address. Remarks: mmap does not read all the raw vectors into the memory, but through continuous loading and paging to access files that exceed the size of the physical memory. For details, see the implementation of mmap.

![mmap_raw_vector.jpg](img/raw-vector/mmap_raw_vector.jpg "picture 2")

# RocksDB
The RocksDB version, like the Mmap version, also uses disks to solve the problem of limited memory capacity. The difference is that the bottom layer of the RocksDB version uses the third-party library RocksDB to store the raw vectors.

During initialization, create a RocksDB database db_

When inserting a vector, format the vector_id as a string rowkey, and then call the put interface of RocksDB to insert the rowkey and the raw vector (value) into db_

When reading the vector, the vector_id is also formatted as a string rowkey, and then the get interface of RocksDB is called to get the raw vector from db_