There are several ways to run the docker image on GCP. We currently deploy it on a VM which is optimized to run docker container. Here are the steps to set that up:

* Create a VM instance with the desired configuration. Select the box which says that the VM will be used to deploy container. Also check the boxed to allow HTTP & HTTPS traffic. (This will allow all traffic on port 80 & 443)
* SSH into the container and transfer all the data files and credentials files. Refer to [required directories](https://github.com/OutdoorRD/trails-viz/wiki/Docker-Image-Info#required-directories) for file requirements
* Once the VM instance is created, from the compute engine console, click on the instance and click edit. Then in the container section, updated the image to `outdoorrd/trails-viz:latest`
* In the advanced container options, add volume to mount the host path of `data-files` and `credentials` to the container
* In the environment variable section, set the environment variables. Refer to the section of [required variables](https://github.com/OutdoorRD/trails-viz/wiki/Docker-Image-Info#environment-variables)
* Click on save and then restart the VM
* Once the VM is up, the website can be accesses using the public (external) IP of the VM.