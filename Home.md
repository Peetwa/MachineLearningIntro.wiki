# Welcome To Machine Learning with Keras
## CPU Installation
1. I would recommend installing an [Anaconda Distribution of Python](https://www.anaconda.com/distribution/#download-section) 

2. Switch to Python 3.6.7

`conda install python=3.6.7`

3. Python Packages

`pip install tensorflow`

`pip install keras`

## GPU Installation

### Python Install

1. **windows python 3.6.8:** https://www.python.org/ftp/python/3.6.8/python-3.6.8.exe

2. **macos python 3.6.8:** https://www.python.org/ftp/python/3.6.8/python-3.6.8-macosx10.9.pkg

### Software Requirements

[NVIDIA® GPU drivers](https://www.nvidia.com/drivers) —CUDA 10.0 requires 410.x or higher.

[CUDA® Toolkit](https://developer.nvidia.com/cuda-zone) —TensorFlow supports CUDA 10.0 (TensorFlow >= 1.13.0)

*  [cuDNN Installation Guide](https://docs.nvidia.com/deeplearning/sdk/cudnn-install/index.html)

[CUPTI](http://docs.nvidia.com/cuda/cupti/) ships with the CUDA Toolkit.

[cuDNN SDK](https://developer.nvidia.com/cudnn) (>= 7.4.1)

(Optional) [TensorRT 5.0](https://docs.nvidia.com/deeplearning/sdk/tensorrt-install-guide/index.html) to improve latency and throughput for inference on some models.

### Tensorflow
`pip install tensorflow-gpu`

## Getting Started
### Read
https://towardsdatascience.com/machine-learning-for-beginners-d247a9420dab

### Code Along
https://www.tensorflow.org/tutorials/keras/basic_classification

**Follow my repo example for reading in data and organizing it for training I recommend downloading your own images and organize them into folders**

https://github.com/Peetwa/SnakeClassifier


***

# Concepts

## Data Generators
### Why do we use them?
When working with really large data sets it is not always possible to load it all into memory. Data generators allow us to 
