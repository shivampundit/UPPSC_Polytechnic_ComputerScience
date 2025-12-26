# Chapter 03: Artificial Neural Networks - MCQs

## Biological Neural Networks

1. **Biological neuron:**
   - a) Random cell
   - b) Basic unit of nervous system
   - c) No cell
   - d) Only artificial
   - **Answer: b) Basic unit of nervous system**

2. **Dendrites function:**
   - a) Random function
   - b) Receive signals from other neurons
   - c) No function
   - d) Only transmit
   - **Answer: b) Receive signals from other neurons**

3. **Soma (cell body):**
   - a) Random part
   - b) Processes incoming signals
   - c) No part
   - d) Only transmits
   - **Answer: b) Processes incoming signals**

4. **Axon function:**
   - a) Random function
   - b) Transmits signals to other neurons
   - c) No function
   - d) Only receives
   - **Answer: b) Transmits signals to other neurons**

5. **Synapse:**
   - a) Random structure
   - b) Junction between neurons
   - c) No structure
   - d) Only cell body
   - **Answer: b) Junction between neurons**

6. **Synaptic weight:**
   - a) Random weight
   - b) Strength of connection
   - c) No weight
   - d) Always constant
   - **Answer: b) Strength of connection**

7. **Neurotransmitters:**
   - a) Random chemicals
   - b) Chemical messengers at synapse
   - c) No chemicals
   - d) Only electrical
   - **Answer: b) Chemical messengers at synapse**

## Artificial Neuron Model

8. **Artificial neuron (perceptron):**
   - a) Random model
   - b) Mathematical model of biological neuron
   - c) No model
   - d) Only biological
   - **Answer: b) Mathematical model of biological neuron**

9. **Inputs to artificial neuron:**
   - a) Random inputs
   - b) x₁, x₂, ..., xₙ
   - c) No inputs
   - d) Single input
   - **Answer: b) x₁, x₂, ..., xₙ**

10. **Weights in artificial neuron:**
    - a) Random weights
    - b) w₁, w₂, ..., wₙ (connection strengths)
    - c) No weights
    - d) Always 1
    - **Answer: b) w₁, w₂, ..., wₙ (connection strengths)**

11. **Bias in artificial neuron:**
    - a) Random value
    - b) Threshold adjustment (b or θ)
    - c) No bias
    - d) Always 0
    - **Answer: b) Threshold adjustment (b or θ)**

12. **Net input (weighted sum):**
    - a) Random sum
    - b) Σ(wᵢxᵢ) + b
    - c) No sum
    - d) Only inputs
    - **Answer: b) Σ(wᵢxᵢ) + b**

13. **Activation function:**
    - a) Random function
    - b) Maps net input to output
    - c) No function
    - d) Only weights
    - **Answer: b) Maps net input to output**

14. **McCulloch-Pitts neuron (1943):**
    - a) Random neuron
    - b) First artificial neuron model
    - c) No neuron
    - d) Latest model
    - **Answer: b) First artificial neuron model**

## Activation Functions

15. **Step function (threshold):**
    - a) Random function
    - b) Output 1 if net ≥ θ, else 0
    - c) No function
    - d) Continuous
    - **Answer: b) Output 1 if net ≥ θ, else 0**

16. **Sign function:**
    - a) Random function
    - b) Output +1 or -1
    - c) No function
    - d) Only positive
    - **Answer: b) Output +1 or -1**

17. **Linear function:**
    - a) Random function
    - b) f(x) = ax + b
    - c) No function
    - d) Only step
    - **Answer: b) f(x) = ax + b**

18. **Sigmoid function:**
    - a) Random function
    - b) f(x) = 1/(1 + e⁻ˣ)
    - c) No function
    - d) Only step
    - **Answer: b) f(x) = 1/(1 + e⁻ˣ)**

19. **Sigmoid range:**
    - a) Random range
    - b) (0, 1)
    - c) (-∞, +∞)
    - d) [-1, 1]
    - **Answer: b) (0, 1)**

20. **Hyperbolic tangent (tanh):**
    - a) Random function
    - b) f(x) = (eˣ - e⁻ˣ)/(eˣ + e⁻ˣ)
    - c) No function
    - d) Only sigmoid
    - **Answer: b) f(x) = (eˣ - e⁻ˣ)/(eˣ + e⁻ˣ)**

21. **tanh range:**
    - a) Random range
    - b) (-1, 1)
    - c) (0, 1)
    - d) (-∞, +∞)
    - **Answer: b) (-1, 1)**

22. **ReLU (Rectified Linear Unit):**
    - a) Random function
    - b) f(x) = max(0, x)
    - c) No function
    - d) Only sigmoid
    - **Answer: b) f(x) = max(0, x)**

23. **ReLU advantage:**
    - a) Random advantage
    - b) Computationally efficient, no vanishing gradient
    - c) No advantage
    - d) Only disadvantages
    - **Answer: b) Computationally efficient, no vanishing gradient**

24. **Leaky ReLU:**
    - a) Random function
    - b) f(x) = max(αx, x) where α is small
    - c) No function
    - d) Only ReLU
    - **Answer: b) f(x) = max(αx, x) where α is small**

25. **Softmax function:**
    - a) Random function
    - b) Converts to probability distribution
    - c) No function
    - d) Only binary
    - **Answer: b) Converts to probability distribution**

## Neural Network Architectures

26. **Feedforward network:**
    - a) Random network
    - b) Information flows forward only
    - c) No network
    - d) Has feedback
    - **Answer: b) Information flows forward only**

27. **Recurrent network:**
    - a) Random network
    - b) Has feedback connections
    - c) No network
    - d) Only forward
    - **Answer: b) Has feedback connections**

28. **Input layer:**
    - a) Random layer
    - b) Receives external input
    - c) No layer
    - d) Only output
    - **Answer: b) Receives external input**

29. **Hidden layer:**
    - a) Random layer
    - b) Between input and output
    - c) No layer
    - d) Only visible
    - **Answer: b) Between input and output**

30. **Output layer:**
    - a) Random layer
    - b) Produces network output
    - c) No layer
    - d) Only input
    - **Answer: b) Produces network output**

31. **Single-layer network:**
    - a) Random network
    - b) Only input and output layers
    - c) No network
    - d) Multiple hidden layers
    - **Answer: b) Only input and output layers**

32. **Multi-layer network:**
    - a) Random network
    - b) Has one or more hidden layers
    - c) No network
    - d) Only single layer
    - **Answer: b) Has one or more hidden layers**

33. **Deep neural network:**
    - a) Random network
    - b) Many hidden layers
    - c) No network
    - d) Single layer
    - **Answer: b) Many hidden layers**

## Perceptron

34. **Perceptron:**
    - a) Random model
    - b) Simplest neural network (single neuron)
    - c) No model
    - d) Complex network
    - **Answer: b) Simplest neural network (single neuron)**

35. **Perceptron proposed by:**
    - a) Random person
    - b) Frank Rosenblatt (1958)
    - c) McCulloch-Pitts
    - d) Backpropagation
    - **Answer: b) Frank Rosenblatt (1958)**

36. **Perceptron can solve:**
    - a) Random problems
    - b) Linearly separable problems
    - c) All problems
    - d) Only XOR
    - **Answer: b) Linearly separable problems**

37. **XOR problem:**
    - a) Random problem
    - b) Not linearly separable
    - c) Linearly separable
    - d) Perceptron solves
    - **Answer: b) Not linearly separable**

38. **Perceptron learning rule:**
    - a) Random rule
    - b) w = w + η(t - y)x
    - c) No rule
    - d) Only random
    - **Answer: b) w = w + η(t - y)x**

39. **Learning rate (η):**
    - a) Random value
    - b) Controls weight update magnitude
    - c) No value
    - d) Always 1
    - **Answer: b) Controls weight update magnitude**

40. **Perceptron convergence:**
    - a) Random convergence
    - b) Guaranteed for linearly separable data
    - c) Never converges
    - d) Always converges
    - **Answer: b) Guaranteed for linearly separable data**

## Multi-Layer Perceptron (MLP)

41. **MLP:**
    - a) Random network
    - b) Feedforward network with hidden layers
    - c) No network
    - d) Only single layer
    - **Answer: b) Feedforward network with hidden layers**

42. **MLP can solve:**
    - a) Random problems
    - b) Non-linearly separable problems
    - c) Only linear
    - d) No problems
    - **Answer: b) Non-linearly separable problems**

43. **Universal approximation:**
    - a) Random theorem
    - b) MLP can approximate any continuous function
    - c) No theorem
    - d) Only linear
    - **Answer: b) MLP can approximate any continuous function**

44. **Hidden layer neurons:**
    - a) Random number
    - b) Hyperparameter to tune
    - c) Always fixed
    - d) No neurons
    - **Answer: b) Hyperparameter to tune**

45. **Too many neurons:**
    - a) Random effect
    - b) Overfitting
    - c) Better always
    - d) No effect
    - **Answer: b) Overfitting**

46. **Too few neurons:**
    - a) Random effect
    - b) Underfitting
    - c) Better always
    - d) No effect
    - **Answer: b) Underfitting**

## Backpropagation

47. **Backpropagation:**
    - a) Random algorithm
    - b) Training algorithm using gradient descent
    - c) No algorithm
    - d) Only forward
    - **Answer: b) Training algorithm using gradient descent**

48. **Backpropagation phases:**
    - a) Random phases
    - b) Forward pass and backward pass
    - c) Single phase
    - d) No phases
    - **Answer: b) Forward pass and backward pass**

49. **Forward pass:**
    - a) Random pass
    - b) Compute output from input
    - c) No pass
    - d) Only backward
    - **Answer: b) Compute output from input**

50. **Backward pass:**
    - a) Random pass
    - b) Propagate error backward, update weights
    - c) No pass
    - d) Only forward
    - **Answer: b) Propagate error backward, update weights**

51. **Error/Loss function:**
    - a) Random function
    - b) Measures prediction error
    - c) No function
    - d) Only accuracy
    - **Answer: b) Measures prediction error**

52. **Mean Squared Error (MSE):**
    - a) Random error
    - b) (1/n)Σ(target - output)²
    - c) No error
    - d) Only absolute
    - **Answer: b) (1/n)Σ(target - output)²**

53. **Cross-entropy loss:**
    - a) Random loss
    - b) Used for classification
    - c) No loss
    - d) Only regression
    - **Answer: b) Used for classification**

54. **Gradient descent:**
    - a) Random descent
    - b) Iteratively minimizes loss
    - c) No descent
    - d) Maximizes loss
    - **Answer: b) Iteratively minimizes loss**

55. **Weight update rule:**
    - a) Random rule
    - b) w = w - η(∂E/∂w)
    - c) No rule
    - d) w = w + E
    - **Answer: b) w = w - η(∂E/∂w)**

56. **Chain rule:**
    - a) Random rule
    - b) Computes gradients through layers
    - c) No rule
    - d) Only addition
    - **Answer: b) Computes gradients through layers**

## Learning Parameters

57. **Epoch:**
    - a) Random term
    - b) One complete pass through training data
    - c) No term
    - d) Single example
    - **Answer: b) One complete pass through training data**

58. **Batch:**
    - a) Random term
    - b) Subset of training data
    - c) No term
    - d) All data
    - **Answer: b) Subset of training data**

59. **Batch size:**
    - a) Random size
    - b) Number of examples per batch
    - c) No size
    - d) Always 1
    - **Answer: b) Number of examples per batch**

60. **Stochastic Gradient Descent (SGD):**
    - a) Random descent
    - b) Batch size = 1
    - c) No descent
    - d) All data
    - **Answer: b) Batch size = 1**

61. **Mini-batch gradient descent:**
    - a) Random descent
    - b) Batch size between 1 and n
    - c) No descent
    - d) Only batch
    - **Answer: b) Batch size between 1 and n**

62. **Momentum:**
    - a) Random term
    - b) Accelerates convergence
    - c) No term
    - d) Only weights
    - **Answer: b) Accelerates convergence**

63. **Adam optimizer:**
    - a) Random optimizer
    - b) Adaptive learning rate optimizer
    - c) No optimizer
    - d) Only SGD
    - **Answer: b) Adaptive learning rate optimizer**

## Overfitting and Regularization

64. **Overfitting:**
    - a) Random fitting
    - b) Model too specific to training data
    - c) No fitting
    - d) Perfect generalization
    - **Answer: b) Model too specific to training data**

65. **Underfitting:**
    - a) Random fitting
    - b) Model too simple
    - c) No fitting
    - d) Perfect fit
    - **Answer: b) Model too simple**

66. **Generalization:**
    - a) Random concept
    - b) Performance on unseen data
    - c) No concept
    - d) Only training
    - **Answer: b) Performance on unseen data**

67. **Validation set:**
    - a) Random set
    - b) Used to tune hyperparameters
    - c) No set
    - d) Only training
    - **Answer: b) Used to tune hyperparameters**

68. **Test set:**
    - a) Random set
    - b) Final evaluation on unseen data
    - c) No set
    - d) Only training
    - **Answer: b) Final evaluation on unseen data**

69. **Regularization:**
    - a) Random technique
    - b) Prevents overfitting
    - c) No technique
    - d) Causes overfitting
    - **Answer: b) Prevents overfitting**

70. **L1 regularization:**
    - a) Random regularization
    - b) Adds Σ|w| to loss
    - c) No regularization
    - d) Only L2
    - **Answer: b) Adds Σ|w| to loss**

71. **L2 regularization:**
    - a) Random regularization
    - b) Adds Σw² to loss
    - c) No regularization
    - d) Only L1
    - **Answer: b) Adds Σw² to loss**

72. **Dropout:**
    - a) Random technique
    - b) Randomly drops neurons during training
    - c) No technique
    - d) Drops all neurons
    - **Answer: b) Randomly drops neurons during training**

73. **Early stopping:**
    - a) Random stopping
    - b) Stop when validation error increases
    - c) No stopping
    - d) Stop immediately
    - **Answer: b) Stop when validation error increases**

## Convolutional Neural Networks (CNN)

74. **CNN:**
    - a) Random network
    - b) Specialized for grid-like data (images)
    - c) No network
    - d) Only text
    - **Answer: b) Specialized for grid-like data (images)**

75. **Convolutional layer:**
    - a) Random layer
    - b) Applies filters to detect features
    - c) No layer
    - d) Only pooling
    - **Answer: b) Applies filters to detect features**

76. **Filter/Kernel:**
    - a) Random filter
    - b) Small matrix for feature detection
    - c) No filter
    - d) Only image
    - **Answer: b) Small matrix for feature detection**

77. **Pooling layer:**
    - a) Random layer
    - b) Downsamples feature maps
    - c) No layer
    - d) Only convolution
    - **Answer: b) Downsamples feature maps**

78. **Max pooling:**
    - a) Random pooling
    - b) Takes maximum value in window
    - c) No pooling
    - d) Takes minimum
    - **Answer: b) Takes maximum value in window**

79. **Stride:**
    - a) Random parameter
    - b) Step size for filter movement
    - c) No parameter
    - d) Only padding
    - **Answer: b) Step size for filter movement**

80. **Padding:**
    - a) Random padding
    - b) Adds border to maintain size
    - c) No padding
    - d) Only stride
    - **Answer: b) Adds border to maintain size**

## Recurrent Neural Networks (RNN)

81. **RNN:**
    - a) Random network
    - b) Has feedback, processes sequences
    - c) No network
    - d) Only feedforward
    - **Answer: b) Has feedback, processes sequences**

82. **RNN applications:**
    - a) Random applications
    - b) Time series, NLP, speech
    - c) No applications
    - d) Only images
    - **Answer: b) Time series, NLP, speech**

83. **Vanishing gradient:**
    - a) Random problem
    - b) Gradients become very small
    - c) No problem
    - d) Gradients increase
    - **Answer: b) Gradients become very small**

84. **Exploding gradient:**
    - a) Random problem
    - b) Gradients become very large
    - c) No problem
    - d) Gradients decrease
    - **Answer: b) Gradients become very large**

85. **LSTM (Long Short-Term Memory):**
    - a) Random network
    - b) RNN variant with memory cells
    - c) No network
    - d) Only feedforward
    - **Answer: b) RNN variant with memory cells**

86. **GRU (Gated Recurrent Unit):**
    - a) Random unit
    - b) Simpler LSTM variant
    - c) No unit
    - d) Only feedforward
    - **Answer: b) Simpler LSTM variant**

## Advanced Topics

87. **Transfer learning:**
    - a) Random learning
    - b) Use pre-trained model on new task
    - c) No learning
    - d) Always from scratch
    - **Answer: b) Use pre-trained model on new task**

88. **Fine-tuning:**
    - a) Random tuning
    - b) Adjust pre-trained model weights
    - c) No tuning
    - d) Only new model
    - **Answer: b) Adjust pre-trained model weights**

89. **Batch normalization:**
    - a) Random normalization
    - b) Normalizes layer inputs
    - c) No normalization
    - d) Only dropout
    - **Answer: b) Normalizes layer inputs**

90. **Attention mechanism:**
    - a) Random mechanism
    - b) Focuses on relevant parts of input
    - c) No mechanism
    - d) Only convolution
    - **Answer: b) Focuses on relevant parts of input**