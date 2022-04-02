# Feature Engineering and Model Development

In order to train an AI model, features must be extracted from the raw data. This process is called feature engineering. After feature engineering, the AI model can be trained on the basis of these features. In the overview of the [MLPipeline](https://github.com/digitalhhz/DigitalHHZ2/wiki/MLPipeline) the Feature Engineering is the process after the data collection and data provision. In Figure 1 the process steps Feature Engineering and Experimental Pipeline are marked. In the following, these processes and their implementation in the DHHZ are explained.

![Feature Engineering and Experimentation Pipeline](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/ML_Pipeline_FE_EP.jpg)
|:--:|
| <b>Fig.1 - Feature Engineering</b>|

## Feature Engineering
[Feature Engineering](https://towardsdatascience.com/what-is-feature-engineering-importance-tools-and-techniques-for-machine-learning-2080b0269f10) is a technique to creating new variables using statistical an machine learning approaches. The goal of feature engineering is to simplify and speed up data transformations and also increasing model accuracy. A feature itself could be any kind of measurable input for a predictive model. For example a color, temperature or shape. 

To automate this process we use [**_mljar_**](https://github.com/mljar/mljar-supervised). **_mljar_** is an automated machine learning python package for tabular data. In the [mljar pipeline](https://github.com/mljar/mljar-supervised) (shown in Figure 2) the first two steps are the model selection and the data preprocessing which includes the feature engineering. The new created features are stored as csv files (Feature Store in the [MLPipeline](https://github.com/digitalhhz/DigitalHHZ2/wiki/MLPipeline)) and illustrated in different kinds of charts. 

![mljar pipeline](https://raw.githubusercontent.com/mljar/mljar-examples/master/media/AutoML_overview_mljar_v3.svg)
|:--:|
| <b>Fig.2 - mljar pipeline</b>|

## Model Development
The model development is performed in the Experimentation Pipeline shown in Figure 1. Here the new generated features are used to train an AI model. After ingestion of the preprocessed data, the data are validated and divided in test and train data. Then the AI model is build, trained and the results evaluated. All these process steps are implemented by **_mljar_**. After successful completion of the [mljar pipeline](https://github.com/mljar/mljar-supervised), a trained and evaluated AI model is available. The results are described in documents and graphics and stored together with the model in a minio bucket (Data Store).