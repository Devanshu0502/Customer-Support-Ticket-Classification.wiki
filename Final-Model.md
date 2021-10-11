In this project, after judging the performance of baseline models, we decided to hyper-tune the Random Forest Classifier model. So, starting with making a grid of three of the hyperparameters of the random forest: N_estimators, Criterion, and Max_depth, with some range. We used RandomizedSearchCV with 10 iterations each for cross-validation of 3. And the best parameters came out to be, n_estimators = 80, max_depth = None, and criterion = entropy, with the training score of 99.1%. 

There are 4855 records in our testing dataset.
