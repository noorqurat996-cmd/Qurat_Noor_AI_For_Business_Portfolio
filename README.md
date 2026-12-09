Applied AI Solutions for Business and Technology<br>
Qurat Ul Noor<br>
<br>
Reflection<br>
Across these seven modules I moved from a basic machine learning workflow to a working understanding of classical models, neural networks and text classification. In Project 1, I built an end-to-end regression pipeline on the California housing data. A single decision tree scored a training RMSE of 0, which exposed overfitting, and its cross-validated RMSE of about $66,400 was nearly as poor as linear regression at about $69,800. A random forest cut this to about $46,900, and a randomized search brought it down to about $42,100. This taught me that a training score alone says little and that cross-validation is what shows how a model will really perform.<br>
Project 2 (classification on MNIST) showed that accuracy can mislead on imbalanced data. A dummy classifier that never predicts the digit 5 already scored about 91%, so precision, recall and the confusion matrix were the better yardsticks. In Project 3 (SVM) the LinearSVC failed to converge on the Wine data until I scaled the features, and accuracy rose from about 91% to 97.7%. In Project 4 (decision trees), a grid search gave about 86% test accuracy on the moons dataset, and a majority vote over 1,000 small trees reached 87.3%, which showed me why ensembles work.<br>
Project 5 (dimensionality reduction) was my most surprising result. PCA with 95% variance made the random forest slower, from about 1 minute to about 3 minutes, and less accurate, from 97.1% to 94.9%. For the SGD classifier, however, it cut training time from about 3 minutes to under 1 minute. So dimensionality reduction is not automatically a speed-up and has to be tested for each model. In Project 6 I trained a neural network on MNIST with Keras, using early stopping and TensorBoard to monitor learning curves, and reached about 97.5% test accuracy. In Project 7 I used a bag-of-words neural network to classify SMS messages as spam or ham and reached 98.2% test accuracy, with only 1 legitimate message flagged as spam.<br>
The main skills I developed are data preprocessing and feature scaling, cross-validation, hyperparameter tuning (grid and randomized search), model evaluation (precision, recall, RMSE, confusion matrices), visualization, and text vectorization. Together these projects prepared me for real business tasks such as price prediction, customer classification, churn analysis and spam or fraud detection, where the right metric and an honest evaluation matter as much as the model itself.<br>
<br>
AI Statement<br>
I used generative AI tools (ChatGPT and Google Gemini) as a study aid during these projects. I used them to understand concepts such as PCA, t-SNE, random forests, Keras, TensorFlow and early stopping, to help organize my written explanations, and to generate code for the optional extension tasks, such as the digit-3 classifier in Project 2. I ran the notebooks myself, checked the outputs, and wrote the reflections in my own words. <br>
<br>
Projects completed in this course:<br>
Project 1 Chapter 1: Machine Learning Review<br>
Project 2 Chapter 3: Classification<br>
Project 3 Chapter 5: Support Vector Machines<br>
Project 4 Chapter 6: Decision Trees<br>
Project 5 Chapter 8: Dimensionality Reduction<br>
Project 6 Chapter 10: Artificial Neural Networks<br>
Project 7 Chapter 16: Natural Language Processing<br>
<br>
Link to the Project Notebooks:<br>
[Link to Project on Google](https://drive.google.com/drive/folders/1eLq4mf4dMd01ifXr1q-GsaTdFujbRyo0?usp=sharing)
