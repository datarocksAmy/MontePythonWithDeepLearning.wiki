# TensorFlow Lab #2 : CNN

## [ INTRODUCTION ]
> Image classification with 2D CNN model using 5 classes of image data in tensorflow.

## [ OBJECTIVES ]
> Reshape images for both training and testing datasets, labeled them then train with 2-D CNN with cross entropy. Optimize and predict the what the images are to calculate the model accuracy.

## [ APPROACHES/METHODS ]
> * Load in all 5 classes of images and reshape all of them into the same size – 100 x 100 pixels and assign the labels.<br>
> * Test and train the images to build label matrix and pixel maps then dump them into CNN net with 2 layers. <br>
> * Details of CNN L 2 layers of net, one fully connected layer, one pooling and use an activation function “ReLU”. <br>
> * Gradient Descent Algorithm will be used for training the model to minimize the cost.  <br>
> * Dropout and cross entropy are also included as fine tuning and for gradient training. <br>
> * Final steps are optimization, predict the output and calculate the accuracy for the model. Also, tensorboard summaries are being collected to plot the graphs.

## [ DATASET ]
> Coffee, Rice, Noodles, Chocolate, French Bread pictures obtained from google.

## [ PARAMETERS ]
> `x = tf.placeholder(tf.float32, [None, 10000],name='x') ` <br>
> `y_ = tf.placeholder(tf.float32, [None, 5],name='y_') ` <br>

> CNN Layer 1 weight + bias <br>
> `W_conv1 = weight_variable([5, 5, 1, 32])` <br>
> `b_conv1 = bias_variable([32])` <br>

> CNN Layer 2 weight + bias<br>
> `W_conv2 = weight_variable([5, 5, 32, 64])` <br>
> `b_conv2 = bias_variable([64])` <br>

> CNN Layer 2 weight + bias<br>
> `W_conv2 = weight_variable([5, 5, 32, 64])` <br>
> `b_conv2 = bias_variable([64])` <br>

## [ EVALUATION & DISCUSSION ]
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab02/Graphs/convolution.png)<br>
> First layers of the convolution performance can be seen on the left. As the training steps went by, the cost dropped along the way.<br>

***

![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab02/Graphs/conv2.png)<br>
> For second layer of CNN, the performance definitely looks a lot better than the first layer but still need a lot of fine tuning for a better improvement. <br>

***

![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab02/Graphs/convWeights.png)<br>
> For weights, we start with 1 and updated as the model is being trained. Final settled weights have only approximately 0.0867 difference. <br>

***

![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab02/Graphs/ReLU.png)<br>
> As for the activation function – ReLU, it was steadily decrease to around 1.<br>

## [ CONCLUSION ]
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab02/Graphs/final%20output.png)<br>
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab02/Graphs/accuracy.png)<br>
> The final accuracy for this CNN net is 72%! For a dataset this small (Total of 100 for training/20 for each class), it performs pretty good! <br>
> For the accuracy graphs on the left, it shows steady improvement to around 300 steps ( total epoch is 500 in this run ).
If we wish for a higher accuracy on the model, adding more images than what we had now is definitely going to help. <br>

> The in-class exercise is for text-implementation, I thought doing an image one would be fun since they interchange with each other on the same concept. <br>
