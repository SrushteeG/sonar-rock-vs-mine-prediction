\# SONAR Rock vs Mine Prediction



This project is a Machine Learning classification system that predicts whether an object detected by SONAR signals is a Rock or a Mine.



The model is trained using the SONAR dataset and implemented in Python using Logistic Regression.



\\## Project Objective



The objective of this project is to classify SONAR signal readings into two categories:



\- Rock

\- Mine



This type of prediction can be useful in underwater object detection and defense-related applications.



\\## Technologies Used



\- Python

\- Google Colab

\- NumPy

\- Pandas

\- Scikit-learn

\- Logistic Regression



\\## Dataset



The dataset contains SONAR signal values collected from objects.  

Each record has 60 numerical features and one target label.



Target labels:



\- R = Rock

\- M = Mine



Dataset size:



\- Total records: 208

\- Features: 60

\- Classes: Rock and Mine



\\## ML Workflow



1\. Import required libraries

2\. Load SONAR dataset

3\. Analyze dataset shape and class distribution

4\. Separate features and labels

5\. Split data into training and testing sets

6\. Train Logistic Regression model

7\. Evaluate model accuracy

8\. Build a predictive system for new input data



\\## Model Used



Logistic Regression is used because it is simple, efficient, and suitable for binary classification problems.



\\## Accuracy



Training Accuracy: 83.42%  

Testing Accuracy: 76.19%



\\## Output Example



For a sample SONAR input, the model predicts whether the object is:



```text

Rock

or

Mine

