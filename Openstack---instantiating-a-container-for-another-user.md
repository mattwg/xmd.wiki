




***

### Notes on R and Docker

Use r-base as a base for your own Dockerfiles. For instance, something along the lines of the following will compile and run your project:

```
FROM r-base:latest
COPY . /usr/local/src/myscripts
WORKDIR /usr/local/src/myscripts
CMD ["Rscript", "myscript.R"]
```

Build your image with the command:

```
docker build -t myscript /path/to/Dockerfile
```

Running this container with no command will execute the script. Alternatively, a user could run this container in interactive or batch mode as described above, instead of linking volumes.

Further documentation and example use cases can be found at the rocker-org project wiki.

See this page https://docs.docker.com/userguide/dockervolumes/ for examples of adding a data volume to the docker container - the script output can be directed into the volume to be accessed once the docker container is terminated

See this page https://wiki.openstack.org/wiki/Docker for information on pushing a docker image to openstack.

Create R script in folder ~/myscripts/ (or pass github repo and pull down first!)

Write a command (python) to take the following arguments = R scripts to load, Rscript to execute, nova compute flavor.  The command will then:
* build docker image copying the specified script
* push the docker image to c3
* nova boot the container attaching a data volume - here we choose flavour of compute
* terminate the docker container
* extract data from the volume back to local disk 

This command will allow us to run a bundle of R on any machine - so a script that runs locally can be deployed on bigger machine with a simple command.  

### Questions

* Could we load packages on demand in the script?
* How can I run the docker container as a different user?
* What about data connectivity / packages?  Might need to deploy R package in the container and install first.
* Need to figure out how to securely set environment variables in the container - I think this is how DOMINO do it.  How could we securely pass a username and password to the docker container - for example for database access?

