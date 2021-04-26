# What is Federated Learning?

"A machine learning technique that trains an algorithm across multiple decentralized edge devices or servers holding local data samples, without exchanging them. This approach stands in contrast to traditional centralized machine learning techniques where all the local datasets are uploaded to one server, as well as to more classical decentralized approaches which often assume that local data samples are identically distributed.

Federated learning enables multiple actors to build a common, robust machine learning model without sharing data, thus allowing to address critical issues such as data privacy, data security, data access rights and access to heterogeneous data." -- [Federated Learning, Wikipedia](https://en.wikipedia.org/wiki/Federated_learning)

## Types of Federated Learning

![learningtypes](https://github.com/lucastliu/fedml/blob/main/media/h_v_fed_ml.png)

As defined in [Federated Machine Learning: Concept and Applications, Q. Yang 2019](https://arxiv.org/abs/1902.04885), there are two important kinds of Federated Learning to consider:

Horizontal Federated Learning: Same feature space, different samples. Think of two banks, each with the same information types for each client (name, account balance, etc), but each bank has a set of different clients. Perhaps they would like to combine the information power of their respective data to create a better machine learning model, but they would not like to actually reveal client data to each other.