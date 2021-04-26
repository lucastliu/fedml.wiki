## What is Tensorflow?
"TensorFlow is an end-to-end open source platform for machine learning. It has a comprehensive, flexible ecosystem of tools, libraries and community resources that lets researchers push the state-of-the-art in ML and developers easily build and deploy ML powered applications." - [TF Homepage](https://www.tensorflow.org/)



View this [presentation](https://github.com/lucastliu/fedml/blob/main/tensorflow.pptx) for an overview of Tensorflow, Tensorflow Lite, and Tensorflow Lite Micro

## Tensorflow Types

[Tensorflow Federated](https://www.tensorflow.org/federated) allows for easier **simulation** of FedML systems.

[Tensorflow Lite](https://www.tensorflow.org/lite) is a more lightweight version useful for deploying on edge devices such as RPi or smartphones

[Tensorflow Lite Micro](https://www.tensorflow.org/lite/microcontrollers) pushes the limits of a lean **inference-only** version with minimal footprint


## Tensorflow and Federated Learning

Unfortunately, outside of simulation, Tensorflow does not currently support **on-device training** in their lite deployments, which would be very useful for a [Federated Learning](https://github.com/lucastliu/fedml/wiki/Federated-Learning) system. The ability to train on edge devices is a key component of an edge based FedML setup.

There is an offering named [Tensorflow Select](https://www.tensorflow.org/lite/guide/ops_select) that enables a custom TFLite build with increased feature set, and even custom operators. Mathematically, the operations required for training could be imported in this way, but fundamentally, **TFLite has no concept of training, since it is inference-only targeted**.

On the bright side, on-device training is on the [TFLite Roadmap](https://www.tensorflow.org/lite/guide/roadmap) as a future feature, and development of edge targeted applications is an active area of research.

## Benchmarking

Tensorflow includes a [benchmarking tool](https://github.com/tensorflow/benchmarks) which is useful for profiling in a standard and reproducible manner. This tool breaks down a given tf model's inference down to specific layers and operator types for in-depth analysis. Tensorflow also includes [official models](https://github.com/tensorflow/models/tree/master/official) to use when running benchmarks. [TensorBoard](https://www.tensorflow.org/tensorboard) is also a very powerful visualization tool for analysis of tf models.