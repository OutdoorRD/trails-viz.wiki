# Overview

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

# Environment Setup

## 1. Data Setup
1. Install and Initialize Git LFS. Git Large File Storage (LFS) is used to store data files larger than GitHub's 100 MB file limit.

    Try initializing Git LFS.
        
    ```shell script
    git lfs install
    ```
    
    If you encounter this error.
    ```
    fatal: 'lfs' appears to be a git command, but we were not
    able to execute it. Maybe git-lfs is broken?
    ```

    You should install Git LFS.
    ```
    sudo apt-get install git-lfs
    ```

    Try initializing Git LFS again.
    ```shell script
    git lfs install
    ```

2. Clone the private [trails-viz-data](https://github.com/OutdoorRD/trails-viz-data) repository.
    ```shell script
    git clone https://github.com/OutdoorRD/trails-viz-data.git
    cd trails-viz-data
    ```
3. If applicable, check out the specific `trails-viz-data` branch needed for the specific `trails-viz` branch being tested.
    ```shell script
    git checkout <branch-name>
    ```

## 2. Dashboard Backend Setup

1. If this is your first time setting, create and setup the `trails-viz-api` Conda environment.
        
    a) Create a Conda environment with Python 3.7.
    ```shell script
    conda create --name trails-viz-api python=3.7.16 -y
    ```

    b) Activate the Conda environment.
    ```shell script
    conda activate trails-viz-api
    ```

    c) Configure the required environment variables.
    * `DATA_FILES_ROOT` should be set to the local path where you cloned [trails-viz-data](https://github.com/OutdoorRD/trails-viz-data).
    * `GOOGLE_APPLICATION_CREDENTIALS` should be set to the `file path` of `gcp_bucket_credentials.json`. This is required to access the GCP bucket that stores user login information.
    ```shell script
    conda env config vars set FLASK_APP="trailsvizapi"
    conda env config vars set FLASK_ENV="development"
    conda env config vars set DATA_FILES_ROOT="/path/to/trails-viz-data/"
    conda env config vars set GOOGLE_APPLICATION_CREDENTIALS="/path/to/gcp_bucket_credentials.json"
    ```
    d) Deactivate the Conda environment so changes can take effect.
    ```shell script
    conda deactivate
    ```
2. Clone the [trails-viz](https://github.com/OutdoorRD/trails-viz) repository.
    ```shell script
    git clone https://github.com/OutdoorRD/trails-viz.git
    cd trails-viz
    ```
3. If applicable, check out the specific `trails-viz` branch you want to test.
    ```shell script
    git checkout <branch-name>
    ```
4. Install the requirements.

    a) Activate the Conda environment

    ```shell script
    conda activate trails-viz-api
    ```
    b) Navigate into the `trails-viz-api` directory.
        
    ```shell script
    cd trails-viz-api
    ```
    c) Install requirements.
    ```shell script
    pip install -r requirements.txt
    ``` 
5. Start the backend development server
    ```shell script
    flask run
    ```
    This will start the backend server on port `5000`, in your terminal's foreground. To run new commands, open a new terminal.

## 3. Dashboard Frontend Setup

1. Node.js Setup

    a) Check if `Node.js` is installed.

    ```shell script
    node -v
    ```
    b) If `Node.js` is not installed, install [Node.js](https://nodejs.org/en).

2. Navigate into the `trails-viz-app` directory.
    ```shell script
    cd trails-viz-app
    ```
3. Install the dependencies.
    ```shell script
    npm install
    ```
3. Start the frontend development server
    ```shell script
    npm run serve
    ```
This will start the server on port 8080. Navigate to http://localhost:8080. Follow the link to the dashboard.