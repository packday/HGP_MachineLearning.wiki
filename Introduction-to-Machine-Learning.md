## What is Machine Learning?


#### Definition
Arthur Samuel defines ML as “the field of study that gives computers the ability to learn without being explicitly programmed.”

Tom Mitchell defines ML as “[a] computer program is said to learn from experience E with respect to some class of tasks T and performance measure P, if its performance at tasks in T, as measured by P, improves with experience E.”

## Designing a Learning Problem
Example: playing checkers.<br> 
T = the task of playing checkers.<br>
E = the experience of playing many games of checkers against itself<br>  
P = the percent of games won in the world tournament.<br>

The goal of any Machine Learning problem as stated in the given definition is to improve the performance over some task given enough experience. The components of a ML problem are stated above; the first step in formulating a problem is to define the **target function**, what exactly do you want the model to learn. Next comes characterizing the experience for the model, which is a set of data that is separated into a training set and a testing set. In the context of Supervised Learning where the correct answer or desired label is also supplied with the data point. The chosen model is fed <X, Y> value pairs from the training set, and then evaluated on the test set. The performance measure is how well the model learned the target function. This is indicated by how well the model can generalize during the testing phase. 

**Selecting a Target Function**
This step is a major design choice, the Target Function determines exactly what type of knowledge will be learned and how this will be used by the by performance program. How the function is represented involves weighing tradeoffs. On one hand, we wish to choose a very expressive model (the type of learning algorithm), which determines what type of things that can be learned. The more expressive and complex the model, the more complex tasks that can be learned. The tradeoff is that more data is needed to train more complex models.

![Curse of Dimensionality](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwiNl-y__ZrVAhVBMZoKHaEiCFcQjRwIBw&url=https%3A%2F%2Fhaifengl.wordpress.com%2F2016%2F02%2F29%2Fthere-is-no-big-data-in-machine-learning%2F&psig=AFQjCNHoKRH3IruHbmzZ2Pz24Fz4NpfoGg&ust=1500747293114267)

### Supervised Learning vs. Unsupervised Learning
**Unsupervised Learning**

You are given a dataset but do not have an idea of what the output will be. In some cases relationships are determined to “cluster” variables together. In other cases, unsupervised learning is used to separate things in a chaotic environment.

Clustering Example: Taking a list of NBA player data and stats and grouping players that do similar things together. Non-Clustering Example: Take a recording of people speaking and isolating the individual voices.

**Supervised Learning**

You are given a data set and already know what our correct output should look like, getting a sense of the relationship between the output and input. Essential, you are given the “the right answers”.

There are two kinds of supervised learning problems REGRESSION & CLASSIFICATION. Regression is trying to determining the results in a continuous output. Classification is outputting inputs into categories.

## Linear Regression
