## Background
In their 2019 paper [Model Cards for Model Reporting](https://arxiv.org/pdf/1810.03993.pdf) Mitchell et al. introduced their framework of Model Cards as a form of documentation accompanying AI models. The proposed Model Cards represent a concentration of core information on trained AI models in a human-readable and -understandable format with the goal of clarifying e.g. the model's details, version, training data, intended use cases and limitations to the user.

To provide such information for every model that the presented ML-pipeline trains, a Model Card is generated which is then stored and versioned along with the respective model. Based on Nicole Sobus' research in her 2021 Bachelors thesis *Explainable artificial intelligence* which includes a comparison between [Google Model Cards](https://modelcards.withgoogle.com/about) and [DAG-Cards](https://doi.org/10.48550/arXiv.2110.13601), Google Model Cards were chosen for usage, because their setup is more intuitive and because they target internal and external users.

The Model Cards are created in html and markdown formats and provide an easy-to-use access for future users to "browse" through the automatically trained models.

## Created Model Cards
The Model Cards contain the following fields:
* Overview
  * Version
  * Data Query
  * Owners
  * Licenses and References
* Considerations
  * Intended Users
  * Use Cases

See the latest generated Model Card in [markdown](https://github.com/digitalhhz/cogitat/blob/master/modelcard/model_card.md) and [html-format](https://htmlpreview.github.io/?https://github.com/digitalhhz/cogitat/blob/master/modelcard/model_card.html) following these links. For reference a screenshot of the html-version is located below.
![HTML Model Card](https://github.com/digitalhhz/DigitalHHZ2/blob/master/WikiPictures/model-card-html.jpg)
|:--:|
| <b>Fig.1 - Model Card (html)</b>|

## Implementation

## Run and Test
To keep every documentation aspect consistent and closely related, the Model Card generation runs in the same container as the data and model versioning functionalities of the pipeline. Therefore, please refer to the [Implementation section](https://github.com/digitalhhz/DigitalHHZ2/wiki/Versioning---DVC-and-Git#Implementation) on the [Versioning page](https://github.com/digitalhhz/DigitalHHZ2/wiki/Versioning---DVC-and-Git) recreate, run and test the Model Card generation