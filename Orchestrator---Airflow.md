## Summary
* [Why do we need Airflow?](https://github.com/digitalhhz/DigitalHHZ2/wiki/Orchestrator---Airflow#motivation)
* [How to install Airflow?](https://github.com/digitalhhz/DigitalHHZ2/wiki/Orchestrator---Airflow#getting-started)
* [Further steps to integrate Airflow in the ML Pipeline?](https://github.com/digitalhhz/DigitalHHZ2/wiki/Orchestrator---Airflow#implementation)
* [How to Test if everything works correctly?](https://github.com/digitalhhz/DigitalHHZ2/wiki/Orchestrator---Airflow#test)

## Motivation
To orchestrate all the tasks to the services we need a tool which tells the services when they have to execute a certain task.

Therefore we use Apaches Airflow, a platform created to programmatically author, schedule and monitor workflows.

Airflow is a distributed Task Scheduler, where the tasks and dependencies are defined in a python script.

Airflows main concept is the Directed Acyclic Graph (DAG), where every node is a task and the connections between the nodes define when which task needs to be executed.

The DAG itself can then be scheduled to run in a defined interval.

To Monitor these DAGs Airflow provides a web application, where the state and history of every DAG gets displayed.

It also provides the abilities to manually trigger a DAG and inspect the LOGs of the executed Tasks.

We build two Airflow DAGs, one Training DAG, which creates a new machine learning model and commits it to the model repository. 

And one Production DAG, which loads a specific model and deploy it to a production environment.

## Getting Started
### Requirements
* Docker installed
* Docker Compose installed

### Installation
* download this Docker Compose file to the host:
[docker-compose.yaml](https://github.com/digitalhhz/DigitalHHZ2/blob/4e7f832f30844aba4e04808015bbb345ce9c0592/airflow_scripts/docker-compose.yaml)
* replace ${_AIRFLOW_WWW_USER_PASSWORD} with a secure password
* execute 'docker-compose up -d' in the same directory with the compose file
* wait for the docker daemon the build the containers und run the initialization steps (might take few minutes)
* open http://$host-ip$:8080/home in your browser
* login to the service with the login credentials you declared
* if the page looks like this, then you successfully finished the installation:
![](https://github.com/digitalhhz/DigitalHHZ2/blob/5948501c5732f2f83daeb6910eb0eadca6bd1ca3/WikiPictures/airflowConsole.png)

### Optional
We use the 'DAGs Code Editor' Plugin from andreax79, which provides a Code Editor and Version Explorer inside the Airflow Web Console.

It is not required to use is, but makes the DAG handling more efficient.

To install the Plugin docker exec in the container and execute the following commands:

*  pip install airflow-code-editor
*  pip install black

Then restart the Airflow Web Server.

If you reload the Airflow Web Console you can navigate to Admin --> DAGs Code Editor.

Here you can create new DAGs as well as edit existing ones, it should look like this:

![](https://github.com/digitalhhz/DigitalHHZ2/blob/e46dfb5ff8d86a7c7d53d800f630477f63bcb354/WikiPictures/DAGsCodeEditore.png)


## Implementation
To implement the Training and Production DAG load these two python scripts into the airflow_webserver container into the airflow folder.
[ProdDAG.py](https://github.com/digitalhhz/DigitalHHZ2/blob/e46dfb5ff8d86a7c7d53d800f630477f63bcb354/airflow_scripts/ProdDAG.py)

[TrainingDAG.py](https://github.com/digitalhhz/DigitalHHZ2/blob/38d3fa03ac7dc098bb63dfb8f1d6f8fee4f66940/airflow_scripts/TrainingDAG.py)

Then execute them with:
`python3 TrainingDAG.py`
`python3 ProdDAG.py`

This execution only needs to be done, when creating a new DAG, if you want to change one you can simply edit the python file and save it.

After the next reload of the Web Console you will see the changes.

### Connections
Before the DAG can be executed successfully all services need to get connected to airflow.

The DAGs use the SSH Operator to connect to the container and execute a specific script or command.

Connections get declared on the Admin --> Connections Tab, where a connection for every service needs to be created.

create the following connections:

![](https://github.com/digitalhhz/DigitalHHZ2/blob/184cdb02acc5570f30a327418e042dda03391a40/WikiPictures/AirflowConnection.png)

Use the login credentials of the services as Username and Password and make sure you use the same connection id, otherwise you need to change it in the corresponding DAG python scripts.

After you added the Connections, and all other services are up and running, you can open the TrainDAG and ProdDAG and trigger them.

### Inspect Prod DAG
When you open the ProdDAG you can inspect different Tabs, four of the are the most important and should look after a few runs like this:

* Tree Tab contains the latest runs of the tasks and displays the status of every Task, by clicking on the Task you can inspect the Logs of the task and add more information, this comes in handy for debugging purposes

![](https://github.com/digitalhhz/DigitalHHZ2/blob/79cee7afd410722981f1713a7e4258abd8bdbbee/WikiPictures/AirflowTree.png)

* Graph Tab visualizes the dependencies between the tasks and displays the status of the latest runs

![](https://github.com/digitalhhz/DigitalHHZ2/blob/79cee7afd410722981f1713a7e4258abd8bdbbee/WikiPictures/AirflowGraph.png)

* Task Duration displays the time it took for every task to finish over the last runs

![](https://github.com/digitalhhz/DigitalHHZ2/blob/79cee7afd410722981f1713a7e4258abd8bdbbee/WikiPictures/AirflowTime.png)

## Test
### Training DAG
* To test airflow all other services need to be up and running and need to be accessible from airflow
* Trigger the TrainingDAG and open the Graph Tab
* When after a few minutes all buttons light up green and a machine learning model is in the MLflow Bucket of airflow the Test is successful

### ProdDAG
* To test airflow all other services need to be up and running and need to be accessible from airflow
* Treffer the ProdDAG and open the Graph Tab
* When after a few minutes all buttons light up green the Test is successful