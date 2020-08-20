# Background
 Now, the `JSON` protocol used in the communication between router and PS will reduce the performance of the whole link in the service. In addition, we optimize the code architecture and reduce the code redundancy.

# Optimization	
## Communication Protocol
1. Change `msgpack` and `JSON` protocol to `protobuf` used in the communication between router and PS;
2. Using `protobuf` instead of `JSON` protocol ;
## Parameter Parsing when Inserting and Searching
1. Move the operation of parameter parsing from PS to router when inserting; 
2. Move the operation of parameter parsing from PS to router when searching; 
# Design
## The Communication between Router and PS

![](./img/router-ps-en.png)

## Refactoring Process between Router and PS

![](./img/vearch-router-ps-en.png)