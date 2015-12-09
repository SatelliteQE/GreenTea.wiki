# How to your first steps

## Installation with Apache2 ##

At first you install project as description in Dockerfile and then install packages with uwsgi and httpd.

For Fedora:

 `dnf install uwsgi-plugin-common mod_proxy_uwsgi httpd -y`

Configure uwsgi script [config.xml](https://github.com/SatelliteQE/GreenTea/blob/master/tttt/conf/config.xml) and now you can run project with uwsgi:

 `uwsgi -c tttt/conf/config.xml`

And configure sites for Apache2 you can find [here](https://github.com/SatelliteQE/GreenTea/tree/master/tttt/conf/httpd)
 * enable site https://github.com/SatelliteQE/GreenTea/blob/master/tttt/conf/httpd/00-greentea-enable.conf
 * disable site (for restarting) https://github.com/SatelliteQE/GreenTea/blob/master/tttt/conf/httpd/00-greentea-disable.conf