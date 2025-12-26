# Chapter 06: Machine Learning and Pattern Recognition - MCQs

1. Which of the following is a type of supervised learning?
	a) Clustering
	b) Classification
	c) Dimensionality reduction
	d) Association rule mining
   
	**Answer:** b) Classification
	**Explanation:** Classification is a supervised learning task where the model learns from labeled data to assign inputs to predefined categories. Clustering and dimensionality reduction are unsupervised learning tasks.

2. In pattern recognition, feature extraction refers to:
	a) Collecting raw data
	b) Identifying relevant characteristics from data
	c) Assigning data to categories
	d) Cleaning data
   
	**Answer:** b) Identifying relevant characteristics from data
	**Explanation:** Feature extraction selects important attributes or measurements from raw data, which are then used for classification or analysis. Good features improve model performance.

3. Which algorithm is commonly used for clustering?
	a) k-Nearest Neighbors
	b) Decision Trees
	c) k-Means
	d) Linear Regression
   
	**Answer:** c) k-Means
	**Explanation:** k-Means is a popular unsupervised clustering algorithm that partitions data into k clusters based on feature similarity. It is widely used in customer segmentation and image compression.

4. Reinforcement learning is best described as:
	a) Learning from labeled data
	b) Learning from unlabeled data
	c) Learning by interacting with the environment and receiving feedback
	d) Learning by memorization
   
	**Answer:** c) Learning by interacting with the environment and receiving feedback
	**Explanation:** Reinforcement learning agents learn by taking actions in an environment, receiving rewards or penalties, and adjusting their strategies to maximize cumulative reward. Examples include game playing and robotics.

5. Which of the following is NOT an application of pattern recognition?
	a) Handwriting recognition
	b) Medical diagnosis
	c) Sorting algorithms
	d) Fraud detection
   
	**Answer:** c) Sorting algorithms
	**Explanation:** Sorting algorithms are not related to pattern recognition; the others are common applications where patterns in data are identified and classified.

6. What is the main difference between supervised and unsupervised learning?
	a) Supervised learning uses labeled data, unsupervised does not
	b) Unsupervised learning uses labeled data, supervised does not
	c) Both use only unlabeled data
	d) Both use only labeled data
   
	**Answer:** a) Supervised learning uses labeled data, unsupervised does not
	**Explanation:** In supervised learning, the model is trained on input-output pairs (labeled data), while unsupervised learning finds patterns in data without labels.

7. Which metric is commonly used to evaluate classification models?
	a) Mean Squared Error
	b) Accuracy
	c) Silhouette Score
	d) R² Score
   
	**Answer:** b) Accuracy
	**Explanation:** Accuracy measures the proportion of correct predictions in classification tasks. Mean Squared Error and R² Score are used for regression, while Silhouette Score is for clustering.

8. In neural networks, what is the purpose of an activation function?
	a) To normalize input data
	b) To introduce non-linearity into the model
	c) To sort data
	d) To cluster data
   
	**Answer:** b) To introduce non-linearity into the model
	**Explanation:** Activation functions (e.g., ReLU, sigmoid) allow neural networks to learn complex, non-linear relationships in data, making them powerful for tasks like image and speech recognition.

9. Overfitting occurs when:
	a) The model generalizes well to unseen data
	b) The model fits training noise and performs poorly on test data
	c) The model is underparameterized
	d) Data is perfectly clean
   
	**Answer:** b) The model fits training noise and performs poorly on test data
	**Explanation:** Overfitting reduces generalization; regularization and more data help.

10. Regularization techniques include:
	a) L1/L2 penalties, dropout, early stopping
	b) Only increasing epochs
	c) Removing training data
	d) Using larger models only
   
	**Answer:** a) L1/L2 penalties, dropout, early stopping
	**Explanation:** Regularization reduces variance and prevents overfitting.

11. Cross-validation helps by:
	a) Testing on the training set
	b) Estimating generalization using multiple folds of held-out data
	c) Eliminating labels
	d) Only increasing accuracy artificially
   
	**Answer:** b) Estimating generalization using multiple folds of held-out data
	**Explanation:** k-fold CV provides robust performance estimates.

12. Precision and recall trade off when:
	a) Thresholds change for binary classifiers
	b) Data has no labels
	c) Models are linear
	d) There is no class imbalance
   
	**Answer:** a) Thresholds change for binary classifiers
	**Explanation:** Higher threshold increases precision, may reduce recall; PR curves summarize this.

13. ROC-AUC measures:
	a) Area under the ROC curve; threshold-independent discrimination performance
	b) Mean squared error
	c) Cosine similarity
	d) Silhouette score
   
	**Answer:** a) Area under the ROC curve; threshold-independent discrimination performance
	**Explanation:** AUC summarizes separability between classes across thresholds.

14. k-Means objective minimizes:
	a) Sum of squared distances to cluster centroids
	b) Entropy of labels
	c) Cross-entropy loss
	d) Hinge loss
   
	**Answer:** a) Sum of squared distances to cluster centroids
	**Explanation:** The algorithm iteratively updates centroids to minimize within-cluster variance.

15. SVM uses:
	a) Maximum margin hyperplane; kernels for nonlinear separation
	b) Decision trees only
	c) Random forests only
	d) k-NN only
   
	**Answer:** a) Maximum margin hyperplane; kernels for nonlinear separation
	**Explanation:** Kernel tricks map data to higher dimensions for linear separability.

16. Gradient descent updates parameters by:
	a) Moving opposite to the gradient of the loss
	b) Moving with the gradient
	c) Random jumps only
	d) No movement
   
	**Answer:** a) Moving opposite to the gradient of the loss
	**Explanation:** Learning rate controls step size; variants include Adam, RMSProp.

17. Feature scaling (standardization) helps because:
	a) Many algorithms are sensitive to feature scales
	b) It reduces all noise
	c) It eliminates class imbalance
	d) It sorts data
   
	**Answer:** a) Many algorithms are sensitive to feature scales
	**Explanation:** SVM, k-NN, gradient descent benefit from normalized features.

18. Confusion matrix rows/columns represent:
	a) True classes vs predicted classes counts
	b) Feature values
	c) Loss values
	d) Gradients
   
	**Answer:** a) True classes vs predicted classes counts
	**Explanation:** It breaks down TP, FP, TN, FN for detailed analysis.

19. Transfer learning uses:
	a) Pretrained models adapted to new tasks with limited data
	b) Random initialization only
	c) No training
	d) Sorting functions
   
	**Answer:** a) Pretrained models adapted to new tasks with limited data
	**Explanation:** Common in vision and NLP (e.g., fine-tuning ResNet/BERT).

20. Pattern recognition pipeline typically includes:
	a) Data collection → preprocessing → feature extraction → modeling → evaluation
	b) Sorting only
	c) GPU scheduling
	d) Log rotation
   
	**Answer:** a) Data collection → preprocessing → feature extraction → modeling → evaluation
	**Explanation:** Standard workflow from raw data to validated models.
