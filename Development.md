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
1. Clone the private [trails-viz-data](https://github.com/OutdoorRD/trails-viz-data) repository.
    ```shell script
    git clone https://github.com/OutdoorRD/trails-viz-data.git
    cd trails-viz-data
    ```
2. If applicable, check out the specific `trails-viz-data` branch needed for the specific `trails-viz` branch being tested.
    ```shell script
    git checkout <branch-name>
    ```

## 2. Dashboard Backend Setup

1. If this is your first time setting, create and setup the `trails-viz-api` Conda environment.
        
    a) Create a Conda environment with Python 3.7. (Note that newer macs may need to follow this [hint](https://github.com/OutdoorRD/recsetgo-docs/wiki/Conda-Environments#note-on-creating-environments-on-a-mac-with-apple-siliconm1m2-chips) and prepend the argument below with `CONDA_SUBDIR=osx-64`)
    ```shell script
    conda create --name trails-viz-api python=3.7.16 -y
    ```

    b) Activate the Conda environment.
    ```shell script
    conda activate trails-viz-api
    ```

    c) Configure the required environment variables.
    * `DATA_FILES_ROOT` should be set to the full local path where you cloned [trails-viz-data](https://github.com/OutdoorRD/trails-viz-data). Include the quotes.
    * `GOOGLE_APPLICATION_CREDENTIALS` should be set to the full `file path` of `gcp_bucket_credentials.json`. This is required to access the GCP bucket that stores user login information.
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

1. NVM (Node Version Manager) Setup

    a) Install NVM

    ```shell script
    curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
    ```
    b) Reload Terminal (if you use Zsh instead of bash, do `source ~/.zshrc`)
    ```shell script
    source ~/.bashrc
    ```
    c) Install Node.js 12
    ```shell script
    nvm install 12
    ```
    d) Use Node.js 12
    ```shell script
    nvm use 12
    ```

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
This will start the server on port 8080. Navigate to http://localhost:8080. **Note that projects may not load on Chrome or Safari (see [Issue 186](https://github.com/OutdoorRD/trails-viz/issues/186)), but should work on Firefox and Edge**. Follow the link to the dashboard.

**Note:** Every time backend server is restarted, the dashboard will **take a few minutes** to load project. Once the project is loaded, all other dashboard operations should run in a reasonable amount of time.