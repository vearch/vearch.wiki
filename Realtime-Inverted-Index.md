# Introduction
In online services, users generally continuously perform add, delete, and update operations. As a core data structure of IVFPQ, the inverted index in Vearch (InvertedList) must support the feature of real-time update to meet the needs of users. The specific requirements are: support for dynamically adding, deleting, and updating indexes to the inverted index, and cannot affect search (read) requests that are also using the same inverted index.

Faiss's inverted index does not support real-time updates by nature, so it cannot be used directly. Vearch developed a real-time inverted index based on Faiss's inverted index to meet the needs of users for real-time updates.

Note: This article mainly introduces the real-time addition of the real-time inverted index. For the real-time update and deletion of the index, please refer to the article "Inplace-update And Index compaction", which is not repeated here.

# Implementation plan
The Vearch real-time inverted index is based on the single-threaded update mechanism of the Vearch system itself, combined with the following two technologies to support the feature of real-time addition.

1. Bucket length update based on atomic counter.
2. Bucket dynamic expansion based on delayed free.

# Atomic counter
The Vearch real-time inverted index is divided into multiple buckets, and each bucket has an atomic counter to record the length. When the update thread adds an index, the atomic counter is increased only after all operations are performed. When the search thread reads the index, it first reads the atomic counter, gets the current length of the bucket, and then only reads the indexes within the length range. In this way, if the search request gets the latest counter value, the new index will take effect immediately; if the old counter value is obtained, there will be no problem, the new index will take effect in the next search request. Therefore, the problem of adding indexes in real time is solved.

# Delayed free
After user continue to insert indexes into the bucket, the memory allocated for bucket initialization may be insufficient, and more memory space needs to be allocated. So，this leads to another question, how to replace the original memory space with the newly allocated memory space when the search request is still reading the original memory area.

Next, we will introduce the application of delayed free in Bucket dynamic expansion, see Figure 1. After the bucket space is insufficient, the real-time inverted index will allocate a new memory space twice the size of the existing space. Then copy all indexes in the old space to the new space. Set the bucket address to the address of the new space. At this point, the new memory space has taken effect, and all reading and writing are performed in the new memory space. But moments before updating the bucket address to the new address, there may be a search request to get the old memory address, so after the new memory address takes effect, the old memory address cannot be free immediately. Vearch real-time inverted index will wait a short period of time (default 1 second) before freeing the old memory address.

Obviously, the delayed free mentioned above is based on an assumption that search requests are all very fast, generally in milliseconds. If the search takes a long time, you can appropriately increase the waiting time for delayed free.

![delay_free](img/rt-inverted-list/delay_free.jpg "图1")