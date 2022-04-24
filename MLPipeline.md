# The MLPipeline

The goal of the project is to create an autonomous machine learning pipeline that preprocesses data from the [KILab](https://github.com/digitalhhz/DigitalHHZ2/wiki/KI-Lab)(AI Lab) data store, trains an AI model, documents and evaluates the model, and runs it in a production environment. The focus is on the use of software engineering methods such as CI/CD, monitoring, logging, versioning, documentation and the extension by explainability over all process steps outlined in Figure 1. In the following table, we list the software practices and how we implemented it:

| Software practice               | Implementation
|:-------------------------------:|:-------------------------------:|
|Continuous Integration|Apache Airflow to schedule the creation of machine learning artifacts|
|Continuous Deployment|Apache Airflow to automatically deploy new models to a production environment|
|Monitoring|[EvidentlyAI](https://docs.evidentlyai.com) to evaluate and monitore data from ML Models| 
|Logging|Apache Airflow logging, [MLflow](https://github.com/digitalhhz/DigitalHHZ2/wiki/Experiment-Repository) for the logging of the model improvement through metrics
|Versioning| [DVC](https://dvc.org/) with Git and [S3 using MinIO](https://min.io/) to source control code, data and models|
|Documentation| [Model Cards](https://github.com/digitalhhz/DigitalHHZ2/wiki/Documentation---Model-Cards) to document the version oft the model, the owners, the licence, the references and the use case|


![ML Pipeline](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/ML_Pipeline.jpg)
|:--:|
| <b>Fig.1 - MLPipeline</b>|

## The Implementation

For the implementation of the in Figure 1 described MLPipeline wehave developed two [Apache Airflow DAGs](https://airflow.apache.org/docs/apache-airflow/stable/concepts/dags.html) shown in Figure 2. The first DAG is the training DAG with the task of transferring data from the [KILab](https://github.com/digitalhhz/DigitalHHZ2/wiki/KI-Lab) data store ([InfluxDB](https://docs.influxdata.com/influxdb/v2.1/)) to the [Minio Object Storage](https://min.io/), then launching the autoML Docker container to train and document the AI model, and then launching the DVC container to version the data used and the AI model and create a [Model Card](https://modelcards.withgoogle.com/about).

The second DAG is the productive DAG, which is tasked with pulling a given model and its associated [Model Card](https://modelcards.withgoogle.com/about) using the versioning concept and pushing it into the [Minio Object Storage](https://min.io/). The model is then loaded into a production environment to make the model accessible to the end user via a REST API. The output of the model and the data used are checked by [evidentlyai](https://docs.evidentlyai.com/) to detect data drift.

![DAG](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/kilab_dag.jpeg)
|:--:|
| <b>Fig.2 - The Implementation</b>|