# Traffic signs binary classification
This is a project I have worked on to generate a model able to classify traffic signs from both germany & china on top of extensively studying potential ways of improvements.

## Content
The root directory contains the following :

- the main notebook which contains all of the project's code

- results :
Contains the report summarizing the project.

## Environment
The notebook involved in this project has been made under Python 3. 

#### Dependencies 
This project's notebook depend on standard python packages :
- os
- glob
- numpy
- matplotlib
- keras

#### Data access
The datasets used in this project can be downloaded [here](https://drive.google.com/file/d/1-Gdi3bn46PWILf0Le_qWfeAXeVozjMdG/view?usp=sharing).
For the unprocessed datasets, you can find them here :
- [German dataset](https://www.v7labs.com/open-datasets/gtsrb)
- [Chinese dataset](https://nlpr.ia.ac.cn/pal/trafficdata/recognition.html)

#### Encountered issues
Due to this project being made on Google Colab, you might need to install the packages separately if you wish to run this code locally :

`conda install numpy`

`conda install matplotlib`

`conda install keras`

#### References
The main reference for this project is [V.N. Sichkar et al. 2019](https://www.researchgate.net/publication/334074308_Effect_of_various_dimension_convolutional_layer_filters_on_traffic_sign_classification_accuracy)

#### History
- Version 0.1.0 --> Initial release