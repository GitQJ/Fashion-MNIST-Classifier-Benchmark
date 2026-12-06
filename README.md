# Fashion-MNIST-Classifier-Benchmark
Fashion-MNIST Classifier Benchmark: Accuracy vs Runtime for Perceptron, Decision Tree, KNN and SVM | Python, scikit-learn

Benchmarked four classifiers (Perceptron, Decision Tree, K-nearest neighbours, SVM) on Fashion-MNIST images of sandals, sneakers and ankle boots, measuring accuracy and how training and prediction time grow with sample size. SVM was the most accurate (0.96) and the slowest (34 s); KNN gave the best balance (0.93 in about 1 s).

# CONTEXT
Which classifier suits an image dataset once both accuracy and runtime matter?

# MY ROLE
I wrote all the code, ran the experiments and wrote the report.

# WHAT I DID
• Filtered three of the ten classes (18,000 images of 784 pixels) and displayed one example per class to check the labels
• Built one reusable evaluation function: 80/20 split, 5-fold cross-validation on the 80% with timed fit and predict steps, confusion matrices and a final run on the held-out 20%
• Re-ran each classifier on 20 sample sizes (900 to 18,000), plotted runtime against size and exported the metric tables to CSV
• Tuned KNN's k (1 to 9, best 2) and the SVM's gamma (1e-8 to 1e-1, best 1e-6) by cross-validated accuracy
• Compared the four on accuracy, total runtime, training time and prediction time, then made a recommendation

# RESULTS
• Mean cross-validated accuracy: SVM 0.96, KNN 0.93, Perceptron 0.91, Decision Tree 0.89
• Total runtime at 18,000 images: Perceptron about 0.8 s, KNN 1.1 s, Decision Tree 4.6 s, SVM 34 s
• KNN trains almost instantly and pays at prediction time, the tree predicts fastest, and the Perceptron's runtime was erratic
• Recommendation: SVM when accuracy matters most, KNN when runtime matters

# TECH STACK
Python, scikit-learn (Perceptron, DecisionTree, KNeighbors, SVC, KFold, metrics), pandas, NumPy, Matplotlib
