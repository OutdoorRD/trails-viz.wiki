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

### Backend Setup (Recommended: Conda)
**Environment Setup:**

Navigate to the root of `trails-viz-api`, create and activate the Conda environment, set the required environment variables, and deactivate the environment to apply changes.

Required environment variables:
1.  `DATA_FILES_ROOT` should be set to the local path where you cloned [trails-viz-data](https://github.com/OutdoorRD/trails-viz-data).
2.  `GOOGLE_APPLICATION_CREDENTIALS` should be set to the `file path` of `gcp_bucket_credentials.json`.

```shell script
$ cd trails-viz-api
$ conda env create -f trails_viz_api_environment.yml
$ conda activate trails_viz_api
$ conda env config vars set DATA_FILES_ROOT="/path/to/trails-viz-data/"
$ conda env config vars set GOOGLE_APPLICATION_CREDENTIALS="/path/to/gcp_bucket_credentials.json"
$ conda deactivate
```

**Starting the Development Server:**

From `trails-viz-api`, activate the Conda environment, and run the Flask development server.

```shell script
$ conda activate trails_viz_api
$ flask run
```

This will start a localhost server on port `5000`

### Backend Setup (Alternative)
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

**1. Verify Node.js Installation:**

Check if `Node.js` is installed:
```shell script
$ node -v
```
If node is not installed, install [Node.js](https://nodejs.org/en).

**Install Frontend Dependencies:**

**2. Install Dependencies**

Navigate to root of `trails-viz-app` and install dependencies.
```shell script
$ cd trails-viz-app
$ npm install
```

**3. Start the Frontend Server:**

From `trails-viz-app`, start the development server.
```shell script
$ npm run serve
```

This will start the server on port 8080. Navigate to http://localhost:8080.