# Design
There are three main components to the final application:

## Django Web App

The django web application serves two purposes, data collection and as an API to make predictions with the machine learning model. 

## Machine Learning Model

The machine learning model is developed using ImageAI primarily, in python and trained on A&M's GPU cluster (terra)

## Flutter Application

The flutter mobile application serves as the user interface and allows people to take pictures and check the category of trash against our model by calling the prediction API in the django application.

## Deployment Architecture 

All three parts can run in a docker container that can be built with the docker file and are deployed on a personal server with the domain being routed by a nginx reverse proxy. The docker container uses the following python libraries:

```
RUN conda install -y -n root conda=4.6
RUN conda install -y -c conda-forge keras=2.2.4 opencv=4.2 tensorflow=1.4 djangorestframework=3.11.0 && \
    conda install -y -c anaconda django=3.0.3 && \
    conda install -y -c powerai imageai=2.1.5
```

