There are several ways to run the docker image on GCP. We currently deploy it on a VM which is optimized to run docker container. Here are the steps to set that up:

* Create a VM instance with the desired configuration. Select the box which says that the VM will be used to deploy container. Also check the boxes to allow HTTP & HTTPS traffic. (This will allow all traffic on port 80 & 443)
* SSH into the container and transfer all the data files and credentials files. Refer to [required directories](https://github.com/OutdoorRD/trails-viz/wiki/Docker-Image-Info#required-directories) for file requirements
* Once the VM instance is created, from the compute engine console, click on the instance and click edit. Then in the container section, update the image to `outdoorrd/trails-viz:latest`
* In the advanced container options, add volume to mount the host path of `data-files` and `credentials` to the container
* In the environment variable section, set the environment variables. Refer to the section on [required variables](https://github.com/OutdoorRD/trails-viz/wiki/Docker-Image-Info#environment-variables)
* Click on save and then restart the VM
* Once the VM is up, the website can be accesses using the public (external) IP of the VM.


### Deployment Steps to socialtrails GCP Instance
* Confirm the [Travis CI build succeeded](https://app.travis-ci.com/github/OutdoorRD/trails-viz) after the PR was merged into [trails-viz](https://github.com/OutdoorRD/trails-viz). The VM will import the latest container from Travis every time it boots.
* SSH to the [socialtrails](https://console.cloud.google.com/compute/instancesDetail/zones/us-west1-b/instances/socialtrails?project=recsetgo) VM (35.212.243.51) and update the data in `/home/woodsp/app/trails-viz-data`. Be sure to checkout master and git pull the latest changes. 
* Also via SSH, remove any old docker images that are leftover from previous deployments, with 
```
docker images 
docker rmi <hash>
```
For the current image (tagged as "latest"), you'll first need to stop the container that is running this image:
```
docker ps # view the running docker processes
docker stop <container_hash> # stop the container running trails-viz:latest
docker rm <container_hash> # remove the same container
docker rmi <image_hash> # remove the image, too
```
If you’re curious why we do this step: the VM isn’t configured with enough memory to hold more than a couple images.  So, if we don’t delete old images, it won’t be import the newest one, and the dashboard won’t update properly.  
* Stop and start the VM.  You can use the [GCP GUI console](https://console.cloud.google.com/compute/instances?project=recsetgo) for this task.
* Test by browsing https://trailtrends.outdoorrd.org/.  Note that it takes a few minutes for the VM and then docker image to spin up.  Then, the first time you view a project on the webpage, the app loads all data into memory on the VM, which also takes a minute or so.  After that, everything should be snappy.