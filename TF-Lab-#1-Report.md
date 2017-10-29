# TensorFlow Lab #1 : Logistic Regression ( Using Softmax + Gradient Descent Algorithm )


## [ INTRODUCTION ]
> Pre-classified and labeled CIFAR-10 dataset is used to build a logistic regression model using tensorflow. 

## [ OBJECTIVES ]
> Train and test the data to create a logistic model to predict images for future use.

## [ APPROACHES/METHODS ]
> Load in the trained images and labels to build up the training model. <br>
> Initialize weights and bias with 0 and update during the training process.  <br>
> Predicted model is set by using softmax. Cross Entropy is applied to calculated the cost.  <br>
> Gradient Descent Algorithm will be used for training the model to minimize the cost.  <br>
> Logs will be created for tensorboard to visualize the results. <br>
> Completed trained model will be load back for testing data. Same process is run by. The model accuracy will be display in the end.

## [ TRAINING/TESTING WORKFLOW ]
> Training Workflow : 
> <br>
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab01/Graphs/Train%20Graph.png)<br><br>

> Testing Workflow : 
> <br>
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab01/Graphs/Test%20Graph.png)<br><br>

## [ DATASET ]
> [ CIFAR-10 Dataset ](https://www.cs.toronto.edu/~kriz/cifar.html)

## [ PARAMETERS ]
> `labels_placeholder = tf.placeholder(tf.int64, shape=[None])` <br>
> `images_placeholder = tf.placeholder(tf.float32, shape=[None, 3072])`

> Weights and bias are initialized as 0 and update/adjust according to label and image data. <br>
> `W = tf.Variable(tf.zeros([3072, 10]), name="Weight")` <br>
> `b = tf.Variable(tf.zeros([10]), name="Bias")`

> Trained the prediction model by updated weights and bias. <br>
> `y = tf.nn.softmax(tf.matmul(images_placeholder, W) + b, name="predictY")`

## [ EVALUATION & DISCUSSION ]
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab01/Graphs/cross_entropy.png)<br>
> The cost of training the model went down sharply after 20,000 steps and then it started to smooth out. For around 80,000 steps, the cost almost flattens out. <br>
> The model might reach the maximum tuning on the weights and bias from the training data, thus the minimum cost stops decreasing after around 70,000 steps. <br>

![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab01/Graphs/distribution.png)<br>
> Bias and weights are re-adjusted every time the model is being trained. <br>
> Weights have a ceiling and floor between the range (0.05 & -0.05). The training seems to saturate after around 60,000 steps.

## [ CONCLUSION ]
> The final accuracy after testing is only 37.69%. Wild guess on this low accuracy from a tensorflow program is either the noise in the image data or not enough dataset for 10 classes of images. By using CIFAR-100 or more pre-trained data might improve the accuracy of the model. That also means taking more time to train or time to invest in a GPU!