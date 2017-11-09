# TensorFlow ICP #3 : Graphs + Visualizing Embedding in Tensorboard <br>
> ### Run logs for tensorboard visualization -- for training loss and embedding words. 
> ### Different learning rate ( higher and lower than 1.0 ) was observed for changes of loss. The 1.0 learning rate seems to be the sweet spot for gradient not vanish or explode. <br>
## >> Embedding Words 
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/ICE/ICP%2303/Tensorboard%20Graphs/Embedding%20Words.gif)<br>
> Processed embedding logs and metadata are run on the tensorboard to visualize the results! <br>

## >> Learning Rate : 1.0
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/ICE/ICP%2303/Tensorboard%20Graphs/Learning%20Rate%201.0.png)<br>
> Original Learning Rate of 1.0 was run 1000000 steps. The average loss is decreasing as the training steps increases.

## >> Learning Rate : 1.5
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/ICE/ICP%2303/Tensorboard%20Graphs/Learning%20Rate%201.5.png)<br>
> Gradient seems to explode when learning rate is increased by 5%. :/ The loss for each step is enormous.

# Following tensorboard graphs are losses for learning rate = 1.0, training steps = 1000000 
## >> Training Process for the model
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/ICE/ICP%2303/Tensorboard%20Graphs/General%20Graph.png)<br>

## >> Overall Loss
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/ICE/ICP%2303/Tensorboard%20Graphs/loss.png)<br>

## >> Histogram Loss
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/ICE/ICP%2303/Tensorboard%20Graphs/Histogram%20Loss.png)<br>

## >> Summary of Histogram Loss
![](https://github.com/datarocksAmy/MontePythonWithDeepLearning/blob/master/ICE/ICP%2303/Tensorboard%20Graphs/Histogram.png)<br>
