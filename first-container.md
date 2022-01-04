Basic project from *Pluralsight course* [**Getting Started with Docker**](https://app.pluralsight.com/courses/37092a4b-64af-429f-ac0e-c30ace526653/table-of-contents), by [Nigel Poulton](https://github.com/nigelpoulton). Its a simple web application to run with Docker and see how can you build, push and run applications in a container.  
Instead of being so simple, I tried to personalice it to make it mine and take more control over the code.

The web app is made in **Express**, a fast and minimalist web framework for Node.js, with handlebars view engine.

### Requisites

For this example we need the following things:
* A *GitHub account*: To download the repository with the web app code.
* A *DockerHub account*: To upload the created image with a push.
* *Git* and *Docker* installed: We need GIT to download the files from repository. We can use docker in two different ways:
    * By downloading [Docker Desktop](https://www.docker.com/products/docker-desktop)
    * By using [Play with Docker](https://labs.play-with-docker.com/) (it has already installed git inside)

### Overview
The following schema shows all the steps that we follow in this example.
![docker workflow](https://github.com/Muyerina/wiki_resources/blob/main/docker-projects/first-container/workflow.jpg)


### Steps

First we need to clone the repository with the web app project. In this case I have it in my own GitHub account:

    git clone https://github.com/Muyerina/docker-projects.git

Once we have the project downloaded, we can go to the *first-container* directory, in where we have the web application:

    cd docker-projects
    cd first-container
    ls -l

Now, we build the image:

    docker image build -t marialonso/docker-projects:first-ctr .

The option **-t** is the same as --tag and means that we are going to name and optionally tag the image in the *name:tag* format.

**marialonso** is my DockerHub id.

**docker-projects** is the repository name.

**first-ctr** is the name of the image we want to build

The last **.** tells Docker that when we run this command all the important files are in the directory where we are placed.

Now, if we list the existing images we can see that the new image had been built:

    docker image ls

The image is built, but it's only in our laptop. To host it on a registry first we have to login and then use the push command:

    docker login
    docker image push marialonso/docker-projects:first-ctr

In this moment, if we go to the DockerHub account, we can check that the new image had been uploaded.

![Image in DockerHub](https://github.com/Muyerina/wiki_resources/blob/main/docker-projects/first-container/DockerHub_docker-projects.jpg)

The sentence for running the image in a Docker container is the following:

    docker container run -d --name web -p 8000:8080 marialonso/docker-projects:first-ctr

Now we can check the application running in a browser.

![app running](https://github.com/Muyerina/wiki_resources/blob/main/docker-projects/first-container/app_running.jpg)

Wanna check the *Play With Docker* log? You can see it [here](https://github.com/Muyerina/wiki_resources/blob/main/docker-projects/first-container/PlayWithDocker.log).