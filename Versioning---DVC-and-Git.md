## Background
In conventional software projects a version control system for source code (e.g git, SVN, etc.) in conjunction with a database (e.g. MySQL, SQLite, etc.) often suffice to keep code and data readily accessible to developers and users in any given version. For an ML project it is also necessary to track and version-control models on top that. Therefore, [Data Version Control (DVC)](https://dvc.org/) was used in this project for storage and versioning the generated models.

In the following it is described how DVC together with git is used in the presented machine learning pipeline for thorough source control and versioning of the models, Model Cards, and database queries.

![Flowchart](https://dvc.org/img/flow.gif)
|:--:|
| <b>Fig.1 - DVC with git (src.: https://dvc.org/img/flow.gif)</b>|

## Implementation
 - In Verbindung mit Model registry des ursprüngl. DAGs bringen.
 - Prod und training dag
## Getting started
include Model Card
## Testing
include Model Card