# Release 1
## Constructor
### Parameters

basicNeuralNet(nodes, learningRate)

The constructor passes 2 parameters: an array containing the amount of nodes in each layer, and a number that dictates the learning rate in stochastic gradient decent.

### Example

nn = basicNeuralNet([2, 3, 1], 0.1)

This creates a object, called nn, of basicNeuralNet with 2 nodes in its input layer, 3 nodes in its 1st intermediate layer and 1 node in its output layer, and it sets the learning rate to be 0.1.

## getNodes()
### Parameters

getNodes()

There are no parameters for this method.

### Return

This method returns the object’s stored value for the array nodes, an array which contains the number of nodes in each layer.

### Example

nn = basicNeuralNet([2, 3, 1], 0.1)<br/>
print(nn.getNodes())

This prints:<br/>
[2, 3, 1]

## getLearningRate()
### Parameters

getLearningRate()

There are no parameters for this method.

### Return

This method returns the objects stored value for the learning rate, a number which dictates the rate of stochastic gradient decent.

### Example

nn = basicNeuralNet([2, 3, 1], 0.1)<br/>
print(nn.getLearningRate())

This prints:<br/>
0.1

## setLearningRate()
### Parameters

setLearningRate(learningRate)

This method passes 1 parameter: a number that dictates the learning rate in stochastic gradient decent.

### Return

This method does not returns None.

### Example

nn = basicNeuralNet([2, 3, 1], 0.1)<br/>
print(nn.getLearningRate())<br/>
nn.setLearningRate(0.01)<br/>
print(nn.getLearningRate())

This prints:<br/>
0.1<br/>
0.01

More coming later...

Released 2/15/19 by QPU Misaligned