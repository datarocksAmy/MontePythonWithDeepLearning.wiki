# TensorFlow Lab #3 : Keras CNN, LSTM, RNN for Text Classification

## [ INTRODUCTION ]
> Text classification using Kera’s dataset on CNN, LSTM and RNN. Compare and analyze the accuracy and loss.

## [ OBJECTIVES ]
> Compare different neural network models and evaluate the performance of training and testing.

## [ APPROACHES/METHODS ]
> * Use Keras Sequential models.  <br>
> * Unpack the IMDB Database into training and testing data. <br>
> * Make the data into sequential format and reshape them. <br>
> * Build the model for CNN, LSTM and RNN.  <br>
> * Add/assign different layers into the model with dropout, activation functions and eventually dense all the layers into one. <br>
> * Compile and optimize the model. <br>
> * Calculate accuracy and loss for trained model then test/validate the model with loss and accuracy as well. <br>

## [ DATASET ]
> [Keras IMDB dataset](https://keras.io/datasets/)

## [ PARAMETERS ]
> `tf.flags.DEFINE_float("dev_sample_percentage", .1, "Percentage of the training data to use for validation") ` <br>
> `tf.flags.DEFINE_string("train_data_file", "./data/AmazonReview/1000review", "Data source for the training.")` <br>
> `tf.flags.DEFINE_string("test_data_file", "./data/AmazonReview/500review", "Data source for the testing.")` <br>


## [ EVALUATION & DISCUSSION ]
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab03/Graphs/CNN%20result.png)<br>
> CNN trained model comes with an accuracy of 87.88% and a loss of 0.289. For testing, the accuracy went down a little, around 85.63% and the loss went up to 0.3264.<br>

***

![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab03/Graphs/LSTM%20result.png)<br>
> As for LSTM, trained model is around the same, 88.1% and with a loss of 0.2885. Validation accuracy is around the same, approximately 85.32% with a loss of 0.3356. <br>

***

![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab03/Graphs/RNN%20result.png)<br>
> Last one is the RNN. The trained accuracy is the poorest among all three, about 85.86% and a loss of 0.3422. After test/validation, the test accuracy drops about 5%, that gives us 80.52% and a 0.4447 loss. <br>

***

## [ CONCLUSION ]
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab03/Graphs/3%20Model%20comparison%20table.png)<br>
> CNN and LSTM has around the same accuracy for both training and testing. ( Train accuracy approximately 88% and testing accuracy of 85% ). In the case of text classification, natural language processing, speech recognition where the data is in the form of multi-dimensional array, CNN generally performs well. As for LSTM, it excels in most of applications as traditional RNNs. However, it’s designed for memorizing things in a long term. So when it comes to paragraphs or conversations, it won’t have a problem of losing part of the information like the old-school RNN. LSTM actually tends to excel when the important information is long term to make the prediction!<br>
> RNN is the worst among all three models for text classification in this dataset. Oftentimes, the information we need already contains in the sequential data but RNN might be able to capture extra information. It’s this complex function of the model has the potential issue of overfitting when compared to a simpler one. Moreover, it has the issue of forgetting the past data if it’s from a long steps ago. <br>
> In sum, for this IMDB dataset text classification, either CNN or LSTM would be a better fit for further analysis or building a neural net!<br>

