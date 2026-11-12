## About
The [TrailTrends](https://trailtrends.outdoorrd.org/) dashboard is deployed on [DigitalOcean droplet](https://cloud.digitalocean.com/projects/dd792864-dd14-4f99-94b2-9bc9e8e3938f/resources?i=665a20).

## Prerequisite:
To perform any of the processes on this page, you must already be a member of Outdoor R&D on [DigitalOcean](https://www.digitalocean.com/).

## Accessing the Droplet Console
The Droplet Console is a native-like terminal access to the Droplet from your browser. Steps to access Droplet Console:
1. Under the PROJECTS tab, click on trails-viz
2. Under DROPLETS, click on ord-droplet
3. Click on the Actions tab
4. Click on "Connect". Select "Web Console".
5. Under username, input "nginx".
6. Click on Launch Droplet Console
7. A DigitalOcean Droplet Web Console should pop up, giving you remote access to the droplet!

## Monitoring Droplet Performance
1. Under the PROJECTS tab, click on trails-viz
2. Under DROPLETS, click on ord-droplet
3. If not already selected, click on the Graphs tab
4. Now you can view different performance graphs across a selected period.

## Restarting the Server
A manual server restart may be required if the dashboard is down. A few common issues have been identified:
1. The server may fail to restart after Certbot performs an automated certificate renewal.
2. The server may need to be manually started when the DigitalOcean droplet is resized.

Follow the steps below to perform a manual restart:
1. Access the Droplet Console by following steps [above](https://github.com/OutdoorRD/trails-viz/wiki/DigitalOcean-Troubleshooting#accessing-the-droplet-console).
2. In the DigitalOcean Droplet Web Console, run `cd trails-viz/web-server-conf/`
3. Run `sudo ./start.sh`

After restarting the server, go to [trailtrends.outdoorrd.org](https://trailtrends.outdoorrd.org/) and load one of the project pages (e.g., https://trailtrends.outdoorrd.org/dashboard/WestCascades) to force the dashboard to re-cache the data. This may take a few minutes the first time.

## Common Troubleshooting + Tips
1. Certbot Auto-Renewal: the Certbot auto-renews the dashboard's certificate every two months. A manual server restart may be required after each auto-renewal. To future devs, to eliminate this manual intervention, the post-renewal script at `/etc/letsencrypt/renewal-hooks/post/start-services.sh` may need to be updated.

2. Physical Resource Limitations: the server may crash due to limited resources (typically memory) on the droplet. View the resource usage graphs [here](https://cloud.digitalocean.com/droplets/450038905/graphs?i=665a20&period=hour). If any resource graphs are consistently stuck at 100%, consider upsizing the droplet to meet your demands. To upsize a droplet, click on **Upsize Droplet**. Once upsizing is complete, the server will need to be manually started.

3. New Bugs: reading the logs is one of the best ways to debug deployment issues. Here are some useful logs and their folder paths:
* uwsgi logs found inside `/var/log/uwsgi`
* access and error logs for nginx found inside `/var/log/nginx`
* certbot logs found inside `/var/log/letsencrypt`