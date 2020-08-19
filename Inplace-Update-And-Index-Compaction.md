# Background

Generally, update is implemented through delete+add, and delete is just marking deletion. When there are a large number of updates, a large amount of invalid data will be stored in the system, which brings two problems: 1. Waste of memory resources; 2. There are also a large number of invalid indexes in the inverted index, and the retrieval performance decreases with the number of updates. In order to solve these two problems, the inplace-update+compaction scheme was designed and implemented.

# Design Principles

1. For fixed-length data, directly overwrite the old value with the new value;
2. For variable length data, mark the old value as invalid, add new value, and do compaction regularly to clean up invalid old value

