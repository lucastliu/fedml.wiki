## What is Federated Learning?

"A machine learning technique that trains an algorithm across multiple decentralized edge devices or servers holding local data samples, without exchanging them. This approach stands in contrast to traditional centralized machine learning techniques where all the local datasets are uploaded to one server, as well as to more classical decentralized approaches which often assume that local data samples are identically distributed.

Federated learning enables multiple actors to build a common, robust machine learning model without sharing data, thus allowing to address critical issues such as data privacy, data security, data access rights and access to heterogeneous data." 

-- [Federated Learning, Wikipedia](https://en.wikipedia.org/wiki/Federated_learning)

## Why Federated Learning?

Federated learning has several advantages over "traditional centralized machine learning."

Here are two popular advantages:

### Privacy

In FedML, edge devices do not share their private data samples. Instead, they influence an overarching model by various weight updating techniques. In this way, FedML seeks to build models that can benefit from everyone's data without directly exposing everyone's private data.

### Personalization

Rather than having a single global model that everyone uses, a FedML system may enable local devices to exert some degree of personalization, allowing for increased accuracy for each local edge device. Edge devices may still contribute to a global model, but have the freedom to further hone in on individual data.


## Types of Federated Learning

![learningtypes](https://github.com/lucastliu/fedml/blob/main/media/h_v_fed_ml.png)

As defined in [Federated Machine Learning: Concept and Applications, Q. Yang 2019](https://arxiv.org/abs/1902.04885), there are two important kinds of Federated Learning to consider:

**Horizontal Federated Learning**: Same feature space, different samples. Think of two banks, each with the same information types for each client (name, account balance, etc), but each bank has a set of different clients. Perhaps they would like to combine the information power of their respective client data to create a better machine learning model, but they would not like to actually reveal client data to each other.

**Vertical Federated Learning**: Same samples, different feature space. Think of a bank and a grocery store. Bank clients are also customers at the grocery store. The bank has financial information about each client. The grocery store also has data about these same people, but not the same features (perhaps they track purchase types, coupon usage, etc). The bank and grocery store would similarly like to work together to build a model that takes advantage of both data sources, without having to explicitly expose their own data to one another.

These two categories are not mutually exclusive. The aforementioned paper defines a mix of these two as "Transfer Learning."

#### Learn More

Please visit the [Papers](https://github.com/lucastliu/fedml/wiki/Papers) section of this wiki for a list of relevant papers for further reading.