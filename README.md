## Getting Started

These instructions will get you a copy of the project up and running on your local 
machine for development and testing purposes. See deployment for notes on how to 
deploy the project on a live system. 

Step 1: Build Docker image (while in the repo directory)

`docker build -t capstone:<version_number> .`

Step 2: Run the container

`docker run --name capstone -it -p 8000:8000 capstone:<version_number>`

Step 3: Activate the environment and run the test

`conda actiavte capstone` - you should see something like 
this `(capstone) root@01f1f79e0b32:/CSCE-482/app/#`

Next `python manage.py runserver 0.0.0.0:8000` to run

## Training on GPU Cluster

These instructions will get you a copy of the project up and running on A&M's 
High Performance Research Computing (HPRC) clusters for development and testing 
purposes. See deployment for notes on how to deploy the project on a live system. 

Step 1: Login to `<username>@terra.tamu.edu` and run the commands below to set up 
the environment

```
cd $SCRATCH
module load Anaconda/3-5.0.0.1
conda create -y --name capstone python=3.6
source activate capstone
```

Step 2: Install all the required packages
```
conda install -y -c conda-forge keras=2.2.4 opencv=4.2 && \
conda install -y -c anaconda tensorflow-gpu=1.4 cudnn=6.0.21 cudatoolkit=8.0 && \
conda install -y -c powerai imageai=2.1.5
```

*can check package installation with:\* 
`conda list | grep 'cuda\|tensorflow\|opencv\|keras\|imageai'`

Step 3: Pull the repo into your home directory
```
cd ~
git clone https://github.com/Ac65943/CSCE-482-Dianoga.git
git checkout beta
```

Step 4: Submit job to cluster (make sure to adjust the memory
`#SBATCH --mem=5120M` and wall clock limit `#SBATCH --time=03:00:00`
accordingly)

`sbatch Beta01GPU.slurm`

Can see information about job with: `squeue -u <netID>`

## Django Tutorial

The web application was created using Django. Main purpose of the web application is to collect images of trash and plastic from people at Texas A&M. The data will be used to improve the data model and accuracy.

### Installation
Download Miniconda installer from https://docs.conda.io/en/latest/miniconda.html

Once Miniconda is done installing, open Anaconda Prompt and type in the following command.
```bash
conda install -c anaconda django
```
Check if Django is properly installed by typing
```bash
python
import django
print(django.get_version())
```
First redirect into the correct directory and create a Django project
```bash
django-admin startproject <project_name>
```

### Run
In order to run, the project redirect into the root trash_handler folder and type the following command.
```bash
python manage.py runserver
```

If you want to change the port to port 8080 then type following command
```bash
python manage.py runserver 0.0.0.0:<port>
```

## Built With

* [Django](https://www.djangoproject.com/) - TBD
* [ImageAI](https://imageai.readthedocs.io/en/latest/index.html) - TBD
* [Keras](https://keras.io/) -TBD 
* [OpenCV](https://opencv.org/) - TBD
* [Tensorflow](https://www.tensorflow.org/) - TBD
* [Flutter](https://flutter.dev/) -TBD 

## Authors

* **Murtaza Hakimi** - *Prediction API* - [MRTZA](https://github.com/MRTZA)
* **Aisha Cabrera** - *Mobile App* - [Ac65943](https://github.com/Ac65943)
* **Meryll Dewabrata** - *Machine Learning* - [m3rryll](https://github.com/m3rryll)
* **Travis DeMoss** - *Testing* - [Unknown](https://github.com/)