### Use Docker to run the script

It's highly recommended to run this script if you have Docker installed so that you don't have to install and setup the dependencies, especially when you're using Windows.

To run this script using Docker, you can use both `docker-compose` or run the image manually.

Using docker-compose:

1.  Copy `docker-compose.yml.example` to `docker-compose.yml`. For example:

```shell
$ cp docker-compose.yml.example docker-compose.yml
```

Edit your login credentials within the file by replacing `STACKSKILLS_EMAIL` and `STACKSKILLS_PASSWORD` with your login email and password respectively.

2.  Build the Docker image and execute the script

```shell
$ docker-compose build
$ docker-compose run stackskills_dl
```

Or if you prefer to use Docker directly:

```shell
$ docker build -t stackskills-dl .
$ docker run -it --rm -v $PWD/downloads:/usr/app/downloads stackskills-dl ruby stackskills_dl.rb [OPTIONS]

### manually run the script