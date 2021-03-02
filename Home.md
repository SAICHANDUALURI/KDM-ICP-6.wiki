Welcome to the KDM-ICP-6 wiki! 
Topic modelling refers to the task of identifying topics that best describes a set of documents. These topics will only emerge during the topic modelling process. And one popular topic modelling technique is known as Latent Dirichlet Allocation.LDA imagines a fixed set of topics. Each topic represents a set of words. And the goal of LDA is to map all the documents to the topics in a way, such that the words in each document are mostly captured by those imaginary topics.
Coherence- A set of statements or facts is said to be coherent, if they support each other. Thus, a coherent fact set can be interpreted in a context that covers all or most of the facts.
Here I had used the following 3 parameters
1.eval_every :- Log perplexity is estimated every that many updates. Setting this to one slows down training by ~2x.
2.passes :– Number of passes through the corpus during training.
3.ns_conf :– Key word parameters propagated to gensim.utils.getNS() to get a Pyro4 Nameserved. Only used if distributed is set to True.
[Github](https://github.com/SAICHANDUALURI/KDM-ICP-6)
[Colab](https://colab.research.google.com/drive/1YPorYJ6V6HSKDE5GImzG2UgEzcgRKhvI#scrollTo=NhVHZAdYK7)
[Youtube](https://youtu.be/dOMhRXKdgcI)