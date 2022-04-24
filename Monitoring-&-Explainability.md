* 
* [How we implemented it](https://github.com/digitalhhz/DigitalHHZ2/wiki/Versioning---DVC-and-Git#implementation)
* [How you can reproduce it](https://github.com/digitalhhz/DigitalHHZ2/wiki/Versioning---DVC-and-Git#Getting-started)
* [How you can test it](https://github.com/digitalhhz/DigitalHHZ2/wiki/Versioning---DVC-and-Git#Testing)
* [Docker files](https://github.com/digitalhhz/DigitalHHZ2/tree/master/dvc_docker)
* [Source files](https://github.com/digitalhhz/DigitalHHZ2/tree/master/dvc_scripts)

# Motivation 

Today, data is generated and evaluated everywhere. When you enter data into a system, you expect a result. This way you can understand what the system has been doing. This understanding is called explainability. The more complex the processes become, the more difficult it becomes to explain them. However, this is a prerequisite in order to be able to understand the system and thus be able to bring security with you. This is where surveillance comes into play. Monitoring and explainability go hand in hand in data analysis.

In this project we used the open source framework [Evidently](https://docs.evidentlyai.com) for explainability. This framework allows the user to test, evaluate and monitor ML models. The model is trained with a data set and then receives the data set that is to be tested. After profiling, the data is output in a dashboard and thus presented visually to the user. 3 report options can be displayed to the user. These are [Data Drift ](https://docs.evidentlyai.com/reports/data-drift), [Target Drift](https://github.com/evidentlyai/evidently#1-interactive-visual-reports) and [Model Performance](https://github.com/evidentlyai/evidently#1-interactive-visual-reports). This ensures both monitoring and explainability. In summary, the functionality can be described as follows. The data is loaded and then analyzed for drift. If a data drift is detected, this drift is displayed on the dashboard. Now it is important to understand this drift. Depending on which variables are output, the user has the option of explaining this drift exactly.

![image](https://user-images.githubusercontent.com/83087143/164996189-171aa307-9abe-49ea-874d-bf8d774ddaa1.png)
|:--:|
| <b>Fig.1 - Part in Feature Engineering </b>|


***

# Getting Started

## Prerequirements of the remote host

* [Docker installed](https://docs.docker.com/get-docker/)
* [Docker Compose installed](https://docs.docker.com/compose/install/)

## Installation

* [Install evidently](https://github.com/evidentlyai/evidently#woman_technologist-installing-from-pypi)
* [Install Jupiter Notebook (optional)](https://github.com/evidentlyai/evidently#mac-os-and-linux)


***

# Interpretation

As can be seen in the evaluation, this consists of the following categories. Feature, Type, Reference Distribution, Current Distribution, the Datadrift and the P-Value. The features consist of the following variables. The time, occupancy, the temperature, the illuminance and the name. The function amounts to constantly comparing the reference data set with the new data set. If the data drift is too large, the system must be retrained.

![image](https://user-images.githubusercontent.com/83087143/163220770-fd806d9b-4f0b-4a4a-bea3-39fe7a0b990c.png)
|:--:|
| <b>Fig.2 - Drift detection </b>|

## Temperature 

The temperature is shown in this diagram. The green line is the mean while the green box represents the standard deviation.

The diagram can be interpreted as follows. The week consists of 7 days. For the first 5 curves, a parallel in temperature can be seen, while the last two curves show a drop in temperature. This means that the first 5 curves reflect Monday to Friday. While the last two corners represent the weekend. In the first week, the room was visited on Mondays and Tuesdays, while the room was not visited from Wednesday to Sunday. The heating is probably turned off here on Saturdays and Sundays, which is why there was a drop in temperature. In the third week, there is not much of a difference, suggesting that the room was not visited. Temperatures plummeted over the weekend, suggesting snow. In the 4th week, a larger visitor can be seen in the room again. This theory is supported by the further diagrams.

![image](https://user-images.githubusercontent.com/83087143/163224650-eb9ebab5-3061-419e-9593-63d6ceb125ea.png)
|:--:|
| <b>Fig.3 - Temperature </b>|



## Illuminance

As with the temperature, the same distribution can be seen with the illuminance. A longer duration of brightness can also be seen due to the time difference. This is indicated by the higher peak.

![image](https://user-images.githubusercontent.com/83087143/163226161-02a21699-0bac-4219-8cf0-4aae0406c443.png)
|:--:|
| <b>Fig.4 - Illuminance </b>|


## Occupancy

The occupancy shows whether the room was visited (1) or not visited (0). Viewing the chart supports the previous theories. The room was used sporadically or frequently.

![image](https://user-images.githubusercontent.com/83087143/163227483-82053ff3-8127-4f50-bde2-0491de2e82b4.png)
|:--:|
| <b>Fig.5 - Occupancy </b>|




