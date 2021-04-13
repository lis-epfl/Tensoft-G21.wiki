Here we report how to download, install and set up the Tensoft library.

## Repository
The latest version of the project is maintained in the `goal_reaching` branch. Therefore, please remember to switch to the correct branch.

## Project Download
There are different methods to download the project; we suggest cloning the repository from GitHub and switching to the correct branch:

    git clone https://github.com/lis-epfl/Tensoft.git
    git checkout goal_reaching
    git submodule update --init --recursive --remote

**Note:** it is also possible to use the SSH URL version to clone the repository on your local machine. Moreover, the `git submodule` command must be executed since the NTRT library is not pulled automatically when the repository is cloned.

## Installation Methods
The installation process can be executed either locally (on your machine) or in a dedicated container [Docker](https://docker.com/). We recommend you to use Docker since it allows to execute the project into an isolated environment.

Regarding Docker, you can find in the related [documentation](https://docs.docker.com/install/linux/docker-ce/ubuntu/) how to install the community edition for a large variety of systems.

### Docker Container Set-Up
In the `docker` folder of the repository you can find a `Dockerfile`, which is used to create the image of the container that is exploited for running the project. In addition, a shell script is offered to simplify the container execution and the volume management.

In order to build the container, it is sufficient to run the `build` command in the `docker` folder. The container provided is based on Ubuntu 19.10 and contains all the libraries that are necessary to run the project. If additional Python libraries are required, they can be added to the `requirements.txt` file before building the container.

    docker build -t tensoft .

After that, run the script provided in order to create an instance of the container and open a bash shell in it.
    
    ./docker_run.sh

### NTRT Building Process
Once the container is up and running (or the project has been downloaded, if you are working on your machine), the next step consists in building the NTRT library, which is necessary in order to simulate later the tensegrity robots via the evolutionary algorithms.

**Note**: in case of a local installation, please install the following packages that are required to build the toolkit:

    apt-get install -y g++ python3 python3-pip libglib2.0-dev\
                       curl freeglut3 freeglut3-dev cmake\
                       build-essential unzip less nano wget\
                       python3-tk screen python3-pydot graphviz\
                       libgraphviz-dev graphviz-dev pkg-config time\
                       libgl1-mesa-glx libgl1-mesa-dri doxygen

*Optional packages:*

    apt-get install -y mesa-utils ccache libblas-dev liblapack-dev \
                       mesa-opencl-icd mesa-va-drivers mesa-vdpau-drivers

These packages are for Ubuntu machines, but similar packages can be found for other Linux distribution.

In addition, the following Python libraries are required (their version might be updated in the future):

    numpy==1.17.2
    deap==1.3.0
    scoop>=0.7.1.1
    pandas==0.24.2
    matplotlib==3.0.3
    graphviz==0.13
    pygraphviz==1.5
    seaborn==0.9.0
    requests==2.22.0
    tqdm==4.43.0
    neat-python==0.92
    scikit-learn==0.22

To build NTRT, you have just to run the *setup* script, which will take care of installing the dependencies and building the library.

### _For the moment use `system` mode_

The setup script provides two modes for the installation of the libraries: `system` or `local`. The `system` mode installs all the files under `/usr/local/` and requires to run the setup script every time the container is launched (with superuser permissions). On the contrary, the `local` mode allows to store built libraries under a custom path.

To select the building mode, pass it as argument to the setup script.`system` mode is used by default.

    ./setup [<system|local>]

#### On NTRT Installation
If the NTRT dependency libraries need to be updated, edit the configuration files in the `external/ntrt/external/conf` directory.

