## Motivation
A Machine Learning Pipeline produces many different artifacts. 
These artifacts are either end results of the Machine Learning Pipeline and need to be stored in a Version Control Environment.
Or they are input artifacts for other services later in the Pipeline and therefore need to be stored in a central Data Storage, which can be accessed from distributed services other the network.
For both types of requirements we us MinIO - a Multi-Cloud Object Storage.
MinIO is an open source Object Storage that implements the popular S3 interface and can run in every cloud environment.
Therefore it enables us to install it on a local Computer in the KI Lab whilst still providing the capabilities to deploy the service to a cloud provider, like AWS, GCP or Azure and scale it in a Kubernetes cluster.

To provide insight in the data handling, every service has its own storage bucket (storage unit) and its own user.
The service writes all the artifacts it produces into its bucket and can read other buckets to access the results of other services.
This architecture makes it easier to understand who created an artifacts and because every service has its own user, every data change can get mapped to a single service, which is very helpful for debugging.

## Getting Started

### Prerequirements of the remote host
* Docker installed
* Docker Compose installed
* Portainer installed

### Installation
* LogIn to Portainer
* navigate to the App Templates Page
* select MinIO

![](https://github.com/digitalhhz/DigitalHHZ2/blob/28ea124ddb1e0ecc3ffde2a7b9bef1e2471367ea/WikiPictures/installMinIO.png)

* give the container a name as well a a root user and root user password (they are later used to access the console)
* press 'Deploy the Container'
* wait for the deployment to finish 
* open a new browser tab and navigate to 'http://$host-ip$:9001/login'
* insert root user and password

![](https://github.com/digitalhhz/DigitalHHZ2/blob/8df515d9e960e5358beef1b712fe0bea1ef200a5/WikiPictures/minIOConsole.png)

* if your page looks like this, just without buckets, you successfully finished the installation process :)

## Implementation
To implement the data structure create the buckets:
* database
* mlflowartifact
* dvcstore
* evidently

To implement the user structure create users for the services:
* influxdb
* mlflow
* dvc
* evidently
save the credentials of every user, they are later used to in the scripts of every service.
Give every user write access to its bucket and read access to every other bucket.

## Test
### Test MinIO Console
* open a new browser tab and navigate to 'http://$host-ip$:9001/login'
* login with root credentials
* create new bucket
* upload file to bucket
* download file from bucket
> Test is successful when the file size and name of the uploaded file is the same as the downloaded file

### Test S3 interface
* load the following python script on a host that has network access to the MinIO Container:

`from minio import Minio
from minio.error import S3Error


def main():
    # Create a client with the MinIO server playground, its access key
    # and secret key.
    client = Minio(
        "$host-ip$:9000",
        access_key="$minio-user$",
        secret_key="$minio-user-password$",
        secure=False
    )

    # Make 'file_uploader' bucket if not exist.
    found = client.bucket_exists("fileuploader")
    if not found:
        client.make_bucket("fileuploader")
    else:
        print("Bucket 'fileuploader' already exists")

    # Upload 'file_uploader.py' as object name
    # 'file_uploader.py' to bucket 'file_uploader'.
    client.fput_object(
        "fileuploader", "file_uploader.py", "./file_uploader.py",
    )
    print(
        "'file_uploader.py' is successfully uploaded as "
        "object 'file_uploader.py' to bucket 'fileuploader'."
    )


if _name_ == "_main_":
    try:
        main()
    except S3Error as exc:
        print("error occurred.", exc)`

* replace host-ip, MinIO-user and MinIO-user-password with your information
* create an file with the name 'file_uploader.py' 
* run the script
* check the terminal for 'file_uploader.py' is successfully uploaded as object 'file_uploader.py' to bucket 'fileuploader'.
* double check if the file exists using the console
> the test is successful when there are no errors on the terminal and the file can be downloaded using the console 
