# Summary

* [What is an experiment repository?](https://github.com/digitalhhz/DigitalHHZ2/wiki/Experiment-Repository#experiment-repository)
* [How we implemented it](https://github.com/digitalhhz/DigitalHHZ2/wiki/Experiment-Repository#implementation)
* [How you can test it](https://github.com/digitalhhz/DigitalHHZ2/wiki/Experiment-Repository#test)
* [The Code](https://github.com/digitalhhz/DigitalHHZ2/tree/master/mlflow)
* [How to use the mlflow API](https://github.com/digitalhhz/DigitalHHZ2/blob/master/autoML_scripts/training/KI_Lab_training.py)

# Experiment Repository

To understand and track the evolution of the AI model, an experiment repository is essential. In such a repository, we can track the improvement or degradation of the model as we use different data, using specific metrics to assess its quality. In Figure 1 is the Experiment Repository in the [MLPipeline](https://github.com/digitalhhz/DigitalHHZ2/wiki/MLPipeline) marked.   

![Experiment Repository](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/ML_Pipeline_ER.jpg)
|:--:|
| <b>Fig.1 - Experiment Repository</b>|

For the tracking of the results of the experiments we use [mlflow](https://mlflow.org/docs/latest/tracking.html#concepts) as Experiment Repository. [mlflow](https://mlflow.org/docs/latest/tracking.html#concepts) is an open source platform for managing the machine learning lifecycle. In this project we use only a small part of the functionality of [mlflow](https://mlflow.org/docs/latest/tracking.html#concepts). The reach flexibility in the project we run every service in a docker container. This enables the possibility to host every part of the whole system described by the [MLPipeline](https://github.com/digitalhhz/DigitalHHZ2/wiki/MLPipeline) on different machines. As storage of the experiment data we use [MySQL](https://www.mysql.com/de/), where we  store the model type, the kind of the metrics, the metric results, the start time of the experiment and the duration. In figure 2 we can see the interface of the mlflow tracking server and the data of the experiments.

![mlflow interface](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/mlflow.png)
|:--:|
| <b>Fig.2 - mlflow interface</b>|

## Implementation

In this section we implement the area red marked in Figure 3. 

![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/kilab_dag_mlflow.jpg)
|:--:|
| <b>Fig.3 - mlflow</b>|

For the possibility to store the results of the metrics we use a SQL database in the background of mlflow. To do this, we need to start the mlflow server with the `--backend-store-uri` option and enter the credentials and URL of the database. Additionally, we can use the `--default-artifact-root` option to store artifacts like models in an s3 bucket. In this case, we use minio as the artifact root. Below is the mlflow section of the docker-compose.yml used in this project. The entire docker-compose.yml can be found in the code section at [mlflow](https://github.com/digitalhhz/DigitalHHZ2/tree/master/mlflow).


    mlflow:
        restart: always
        build: ./mlflow
        image: mlflow_server
        container_name: mlflow_server_test
        ports:
            - "5010:5000"
        networks:
            - mlflow_net
        env_file:
            - .env
        environment:
            MLFLOW_S3_ENDPOINT_URL: "${MLFLOW_S3_ENDPOINT_URL}"
            AWS_ACCESS_KEY_ID: "${access_key}"
            AWS_SECRET_ACCESS_KEY: "${secret_key}"
        command: mlflow server --backend-store-uri mysql+pymysql://${mysql_user}:${mysql_password}@db:3306/mlflow --default-artifact-root s3://mlflowartifact/ --host 0.0.0.0      
        depends_on: 
            - db

To save the data, they are transferred to the mlflow server via an API. In the following a script is shown in which the results of the AI model are sent to the MLflow server.

![](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/mlflow_code.png)

You can find the complete script under the [code section of autoML](https://github.com/digitalhhz/DigitalHHZ2/blob/master/autoML_scripts/training/KI_Lab_training.py).

## Test

To use the mlflow interface you have to start the [mlflow docker-compose](https://github.com/digitalhhz/DigitalHHZ2/tree/master/mlflow) and load the page with `*hostname_of_your_server*:5000` in your browser. Afterwards you will see the start page of mlflow.