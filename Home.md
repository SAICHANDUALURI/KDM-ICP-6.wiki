latent Dirichlet allocation (LDA) is a generative statistical model that allows sets of observations to be explained by unobserved groups that explain why some parts of the data are similar.

Here I had used the following 3 Hyperparameters to create Lda

1.eval_every :- Log perplexity is estimated every that many updates. Setting this to one slows down training by ~2x.

2.passes :– Number of passes through the corpus during training.

3.ns_conf :– Key word parameters propagated to gensim.utils.getNS() to get a Pyro4 Nameserved. Only used if distributed is set to True.

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/1.PNG)

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/2.PNG)

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/3.PNG)

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/4.PNG)

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/5.PNG)

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/6.PNG)

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/7.PNG)

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/8.PNG)

From the above output we can see the weight of the keywords. The weight represents the importance of keyword in that topic. From the first review we can see love=0.060.It is top keyword in first review. 

After Lda is done we will be calculating coherence score.    
Coherence score changes based on the values of hyperparameters. Below are the observations, I had found for different values of hyperparameters

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/Outputs.PNG)

From this i have observed that when eval_every is less coherence score gets increased.

**PYLDAVIS Visualization** - It is designed to help users with an interative web based visualization.

In this on the left side the circles represent the size of the topic and right hand side it shows the keywords and their weights in the topics.

case1:eval_every=30,passes=20,ns_conf=10

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/10.PNG)

case2:eval_every=3,passes=2,ns_conf=0.4

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/11.PNG)

case3:eval_every=0.7,passes=7,ns_conf=0.7

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/12.PNG)

case4:eval_every=1.8,passes=25,ns_conf=3.4

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/13.PNG)

case5:eval_every=50,passes=75,ns_conf=80

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/14.PNG)

case6:eval_every=48,passes=21,ns_conf=7.9

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/15.PNG)

case7:eval_every=2,passes=1,ns_conf=9

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/16.PNG)

case8:eval_every=3.7,passes=2,ns_conf=9.2

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/17.PNG)

case9:eval_every=5.4,passes=29,ns_conf=3.5

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/18.PNG)

case10:eval_every=56,passes=78,ns_conf=32

![](https://github.com/SAICHANDUALURI/KDM-ICP-6/blob/main/DOCUMENTS/19.PNG)

[Github](https://github.com/SAICHANDUALURI/KDM-ICP-6)

[Colab](https://colab.research.google.com/drive/1YPorYJ6V6HSKDE5GImzG2UgEzcgRKhvI#scrollTo=NhVHZAdYK7)

[Youtube](https://youtu.be/dOMhRXKdgcI)
