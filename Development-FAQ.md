*This page lists some of the common questions a new developer might ask. It also validates some of the design choices which may seem counter intuitive at first but are necessary for one reason or another.*<hr>

*Why does the [`prepare_data.py`](https://github.com/OutdoorRD/trails-viz/blob/multi-level-home-locations/trails-viz-api/trailsvizapi/repository/prepare_data.py) module stores everything to a dictionary?*  

It enables lazy loading of the data into app which is necessary during build. If the data path is not available during build or install, the process will fail.

*Why is there an activated check in [`HomeLocationsMap.vue`](https://github.com/OutdoorRD/trails-viz/blob/multi-level-home-locations/trails-viz-app/src/components/HomeLocationsMap.vue#L227) and what is the point of `activateHomeLocationsMap` funciton?*  

To render the map, leaflet needs to know the dimensions of the viewport. On load of the app, the map div for home locations is hidden and hence everything is rendered incorrectly. When the tab is clicked for the first time, this check re-renders the map with correct dimensions.

*While getting the geojson of sites for a project, why does the [`get_project_sites`](https://github.com/OutdoorRD/trails-viz/blob/master/trails-viz-api/trailsvizapi/repository/projects_and_sites.py#L4) function has a `str.contains` instead of a concrete project code match?*

It's possible that a site belongs to more than one project. In that case the project code would be in the format `Prjct_code: <code1>, <code2>`. For example the site id 116 has `Prjct_code: MBS_PIL, MBS_SARL`. The `str.contains` includes the site in the geojson for either of the project.
This has to be taken care of while updating constants in [`app_config.py`](https://github.com/OutdoorRD/trails-viz/blob/master/trails-viz-api/trailsvizapi/config/app_config.py). Notice that the combination of project codes has been mentioned as keys in the constants dictionaries in all but `PROJECT_NAMES`.