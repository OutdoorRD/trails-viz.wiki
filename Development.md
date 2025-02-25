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
**First-time Conda Setup:**

Steps:
1. Create the Conda environment.
2. Activate the Conda environment.
3. Configure the required environment variables.
> * `DATA_FILES_ROOT` should be set to the local path where you cloned [trails-viz-data](https://github.com/OutdoorRD/trails-viz-data).
> * `GOOGLE_APPLICATION_CREDENTIALS` should be set to the `file path` of `gcp_bucket_credentials.json`. This is required to access the GCP bucket that stores user login information.
4. Deactivate the Conda environment so changes can take effect.

```shell script
$ conda create --name trails-viz-api python=3.7.16 -y
$ conda activate trails-viz-api
$ conda env config vars set FLASK_APP="trailsvizapi"
$ conda env config vars set FLASK_ENV="development"
$ conda env config vars set DATA_FILES_ROOT="/path/to/trails-viz-data/"
$ conda env config vars set GOOGLE_APPLICATION_CREDENTIALS="/path/to/gcp_bucket_credentials.json"
$ conda deactivate
```

**Running the Development Server:**

Steps:
1. Activate the Conda environment.
2. Navigate into the `trails-viz-api` directory.
3. Install requirements.
4. Run development server.

```shell script
$ conda activate trails_viz_api
$ cd trails-viz-api
$ pip install -r requirements.txt
$ flask run
```

This will start a localhost server on port `5000`

### Frontend Setup

**Verify Node.js Installation:**

Steps:
1. Check if `Node.js` is installed. If node is not installed, install [Node.js](https://nodejs.org/en).
```shell script
$ node -v
```

**Running the Frontend Development Server:**

Steps:
1. Navigate into the `trails-viz-app` directory.
2. Install dependencies.
3. Start the development server.
```shell script
$ cd trails-viz-app
$ npm install
$ npm run serve
```

This will start the server on port 8080. Navigate to http://localhost:8080.