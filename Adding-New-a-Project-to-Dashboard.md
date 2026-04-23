The current structure of the `trails-viz-data` is:
```
|-projects/
  |-<project-code>/
   -allsites.geojson
   -allsites_access_points.geojson
   -allsites_lines.geojson
   -viz_model_mmm.csv
   -viz_model_www.csv
   -viz_model_mmmir.csv
   -viz_model_wwwir.csv
   -homes_by_site_census.csv
  |-...
|-census-tract/
 -<state-code>.geojson
 -...
|-readme
  -<project-code>.md
  -...
  -<project-code>_visits.md
  -...
|-SVI
  -<state-code>.csv
  -...
```

*Files with names other than what is listed above is currently not read by the program*

### 1 Adding New Data

If the structure of data from new projects is same as existing projects, adding them should be like breeze. Here's some things that should be ensured while adding data:

* A new folder is created in `projects` folder with the name same as the project code
* A readme file the project `<project-code>.md` is added to the `readme` folder
* All the files mentioned above are not required. For example if access points and lines geojson are missing, they are simply not shown on the map
* Similarity if any of the CSV is missing, the data is simply not shown on the front end
* If the data is from a new state, add `<state-code>.geojson` in `census-tract` and `<state-code>.csv` in `SVI`

*Since the two MBS projects have common sites, to avoid duplication there is just one folder for both. This however is not a problem as all data is read and joined as a single data frame. Sites are filtered based on the project code inside of the files.*

The following files must contain these columns for the program to work:
* **allsites.geojson**: `properties` field must have `siteid`, `Trail_name` and `Prjct_code`. There can be more properties but they are ignored. Ensure that the `Prjct_code` code entry in this file matches the value portion of the key value pair in the `PROJECT_NAMES` dictionary detailed below. 
* **allsites_access_points.geojson**: `properties` field must have `siteid`
* **allsites_lines.geojson**: `properties` field must have `siteid`
* **viz_model_mmm.csv**: Must have `['trail', 'month', 'year']`
* **viz_model_www.csv**: Must have `['trail', 'week', 'month', 'year']`
* **both viz_model_.csv files:**
    - if including visitation estimate: `jjmm` 
    - if including log visitation estimate: `jjmmlg`
* **viz_model_mmmir.csv**: Must have `['trail', 'month', 'year']`
* **viz_model_wwwir.csv**: Must have `['trail', 'week', 'month', 'year']`
* **both viz_model_xxxir.csv files:** Must have `['resp.ss', 'resplg', 'resp.ll']`.   
* `siteid` must be unique across all projects and can't be `null` in any of the files. `null` `siteid` would cause an error in the program.

### 2 Updating Code
The API code maintains a list of all project names with its code to display on the front end. To add a new project, simply add the key value pair to the dictionary. The value entered here must match the `Prjct_code` used in the `allsites.geojson` file. The dictionary is in the `app_config.py` file in the `config` package. The current state of the dictionary is:
```python
PROJECT_NAMES = {
    'Western Washington': 'MBS_PIL',
    'Middle Fork': 'MBS_SARL',
    'Northern New Mexico': 'DOI_PIL',
    'King County Parks': 'KingCo'
}
```
The config file also contains some project level constants which needs to be added for new project.
`CENSUS_TRACT_STATES`: We are only interested in the census tract level demographic data for specific states for a particular project.

```python
CENSUS_TRACT_STATES = {
    'MBS_PIL': ['53'],
    'MBS_SARL': ['53'],
    'MBS_PIL, MBS_SARL': ['53'],
    'DOI_PIL': ['35'],
    'KingCo': ['53']
}
```

`DATA_COLUMNS`: The data sources that we want to include in the bar graph and time series

```python
DATA_COLUMNS = {
    'MBS_PIL': ['estimate', 'flickr', 'twitter', 'instag', 'wta', 'onsite'],
    'MBS_SARL': ['estimate', 'flickr', 'twitter', 'instag', 'wta', 'onsite'],
    'MBS_PIL, MBS_SARL': ['estimate', 'flickr', 'twitter', 'instag', 'wta', 'onsite'],
    'DOI_PIL': ['estimate', 'flickr', 'twitter', 'instag'],
    'KingCo': ['estimate', 'flickr', 'twitter']
}
```

**You must also tell the dashboard which Visitor Characteristics sources to display**. To do so, add the key value pair at the bottom of `trail-viz/trails-viz-app/src/store/constants.js`. Note that in this case the value you enter on the left side should be the longer form name for the project, not the Prjct_code. The current state of this dictionary is:

```python
// ensure values maintain space seperated format: ['{source} {year range}']
export const DATA_SOURCES = {
  'West Cascades': ['Chatbot (2018 - 2024)', 'Flickr (2005 - 2019)'],
  'Middle Fork': ['Chatbot (2018 - 2024)', 'Flickr (2005 - 2019)'],
  // 'Okanogan-Wenatchee Wilderness (Archived)': [],
  // 'Okanogan-Wenatchee General Forest (Archived)': [],
  'Northern New Mexico': ['Flickr (2005 - 2019)'],
  'King County Parks': ['Chatbot (2023 - 2024)', 'Reveal (2021 - 2024)'],
  'US National Forests': [], //should not show Visitor Characteristics
  'Mount Baker-Snoqualmie Wilderness': ['Chatbot (2018 - 2024)'], // no Flickr data
  'Mountain Loop': ['Chatbot (2018 - 2024)', 'Flickr (2005 - 2019)'],
  'South Mountain Loop': ['Chatbot (2018 - 2024)', 'Flickr (2005 - 2019)'],
  // 'Mount Baker-Snoqualmie General Forest': [],
  'East Cascades': ['Chatbot (2020 - 2024)'], // no Flickr data
  'Coronado': ['Chatbot (2022 - 2024)'],
  'Bridger-Teton': [], //should not show Visitor Characteristics
  'Mount Baker-Snoqualmie': [] //should not show Visitor Characteristics
}
```

**Other easily changeable options** can be [found here](https://github.com/OutdoorRD/trails-viz/wiki/Configurable-Changes)