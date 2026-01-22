UNDER CONSTRUCTION

These instructions walk you through the process of updating an existing dashboard. Instructions for [deploying a new dashboard can be found here](https://github.com/OutdoorRD/trails-viz/wiki/Adding-New-Project-to-Dashboard).
### Data structure
The current data structure in `trails-viz-data` is [described here](https://github.com/OutdoorRD/trails-viz/wiki/Adding-New-Project-to-Dashboard). 

### 1. Update the project datasets
First, Create an issue for updating the given project you're working with, and create new branch referencing that issue (eg. `isXX-YYYY-project-update`). 

Next, Copy updated datasets versions produced from the modeling step (eg. `viz-model` [linked here](https://github.com/OutdoorRD/viz-model)). [Instructions here](https://github.com/OutdoorRD/trails-viz/wiki/Adding-New-a-Project-to-Dashboard#1-adding-new-data) describe the necessary files and cols needed by the dashboard. If there were any changes made to the `aoi.geojson`, you may need to update and rename that file accordingly.  

### 2. Update the project `README`
Now update the project specific `README` files, namely dates and datasets that go into this dashboard and modeling results.

### 3. Test `trails-viz` locally 
Time to test locally before your final step. Follow these [instructions here](https://github.com/OutdoorRD/trails-viz/wiki/Development) to deploy and test locally. 

### 4. File a PR! 
Finally you're ready to file a PR! **This must be reviewed by someone else on the team!** Once this PR is merged into the `main` branch `trails-viz` dashboard will update, thanks to the CICD workflows, [linked here](https://github.com/OutdoorRD/trails-viz/wiki/Continuous-Integration-Continuous-Deployment). In your PR request that the review test the dashboard locally and specify the main changes made. 


