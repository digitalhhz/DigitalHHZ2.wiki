## Summary

* [What are Model Cards and what is documented](https://github.com/digitalhhz/DigitalHHZ2/wiki/Documentation---Model-Cards#Background)
* [What are the contents of our model cards](https://github.com/digitalhhz/DigitalHHZ2/wiki/Documentation---Model-Cards#Created-Model-Cards)
* [How we implemented it](https://github.com/digitalhhz/DigitalHHZ2/wiki/Documentation---Model-Cards#implementation)
* [How you can reproduce and test it Versioning page)](https://github.com/digitalhhz/DigitalHHZ2/wiki/Documentation---Model-Cards#Run-and-test)
* [How to generate a Model Card](https://github.com/digitalhhz/DigitalHHZ2/tree/master/dvc_scripts/createModelcard.py)
* [Docker files](https://github.com/digitalhhz/DigitalHHZ2/tree/master/dvc)

## Background
In their 2019 paper [Model Cards for Model Reporting](https://arxiv.org/pdf/1810.03993.pdf) Mitchell et al. introduced their framework of Model Cards as a form of documentation accompanying AI models. The proposed Model Cards represent a concentration of core information on trained AI models in a human-readable and -understandable format with the goal of clarifying e.g. the model's details, version, training data, intended use cases and limitations to the user.

To provide such information for every model that the presented ML-pipeline trains, a Model Card is generated which is then stored and versioned along with the respective model. In comparison to a conventional software project or pipeline, this is required for a ML-pipeline to capture a model's metadata and make it accessible for future work and evaluation.

Based on Nicole Sobus' research in her 2021 Bachelors thesis *Explainable artificial intelligence* which includes a comparison between [Google Model Cards](https://modelcards.withgoogle.com/about) and [DAG-Cards](https://doi.org/10.48550/arXiv.2110.13601), Google Model Cards and their toolkit were chosen for usage, because their setup is more intuitive and because they target internal and external users.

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
Before the Model Card is generated a [python script](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/loadQueryFromS3.py) is run which downloads the database query of the data that was used to train the model from the Minio bucket. This query is integrated in the Model Card to be able to retrieve the exact data used at any given time in the future.

The Model Card generation itself was implemented using the documentation available on [tensorflow.org](https://www.tensorflow.org/responsible_ai/model_card_toolkit/guide) and resulted in a single [python script](https://github.com/digitalhhz/DigitalHHZ2/blob/master/dvc_scripts/createModelcard.py) which can be found in this repository.

Firstly, the required libraries are included and the contents of the Model Card are defined in variables. Secondly, an instance of the ModelCardToolkit library is initialized. 
![image](https://user-images.githubusercontent.com/34109730/163030565-ecee7cab-4657-45bd-bb50-4ebc8413bd3c.png)

which is then filled with the aforementioned contents.
![image](https://user-images.githubusercontent.com/34109730/163030645-6c0806c4-e461-429e-96f5-7d3b6c459dce.png)

Finally, the Model Card is generated in html- and markdown-format (depicted here only html).
![image](https://user-images.githubusercontent.com/34109730/163030850-a36183fb-e5e4-4999-b79b-4b487132ae40.png)

## Run and Test
To keep every documentation aspect consistent and closely related, the Model Card generation runs in the same container as the data and model versioning functionalities of the pipeline. Therefore, please refer to the [Implementation section](https://github.com/digitalhhz/DigitalHHZ2/wiki/Versioning---DVC-and-Git#Implementation) on the [Versioning page](https://github.com/digitalhhz/DigitalHHZ2/wiki/Versioning---DVC-and-Git) to recreate, run and test the Model Card generation.