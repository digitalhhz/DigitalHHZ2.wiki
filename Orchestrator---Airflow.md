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
* load 


## Implementation


## Test