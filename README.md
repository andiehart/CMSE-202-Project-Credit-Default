# CMSE 202 Project - Credit Default

## Overview
Predicting credit card defaults is essential for credit systems to remain solvent, functionable, and profitable by ensuring clients are only issued credit if they are generally able to pay it and ensuring clients receive interest rates proportional to the risk of lending to them. A wide range of factors can be considered in determining whether someone will default and what the probability is.

In this analysis we look at the UCI Credit Default dataset, containing around 30,000 observations of real clients in Taiwan around 2009. We aim to use classification methods to answer the question: Which customers default, and which classifier catches them best?

We will prepare the data, generate potentially useful features and drop potentially obstructive ones, and try three classification methods covered in CMSE 202: logistic regression, a support vector machine, and the perceptron. Using training data and a testing set, we will measure the comparitive accuracy, sensitivity, and specificity of these methods to compare and find which performs best and what is the best choice overall given other factors like interpretability.

## Contributors
Christian Scheel - Perceptron Classifier
Andie Hart - Data Preparation and Feature Engineering, Final Report
Mike Doan - Model Comparison and Evaluation
Henry Nguyen - Support Vector Machine (SVM)
Joseph Wang - Logistic Regression Model, Conclusion

## Dataset
Default of Credit Card Clients dataset from University of California, Irvine. Contains real data from 30,000 credit card clients in Taiwan.

<a href="https://archive.ics.uci.edu/dataset/350/defaultofcreditcardclients">Default of Credit Card Clients Dataset Link</a>

Information about the dataset can be found in the ```dataset_info.names``` file.

## Installation
Clone the repository and install dependencies

```bash
git clone https://github.com/andiehart/CMSE-202-Project-Credit-Default.git
cd CMSE-202-Project-Credit-Default/
pip install -r requirements.txt
```
Jupyter Notebooks can be run with Anaconda (learn more <a href="https://docs.conda.io/en/latest/">here</a>) or on a cloud instance