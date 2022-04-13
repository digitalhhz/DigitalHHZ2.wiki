## Background
Source control and versioning is a core feat in every software-related project. It is required to track and manage changes in the project and also to retrieve former statuses at a given time.
In conventional software projects a version control system for source code (e.g git, SVN, etc.) in conjunction with a database (e.g. MySQL, SQLite, etc.) often suffice to keep code and data readily accessible to developers and users in any given version. For an ML project it is also necessary to track and version-control models on top that. Therefore, [Data Version Control (DVC)](https://dvc.org/) was used in this project for storage and versioning the generated models.

## In the pipeline
With the previously described [structure of the pipeline](https://github.com/digitalhhz/DigitalHHZ2/wiki/MLPipeline#Identification) in mind one can identify the two parts where versioning is required to keep the flow consistent (see Fig.1):
 * at the end of the *Training DAG* (referred to as _Upload or Push_)
 * at the beginning of the *Prod DAG* (referred to as _Download or Pull_)

At the end of the Training DAG the model, other relevant metafiles such as the query and the Model Card that were generated in the previous steps of the Training DAG need to be stored and versioned.
At the beginning of the Prod DAG any previously trained model that a user has chosen (e.g. based on the contents of its Model Card) needs to be retrieved from the storage by using its versioning information to put it into production and run further tests. Both, these functionalities are provided by the dvc-container in the pipeline.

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
As explained above there is two portions 
 - In Verbindung mit Model registry des ursprüngl. DAGs bringen.
 - Prod und training dag

As depicted above in Fig. 1 both the Upload and Download parts of the source control and versioning functionalities use the following tools and storages:
 * Github repository [*cogitat*](https://github.com/digitalhhz/cogitat)
 * MinIO S3 bucket *dvcstore*
## Getting started
include Model Card
## Testing
include Model Card