Adding a new social media platform (e.g. ebird, alltrails) is requires modifying files in both the `back` and `front end` of the app. 

### Front End Changes 
1. `trails-viz-app/src/components/`
- [BarGraph.vue](https://github.com/OutdoorRD/trails-viz/blob/master/trails-viz-app/src/components/BarGraph.vue)
- [TimeSeries.vue](https://github.com/OutdoorRD/trails-viz/blob/master/trails-viz-app/src/components/TimeSeries.vue)

The quickest way to see the locations where lines of code need to be added for  a new social media platform, do a `command + F` search for `ebird`. Start at the top and work you way down through all the instances where a new line will need to be added for the new platform. I usually copy and paste the code from the last platform that is present in the code and then modify it match the new platform. 

2. `trails-viz-app/src/store/`
- [constants.js](https://github.com/OutdoorRD/trails-viz/blob/master/trails-viz-app/src/store/constants.js) Here is where you'll add the color constant for the new platform. Again, do a search for `ebird` and fill in a new entry for the new platform under all the occurrences for `ebird`. 




### Back End Changes 
1. `trails-viz-api/trailsvizapi/config/`
- [app_config.py](https://github.com/OutdoorRD/trails-viz/blob/master/trails-viz-api/trailsvizapi/config/app_config.py)
Add your new platform as a value in the `DATA_COLUMNS` dictionary for the appropriate projects that will be using that platform. 
2. `trails-viz-api/trailsvizapi/repository/`
- [estimates.py](https://github.com/OutdoorRD/trails-viz/blob/master/trails-viz-api/trailsvizapi/repository/estimates.py)
Do a search for `ebird` and add your new platform to the ` _get_estimates` function inside the `site_data` list. 