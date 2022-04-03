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

## Implementation


## Test