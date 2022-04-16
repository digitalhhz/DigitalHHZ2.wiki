# Summary

* [What is feature engineering?](https://github.com/digitalhhz/DigitalHHZ2/wiki/Feature-Engineering-and-Model-Development#feature-engineering)
* [The Model development](https://github.com/digitalhhz/DigitalHHZ2/wiki/Feature-Engineering-and-Model-Development#model-development)
* [How we implemented it](https://github.com/digitalhhz/DigitalHHZ2/wiki/Feature-Engineering-and-Model-Development#implementation)
* [How we get the model productive](https://github.com/digitalhhz/DigitalHHZ2/wiki/Feature-Engineering-and-Model-Development#implementation-productive-dag)
* [How you can test the model](https://github.com/digitalhhz/DigitalHHZ2/wiki/Feature-Engineering-and-Model-Development#test)
* [The code](https://github.com/digitalhhz/DigitalHHZ2/tree/master/autoML_scripts)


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
The model development is performed in the Experimentation Pipeline shown in Figure 1. Here the new generated features are used to train an AI model. After ingestion of the preprocessed data, the data are validated and divided in test and train data. Then the AI model is build, trained and the results evaluated. All these process steps are implemented by **_mljar_**. After successful completion of the [mljar pipeline](https://github.com/mljar/mljar-supervised), a trained and evaluated AI model is available. The results are described in documents and graphics and stored together with the model in a [minio](https://min.io/) bucket (Data Store).

## Implementation
For the implementing of the Feature Engineering and Experimental Pipeline we created a Docker container based on the [python:3.8](https://hub.docker.com/_/python) image from Docker Hub. This container was extended with an ssh server, through which the orchestrator ([Apache Airflow](https://airflow.apache.org/)) controls the Python script to use **_mljar_** and the storage connection to [minio](https://min.io/). The following section implements the area marked in red in Figure 3

![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/kilab_dag_autoML.jpg)
|:--:|
| <b>Fig.3 - autoML training container</b>|

In the following you can see the Dockerfile.

`FROM python:3.8` <br />
`RUN apt-get update && \` <br />
&emsp; `apt-get install -y --allow-unauthenticated openssh-server g++ && \` <br />
&emsp; 	`mkdir /var/run/sshd && \` <br />
&emsp;	`echo 'root:*mypassword*' | chpasswd && \` <br />
&emsp;	`sed -i -E 's/#\s*PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config && \`<br />
&emsp;	`sed 's@session\s*required\s*pam_loginuid.so@session optional pam_loginuid.so@g' -i /etc/pam.d/sshd && \` <br />
&emsp; 	`apt-get clean` <br />
`RUN apt-get install curl` <br />
`COPY requirements.txt requirements.txt` <br />
`COPY .env /opt/.env` <br />
`COPY KI_Lab_training.py /opt/KI_Lab_training.py` <br />
`COPY KI_Lab_production.py /opt/KI_Lab_production.py` <br />
`RUN pip3 install -r requirements.txt` <br />
`WORKDIR /opt` <br />
`EXPOSE 22` <br />
`CMD ["/usr/sbin/sshd", "-D"]` <br />

In the Python script, we first load the data from the data store with the following code snippet:
![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/load_data.png)

After that, they are split using the scikit-learn function [train_test_split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html):

![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/split_data.png)

And with the prepared data we train the model:

![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/train_model.png)

After the training we save the model and the documentation on the Data Store:

![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/save_model.png)

### Implementation productive DAG

A Python application was developed to use the trained AI model. For model inference, a REST API was developed to send json data to the model and get back a predicted value in json format. Flask was used to implement the REST API. By calling the REST API, the current model is loaded from the Minio bucket, the data sent by the user is set as input data, and the predicted value is returned. 

This is implemented by the following code snipped:
![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/API.png)

You will find the complete scripts under the section [code](https://github.com/digitalhhz/DigitalHHZ2/tree/master/autoML_scripts).

### Test

You can test the current model by using cURL with the following command:

`curl -X POST -H "Content-type: application/json" -d "{\"illuminance\": 1740, \"time\": 1646929817047649523,\"temperature\": 17.40}" "http://127.0.0.1:5000/prediction"`

This model predicted the occupancy in the room by the using the features illuminance, the temperature and the time. 



