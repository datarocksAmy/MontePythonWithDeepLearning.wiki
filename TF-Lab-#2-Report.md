# TensorFlow Lab #2 : CNN

## [ INTRODUCTION ]
> Text classification (customer reviews & review stars) using CNN in tensorflow.

## [ OBJECTIVES ]
> Using Amazon review in Electronic department to run text classification for star ratings through CNN in tensorflow. Then plot the results in tensorboard for further evaluation.

## [ APPROACHES/METHODS ]
> * Unpack Amazon review data and dump into python as JSON format. <br>
> * Take only the star ratings and reviews. 1000 reviews are selected for training and 500 for testing. <br>
> * Train and parse the review. Labels are rating stars which ranges from 1 to 5 ( thus giving us 5+ classes ). <br>
> * Optimization, predict the output and calculate the accuracy for the model.  <br>
> * Tensorboard summaries are being collected to plot the graphs <br>

## [ DATASET ]
> [Snap dataset : Web Data – Amazon Reviews from Stanford.](https://snap.stanford.edu/data/web-Amazon.html  )

## [ PARAMETERS ]
> `tf.flags.DEFINE_float("dev_sample_percentage", .1, "Percentage of the training data to use for validation") ` <br>
> `tf.flags.DEFINE_string("train_data_file", "./data/AmazonReview/1000review", "Data source for the training.")` <br>
> `tf.flags.DEFINE_string("test_data_file", "./data/AmazonReview/500review", "Data source for the testing.")` <br>

### Model Hyperparameters
> `tf.flags.DEFINE_integer("embedding_dim", 128, "Dimensionality of character embedding (default: 128)")` <br>
> `tf.flags.DEFINE_string("filter_sizes", "3,4,5", "Comma-separated filter sizes (default: '3,4,5')")` <br>
> `tf.flags.DEFINE_integer("num_filters", 128, "Number of filters per filter size (default: 128)")` <br>
> `tf.flags.DEFINE_float("dropout_keep_prob", 0.5, "Dropout keep probability (default: 0.5)")` <br>
> `tf.flags.DEFINE_float("l2_reg_lambda", 0.0, "L2 regularization lambda (default: 0.0)")` <br>


### Training parameters
> `tf.flags.DEFINE_integer("batch_size", 64, "Batch Size (default: 64)")` <br>
> `tf.flags.DEFINE_integer("num_epochs", 200, "Number of training epochs (default: 200)")` <br>
> `tf.flags.DEFINE_integer("evaluate_every", 100, "Evaluate model on dev set after this many steps (default: 100)")` <br>
> `tf.flags.DEFINE_integer("checkpoint_every", 100, "Save model after this many steps (default: 100)")` <br>
> `tf.flags.DEFINE_integer("num_checkpoints", 5, "Number of checkpoints to store (default: 5)")` <br>


### Misc Parameters
> `tf.flags.DEFINE_boolean("allow_soft_placement", True, "Allow device soft device placement")` <br>
> `tf.flags.DEFINE_boolean("log_device_placement", False, "Log placement of ops on devices")` <br>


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
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/Lab/TF-Lab02/Graphs/accuracy.png)<br>
> The final accuracy for this CNN net is 73.435%! For taking only the partial dataset, I would say the result is fair.
For the accuracy graphs on the left, it shows steady improvement to around 300 steps ( total epoch is 500 in this run ).<br>
> If we wish to improve/better fine tune the model, training all text data might help. But that would definitely take more time without a GPU support. <br>

