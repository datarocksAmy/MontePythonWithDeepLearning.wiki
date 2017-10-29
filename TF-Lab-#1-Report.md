# TensorFlow Lab #1 : Logistic Regression ( Using Softmax + Gradient Descent Algorithm )


## [ INTRODUCTION ]
> Pre-classified and labeled CIFAR-10 dataset is used to build a logistic regression model using tensorflow. 

## [ OBJECTIVES ]
> Train and test the data to create a logistic model to predict images for future use.

## [ APPROACHES/METHODS ]
> Load in the trained images and labels to build up the training model. Initialize weights and bias with 0 and update during the training process.  Predicted model is set by using softmax. Cross Entropy is applied to calculated the cost. Gradient Descent Algorithm will be used for training the model to minimize the cost. Logs will be created for tensorboard to visualize the results. 
Completed trained model will be load back for testing data. Same process is run by. The model accuracy will be display in the end.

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
