### Explain machine learning terms in one sentence:

`Samples`:data  
`Features`: dimensions in a dataset. Also called predictors, or variables  
`Truths`: what we know for sure about data  


Creating a model is also called `training a model`.
A `decision tree` uses if-then statements to define patterns in data.
If-then statements are called `forks`, and they split data into two branches based on some value. The value between the branches is called a split point. A `split point` is the decision tree's version of a boundary.
Picking a split point has tradeoffs. Misclassified data points are called false positives/false negatives. 
(mathematical methods to get to the best(optimal)split: gini index, cross entropy)

Use recursion to repeat the classification process on subsets of data to add another split point. 

Greedy algorithm to locate the best split depending on the branch of the tree.

Additional forks will add new information that can increase a tree's prediction accuracy. It's called growing a tree.

### Branches
Ultimate branches that leaves class-A or class-B is called `leaf nodes`. The decision tree model classify data in each node according to which class of data is in the majority.

Training data - data used to train the model.
Grow the tree until the prediction is 100 accurate, then the tree maps each training data point perfectly.

To test the tree's performance:
Check how the tree performs on previously-unseen data(test data). Ideally the tree should perform similarly on both known and unknown data.

Errors due to overfitting is because the model has learned to treat every detail in the training data as equally important. 

### Supervision: type of pattern being learned. 
`Supervised`: have right answer. Take input data that is observable, recordable, and by extension knowable and transform it into valuable output data that requires logical analysis. 

`Unsupervised`: no right answer. Transform dataset not previously known or understood. Find patterns. Clustering dataset into groups. 

### Parametricism: the way the learning is stored and by extension the method for learning.
Parametric: having a fixed number of parameters
Non-parametric: infinate number of parameters

Supervised parametric: trail and error learning using knobs
Knobs describes the sensitivity to different types of input data.
Steps:
Gather statistics, send through machine, make a prediction, compare to truth pattern, learn the pattern and adjust knobs.

Deep learning leverages `neural networks`, NNs are parametric, can be supervised or unsupervised.

### Neural Networks
One or more weights which can multiply by input data to make a prediction
What does NNs do: multiply input by a weight. Scales the input by a certain amount. Input and weight can be positive or negative. 

Interface of NN: accept input variable as information ,and a weight variable a knowledge and outputs a prediction. 

Note" the NN does not have access to any information except one instance. A NN only knows what you feed it as input. 

Weight: volume, a measure of sensitivity between the input of the network and its prediction. Weight high -- sensitive weight low --insensitive

NNs can accept multiple inputs/weights one time per prediction. This allows NN to combine various forms of information to make well informed decisions.

A vector: a list of numbers. Input is a vector and weights is a vector. 

Vector math: https://www.mathsisfun.com/algebra/vectors.html
P32
