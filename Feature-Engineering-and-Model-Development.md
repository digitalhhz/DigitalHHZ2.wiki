# Feature Engineering and Model Development

In order to train an AI model, features must be extracted from the raw data. This process is called feature engineering. After feature engineering, the AI model can be trained on the basis of these features. In the overview of the [MLPipeline](https://github.com/digitalhhz/DigitalHHZ2/wiki/MLPipeline) the Feature Engineering is the process after the data collection and data provision. In Figure 1 the process steps Feature Engineering and Experimental Pipeline are marked. In the following, these processes and their implementation in the DHHZ are explained.

![Feature Engineering and Experimentation Pipeline](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/ML_Pipeline_FE_EP.jpg)
|:--:|
| <b>Fig.1 - Feature Engineering</b>|

## Feature Engineering
[Feature Engineering](https://towardsdatascience.com/what-is-feature-engineering-importance-tools-and-techniques-for-machine-learning-2080b0269f10) is a technique to creating new variables using statistical an machine learning approaches. The goal of feature engineering is to simplify and speed up data transformations and also increasing model accuracy. A feature itself could be any kind of measurable input for a predictive model. For example a color, temperature or shape. 

To automate this process we use [**_mljar_**](https://github.com/mljar/mljar-supervised). **_mljar_** is an automated machine learning python package for tabular data. In the mljar pipeline the first two steps are the model selection and the data preprocessing which includes the feature engineering. 