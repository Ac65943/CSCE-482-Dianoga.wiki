# CSCE-482 Dianoga: Trash Handler

Our project, the Dianoga Trash Handler, is a system that will automatically classify 
trash based on recyclability and make sure it ends up in the correct bin. Our 
solution aims to address challenges caused by human error (i.e. throwing trash in 
the wrong bin). It will use a camera to take a picture of a piece of trash. The 
picture will be fed into a machine learning model that will classify the trash 
based on recyclability. In the final prototype, the system will have hardware 
peripherals that direct the trash into the correct bin, for example by opening 
the trash lid or by some other mechanism that physically puts the trash into the bin.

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

