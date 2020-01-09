TrailsViz uses docker for deployment. Both the `trails-viz-app` and `trails-viz-api` are packed into one docker image which can run on any machine which has docker installed.

Refer to the [`Dockerfile`](https://github.com/OutdoorRD/trails-viz/blob/master/Dockerfile) for complete docker image details.

##  Build Info

The Docker image is build on top of [nginx](https://hub.docker.com/_/nginx) docker image. [Nginx](https://www.nginx.com/) is a web server capable of serving static resources or act as a proxy for another server.

Since `trails-viz-app` is packaged into a dist folder with all the static resources, it's directly copied into nginx resource root folder.

`trails-viz-api` is run using a WSGI container called [uWSGI](https://flask.palletsprojects.com/en/1.1.x/deploying/uwsgi/). Nginx forwards all the API requests to uWSGI.

Custom Nginx configuration is in [`docker-conf`](https://github.com/OutdoorRD/trails-viz/tree/master/docker-conf) folder of the project. The start script [`start.sh`](https://github.com/OutdoorRD/trails-viz/blob/master/docker-conf/start.sh) starts the wsgi container first and then the nginx server.

To build the docker image, first build the `app` and `api` and then the docker image. Run the following from the root of the project:
```bash
$ cd trails-viz-app
$ npm run build
$ cd ..
$ cd trails-viz-api
$ python setup.py bdist_wheel
$ cd ..
$ docker build -t trails-viz:latest .
```

## Running the Container
The app needs a few files and environment variables at the runtime. The path containing the files must be mounted onto the docker container and the environment variables should also be set.

### Required Directories
* `data-files`: This is the directory which contains all the csv and geojson files.
* `credentials`: This directory contains three files as of now `outdoorrd-public.crt`,  `outdoorrd-private.pem` and `gcp-credentials.json`. The first two is used by nginx to enable https. The third is used by API to access the GCP bucket we use for to store user login information.

Nginx expects the https key files to be in `/app/credentials` directory. 

### Environment Variables
* `DATA_FILES_ROOT`: The folder inside the docker container where all the csv and geojson files are
* `GOOGLE_APPLICATION_CREDENTIALS`: The GCP auth credentials file location
* `AUTH_TOKEN_KEY`: The key to encrypt and dcrypt the auth token


Also don't forget to map the ports 80 and 443.

If my files on the host machine are structured as:
```
/home/user/project-files/
  |- credentials
  |- data-files
```
Then the docker run command should be
```
$ docker run -v /home/user/project-files/data-files:/app/data-files \ 
  -v /home/user/project-files/credentials:/app/credentials  \ 
  -p 9000:80 -p 9443:443 \ 
  -e DATA_FILES_ROOT=/app/data-files/ \ 
  -e GOOGLE_APPLICATION_CREDENTIALS=/app/credentials/gcp-credentails.json \ 
  -e AUTH_TOKEN_KEY="Some+Se3ret+Key+Placeholder+TrailsViz+01234=" \ 
  trails-viz:latest
```
*Don't forget the trailing slash in the `DATA_FILES_ROOT` env variable*