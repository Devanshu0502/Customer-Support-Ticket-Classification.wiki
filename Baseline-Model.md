We have trained our dataset on three different models :
1. Logistic regression model
2. Random Forest model
3. LightGBM
We have selected one basic machine learning model:  Logistic Regression. And we have selected two ensemble learning models, with Random Forest as the basic ensemble model and LightGBM as the advanced ensemble model.
We have only taken text data entered by the end user to calculate the features and train the model.

**Logistic Regression:** Logistic regression, also known as logit regression or logit model, is a mathematical model used in statistics to estimate (guess) the probability of an event occurring having been given some previous data. Logistic regression works with binary data, where either the event happens (1) or the event does not happen (0).

We got a score of 0.99031 and an accuracy of 98.85 %.

**Random Forest:** Random forests or random decision forests are an ensemble learning method for classification, regression, and other tasks that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean/average prediction (regression) of the individual trees.

We got an accuracy of 99.18 %.

**LightGBM:** LightGBM is a gradient boosting framework that uses tree-based learning algorithms. It is designed to be distributed and efficient with the following advantages:
* Faster training speed and higher efficiency.
* Lower memory usage.
* Better accuracy.
* Support of parallel, distributed, and GPU learning.
* Capable of handling large-scale data.

We got an accuracy of 99.13 %.
