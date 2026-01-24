# Running Hivebox

Hivebox is a WIP API tracker for sensor data from [openSenseMap](https://opensensemap.org/). The API is RESTful, meant to be scalable, and returns the data you need in JSON.

In order to run Hivebox locally, you need a few tools installed.
* [Docker](https://docs.docker.com/get-started/get-docker/)

Please refer to the vendor's documentation above for instructions on how to install the tooling.

To build the Hivebox image and run it locally, you have a few options...

#### Dockerfile

To run from the Dockerfile, execute the following commands on your host:
```
[user@host]$ git clone https://github.com/justinlegrange/devops-hivebox-project
[user@host]$ cd devops-hivebox-project
[user@host]$ docker build -t hivebox-local .
[user@host]$ docker run --rm hivebox-local
```

If everything is successful, you should see the version output like `v0.0.1` returned in the console.

#### From Docker Hub

This section is still under development.