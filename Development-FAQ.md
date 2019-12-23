*This page lists some of the common questions a new developer might ask. It also validates some of the design choices which may seem counter intuitive at first but are necessary for one reason or another.*<hr>

*Why does the [`prepare_data.py`](https://github.com/OutdoorRD/trails-viz/blob/multi-level-home-locations/trails-viz-api/trailsvizapi/repository/prepare_data.py) module stores everything to a dictionary?*  

If enabled lazy loading of the data into app which is necessary during build. If the data path is not available during build or install, the process will fail.

*Why is there an activated check in [`HomeLocationsMap.vue`](https://github.com/OutdoorRD/trails-viz/blob/multi-level-home-locations/trails-viz-app/src/components/HomeLocationsMap.vue#L227) and what is the point of `activateHomeLocationsMap` funciton?*  

To render the map, leaflet needs to know the dimensions of the viewport. On load of the app, the map div for home locations is hidden and hence everything is rendered incorrectly. When the tab is clicked for the first time, this check re-renders the map with correct dimensions.