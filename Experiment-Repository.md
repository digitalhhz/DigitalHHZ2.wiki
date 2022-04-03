# Experiment Repository

To understand and track the evolution of the AI model, an experiment repository is essential. In such a repository, we can track the improvement or degradation of the model as we use different data, using specific metrics to assess its quality. In Figure 1 is the Experiment Repository in the [MLPipeline](https://github.com/digitalhhz/DigitalHHZ2/wiki/MLPipeline) marked.   

![Experiment Repository](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/ML_Pipeline_ER.jpg)
|:--:|
| <b>Fig.1 - Experiment Repository</b>|

For the tracking of the results of the experiments we use [mlflow](https://mlflow.org/docs/latest/tracking.html#concepts) as Experiment Repository. [mlflow](https://mlflow.org/docs/latest/tracking.html#concepts) is an open source platform for managing the machine learning lifecycle. In this project we use only a small part of the functionality of [mlflow](https://mlflow.org/docs/latest/tracking.html#concepts). The reach flexibility in the project we run every service in a docker container. This enables the possibility to host every part of the whole system described by the [MLPipeline](https://github.com/digitalhhz/DigitalHHZ2/wiki/MLPipeline) on different machines. As storage of the experiment data we use [MySQL](https://www.mysql.com/de/), where we  store the model type, the kind of the metrics, the metric results, the start time of the experiment and the duration. In figure 2 we can see the interface of the mlflow tracking server and the data of the experiments

![mlflow interface](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/mlflow.png)
|:--:|
| <b>Fig.2 - mlflow interface</b>|

## The Implementation

In this section we implement the area red marked in Figure 3. CODE EINFÜGEN UND SO ZEUG!!!!!!!!!!!!!!!!!!!!!!!!!!!

![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/kilab_dag_mlflow.jpg)
|:--:|
| <b>Fig.3 - mlflow</b>|