## Summary

* [What is versioning used for and how does it work](https://github.com/digitalhhz/DigitalHHZ2/wiki/Versioning---DVC-and-Git#Background)
* [How we implemented it](https://github.com/digitalhhz/DigitalHHZ2/wiki/Versioning---DVC-and-Git#implementation)
* [How you can reproduce it](https://github.com/digitalhhz/DigitalHHZ2/wiki/Versioning---DVC-and-Git#Getting-started)
* [How you can test it](https://github.com/digitalhhz/DigitalHHZ2/wiki/Versioning---DVC-and-Git#Testing)
* [Docker files](https://github.com/digitalhhz/DigitalHHZ2/tree/master/dvc)
* [Source files](https://github.com/digitalhhz/DigitalHHZ2/tree/master/dvc_scripts)

## Background
Source control and versioning is a core feat in every software-related project. It is required to track and manage changes in the project and also to retrieve former statuses at a given time.

In conventional software projects a version control system for source code (e.g git, SVN, etc.) in conjunction with a database (e.g. MySQL, SQLite, etc.) often suffice to keep code and data readily accessible to developers and users in any given version. For an ML project it is also necessary to **track and version-control models on top** that. Therefore, [Data Version Control (DVC)](https://dvc.org/) was used in this project for storage and versioning of the generated models.

In our pipeline

### In the pipeline
With the previously described [structure of the pipeline](https://github.com/digitalhhz/DigitalHHZ2/wiki/MLPipeline#Identification) in mind one can identify the two parts where versioning is required to keep the flow consistent (see Fig.1):
 * at the end of the *Training DAG* putting files under version control (referred to as _Upload or Push_)
 * at the beginning of the *Prod DAG* retrieving given versions of files (referred to as _Download or Pull_)

At the end of the Training DAG the model, other relevant metafiles such as the query and the Model Card that were generated in the previous steps of the Training DAG need to be stored and versioned.
At the beginning of the Prod DAG any previously trained model that a user has chosen (e.g. based on the contents of its Model Card) needs to be retrieved from the storage by using its versioning information to put it into production and run further tests. Both, these functionalities are provided by the dvc-container in the pipeline.

In our pipeline the following files and information are version controlled:
 * the [model development stage's](https://github.com/digitalhhz/DigitalHHZ2/wiki/Feature-Engineering-and-Model-Development#model-development) output files (e.g. the 'pickle'-file serialized as '*.pkl, as well as )
 * the leaderboard of the [experiment repository](https://github.com/digitalhhz/DigitalHHZ2/wiki/Experiment-Repository)
 * the [Model Card](https://github.com/digitalhhz/DigitalHHZ2/wiki/Documentation---Model-Cards) that was generated using the model's metadata
 * the query that was used to get the model's training data from the database

![dvc-container](https://user-images.githubusercontent.com/34109730/163215815-c2f8a3c1-d1ac-4d1b-aaec-d8f1dc870a8f.jpg)
|:--:|
| <b>Fig.1 - Versioning in the ML pipeline</b>|

### DVC with git and Minio/S3
In the following it is described how DVC together with git and Minio is used in the presented machine learning pipeline for thorough source control and versioning of the models, Model Cards, and database queries.

DVC is able to version control potentially very large files such as data files or trained ML models. To do that it functions as a linker between the source control tool Git and data stores such as Amazon S3, Google Cloud Storage and more. For any data file or directory that is added to DVC and then saved in the connected data store, a metafile is generated which is directly linked to the original contents of the file or directory. This metafile can then be version controlled with Git (see Fig.2). Every version of the file in question that was stored in this way can then be retracted later in time. Thus, version control of said file or directory is achieved.
![Flowchart](https://dvc.org/img/flow.gif)
|:--:|
| <b>Fig.2 - DVC with git (src.: https://dvc.org/img/flow.gif)</b>|

## Implementation
As depicted above in Fig. 1 both the Upload and Download parts of the source control and versioning functionalities in the dvc-container use the following tools and storages:
 * Github repository [*cogitat*](https://github.com/digitalhhz/cogitat)
 * MinIO S3 bucket *dvcstore*
 * Data Version Control DVC

### Upload - Training DAG
The steps taken after a model is trained for versioning and data storage are combined in the [training.py-file](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/training.py) and are the following:
 * run [loadModelFromS3.py](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/loadModelFromS3.py): This downloads all relevant files for the newly trained model from the Mlflow-bucket.
 * run [loadQueryFromS3.py](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/loadQueryFromS3.py): This downloads the database query used to get the model's training data from the database-bucket.
 * run [createModelcard.py](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/createModelcard.py): This generates the Model Card according to the implementation described [here](https://github.com/digitalhhz/DigitalHHZ2/wiki/Documentation---Model-Cards#Implementation)
 * run [dvc-push.sh](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/dvc-push.sh): This last step is the most important and is explained in detail below

Firstly, the previously downloaded model data file directory is added to dvc to include it in the versioning and generate the metafile *data.dvc*: `dvc add data --to-remote`. The contents of the data directory are then committed and pushed to the remote data store `dvc commit` & `dvc push --remote kilab-remote`. Now, the newly generated metafile *data.dvc* along with the Model Card and the database query are staged for Git `git add -f ./data.dvc`, `git add modelcard`, `git add query` and committed to Git `git commit -m "Update Model"`. Finally, all the committed changes are pushed to the remote Git repo `git push origin HEAD:master --force`.

### Download - Prod DAG
The steps taken to retrieve a specific version of a model to deploy to production are combined in the [prod.py-file](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/prod.py) and are the following:
 * run [dvc-pull.sh](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/dvc-pull.sh): This first cleans the local Git repo and then checks out the specified commit `git checkout $gitcommithash` before pulling the model version that is referenced in the *data.dvc* file to the local file system `dvc pull --remote kilab-remote`.
 * run [uploadModelAndQueryToS3.py](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/uploadModelAndQueryToS3.py): This uploads the now available model files to the mlflow-bucket to be used for production. Also, it uploads the query for the model's training data to the evidently bucket for later examination of data drift.
 * run [git-checkout-master.sh](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/git-checkout-master.sh): This resets the Git checkout to the latest commit on the master branch.

## Getting started
To reproduce this portion of the pipeline one needs the following:
 * S3 bucket credentials for DVC (access-key and secret-key)
 * Git user with a personal access token to the [Cogitat repository](https://github.com/digitalhhz/cogitat)
 * docker installed on the host machine

Copy the [DVC Docker-directory](https://github.com/digitalhhz/DigitalHHZ2/tree/master/dvc_docker) to your machine and copy the [dvc-scripts directory](https://github.com/digitalhhz/DigitalHHZ2/tree/master/dvc_scripts) into this folder and rename it to "scripts". Then create an .env file in the DVC Docker directory in which the following identifiers need to be included and the resepective values (your credentials) need to be specified:
```
S3_USER_DVC="your-dvc-s3-bucket-user-name"
S3_SECRET_DVC="your-dvc-s3-bucket-secret-name"
GIT_USER="your-git-user-name"
GIT_ACCESS_TOKEN="your-git-personal-access-token"
```
Finally start the Docker container using the [DVC docker-compose yaml-file](https://github.com/digitalhhz/DigitalHHZ2/tree/master/dvc_docker/docker-compose.yml).

## Testing
 * Connect to the dvc-container using `docker exec -it dvc-control bash`
 * Navigate to the Git repository using `cd /app/cogitat`
 * Create a directory named data using `mkdir data`
 * Create a dummy file in the data directory using `cat>test.csv` and add some content
 * Run the individual files in the order that is given above, using `python3 /app/scripts/filename.py` or `bash /app/scripts/filename.sh` (excluding [training.py](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/training.py) and [prod.py](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/prod.py)) and validate the expected behavior by checking your MinIO buckets, the '/app/cogitat/' directory in your dvc-container and the [Cogitat repository](https://github.com/digitalhhz/cogitat) after every execution