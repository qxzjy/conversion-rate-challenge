# Conversion Rate Challenge 🎯

<p align="center">
   <img src='./data/logo.png' height='150'>
</p>

## Description

[www.datascienceweekly.org](www.datascienceweekly.org) is a famous newsletter curated by independent data scientists. Anyone can register his/her e-mail address on this website to receive weekly news about data science and its applications !

The data scientists who created the newsletter would like to understand better the behaviour of the users visiting their website. They would like to know if it's possible to build a model that predicts if a given user will subscribe to the newsletter, by using just a few information about the user. They would like to analyze the parameters of the model to highlight features that are important to explain the behaviour of the users, and maybe discover a new lever for action to improve the newsletter's conversion rate.

They designed a competition aiming at building a model that allows to predict the conversions (i.e. when a user will subscribe to the newsletter). To do so, they open-sourced a dataset containing some data about the traffic on their website. To assess the rankings of the different competing teams, they decided to use the **f1-score**.

We're going to try out and compare models to determine which will be the most effective, and then recommend actions to the team to improve the newsletter's conversion rate.

## Notebooks

| Name | Description |
|:-|:-|
| [00_eda.ipynb](./notebooks/00_eda.ipynb) | Basic exploration of the dataset |
| [01_baseline.ipynb](./notebooks/01_baseline.ipynb) | Baseline (Logistic Regression model) |
| [02_lr.ipynb](./notebooks/02_lr.ipynb) | Logistic Regression model |
| [03_rfc.ipynb](./notebooks/03_rfc.ipynb) | Random Forest Classifier model |
| [04_xgbc.ipynb](./notebooks/04_xgbc.ipynb) | XGBoost Classifier model |
| [05_performance_assessment.ipynb](./notebooks/05_performance_assessment.ipynb) | Comparison of models |

## Author

[Maxime RENAULT](https://github.com/qxzjy)