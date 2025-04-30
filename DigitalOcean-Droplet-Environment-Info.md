TrailTrends uses a DigitalOcean droplet for deployment.

##  Build Info

[Nginx](https://www.nginx.com/) is a web server capable of serving static resources or act as a proxy for another server.

Since `trails-viz-app` is packaged into a dist folder with all the static resources, it's directly copied into nginx resource root folder.

`trails-viz-api` is run using a WSGI container called [uWSGI](https://flask.palletsprojects.com/en/1.1.x/deploying/uwsgi/). [Nginx](https://www.nginx.com/) sits in fornt as a reverse-proxy and forwards all API requests to uWSGI.

Custom Nginx configuration is in [`web-server-conf`](https://github.com/OutdoorRD/trails-viz/tree/master/web-server-conf) folder of the project. The start script [`start.sh`](https://github.com/OutdoorRD/trails-viz/blob/master/web-server-conf/start.sh) starts the wsgi container first and then the nginx server.

## Running the Container
The app needs a few files and environment variables at the runtime. The path containing the files must be mounted onto the docker container and the environment variables should also be set.

### Required Directories
* `trails-viz-data`: This is the directory which contains all the csv and geojson files. It resides in the nginx user's home directory.
* `credentials`: This directory contains `gcp-bucket_cred.json`. It is used by API to access the GCP bucket we use for to store user login information.
* `/etc/letsencrypt/live/trailtrends.outdoorrd.org/`: This directory contains `fullchain.pem` and `privkey.pem`, symbolic links to the latest SSL certificate and SSL certificate key.

Nginx expects the https key files to be in `/app/credentials` directory. 

### Environment Variables
* `DATA_FILES_ROOT`: The folder inside the docker container where all the csv and geojson files are
* `GOOGLE_APPLICATION_CREDENTIALS`: The GCP auth credentials file location
* `AUTH_TOKEN_KEY`: The key to encrypt and dcrypt the auth token
