The project is split into two separate apps for front end and back end:
```bash
trails-viz/
  |- trails-viz-app
  |- trails-viz-api
```
`trails-viz-app` is the front end written in JavaScript using the [Vue](https://vuejs.org/) framework.
`trails-viz-api` is the backend written in Python using [Flask](https://palletsprojects.com/p/flask/)

Development requires nodejs >= 10.x.x and Python >= 3.6.x

While opening the project in IDE, it's recommended to open the front end and backend as two separate projects. That way
the IDE would be able to recognize the former as a JavaScript project and the later as a Python project.

## Environment Setup
### Backend Setup
Install the dependencies globally or inside a [virtual environment](https://docs.python-guide.org/dev/virtualenvs/) 
(recommended). Navigate to the root of `trails-viz-api`, setup flask environment variables and start the 
development server. 

A few app specific environment variables are required:
1.  `DATA_FILES_ROOT` is required to set the location where all the csv and shp files are.
2.  `GOOGLE_APPLICATION_CREDENTIALS` is required to access the GCP bucket that stores user login information.

```shell script
$ cd trails-viz-api
$ pip install -r requirements.txt
$ export FLASK_APP=trailsvizapi
$ export FLASK_ENV=development
$ export DATA_FILES_ROOT="/path/to/trails-viz-data/"
$ export GOOGLE_APPLICATION_CREDENTIALS="/path/to/gcp_bucket_credentials.json"
$ flask run
```
This will start a localhost server on port `5000`

### Frontend Setup
Navigate to root of `trails-viz-app`, install dependencies and start development server:
```shell script
$ cd trails-viz-app
$ npm install
$ npm run serve
```
This will start the server on port 8080. Navigate to http://localhost:8080.