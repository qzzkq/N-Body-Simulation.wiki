### Notes about GPU<br>
Any GPU includes:
- **CU** (computing unit) - a general computing element in GPU, that consists of _GPU's cores_

- _**Core**_ - cores apply to perform parallel computations, it's useful for rendering

- _**Memory**_ - GPUs memory include global, general, local and private memory to optimize data access

- _**Streaming multiprocessors**_ - for example, NVIDIA GPU architecture includes `SM`s that represents a general computing block for parallel computations. NVIDIA GPU consists of several streaming multiprocessors

#### Kinds of GPUs<br>
1. **_Integrated_** GPU: The integrated GPU and a CPU are located on the same chip, they use the same memory and other resources 
2. _**Specialized**_ GPU: it has its own resources and has high computing performance

> **_"The GPU is specialized for highly parallel computations and therefore designed such that more transistors are devoted to data processing rather than data caching and flow control"_** - the difference between GPUs and CPUs

When some program should be executed using GPU, it splitted on several threads and these threads are executed separately 

### Programming<br>
CUDA's software for parallel computations represents extensions for programming languages (C++ in out case)<br>

The CUDA-program has several steps: 
1. CPU copies its data into GPUs memory
2. CPU manages parallel execution
3. GPU performs parallel execution 
4. CPU copies results into its memory

https://docs.nvidia.com/cuda/cuda-c-programming-guide/# - this tutorial explains how to use CUDA's software in C++ 
