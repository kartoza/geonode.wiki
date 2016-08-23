## Install Geonode on Kartoza5:

1. Firewall config

```
To                         Action      From
--                         ------      ----
8697                       ALLOW       Anywhere  # ssh
80                         ALLOW       Anywhere  # nginx
443                        ALLOW       Anywhere  # nginx ssl
25/tcp                     ALLOW       Anywhere  # smtp
8080/tcp                   ALLOW       Anywhere  # geoserver 
9993/tcp                   ALLOW       Anywhere  # apache2
```


1. Install requirement packages

  ```
sudo apt-get update
sudo apt-get install -y build-essential libxml2-dev libxslt1-dev libpq-dev zlib1g-dev
sudo apt-get install -y python-dev python-imaging python-lxml python-pyproj python-shapely python-nose python-httplib2 python-pip python-software-properties
sudo apt-get install -y --force-yes openjdk-6-jdk ant maven2 --no-install-recommends
sudo apt-get install -y git gettext
  ```

2. Install Postgresql (https://wiki.postgresql.org/wiki/Apt)

  ```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
sudo apt-get install wget ca-certificates
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install postgresql-9.4 pgadmin3
sudo passwd postgres  # I change it to "liamsi"
  ```

3. Create geonode role and database

  ```
su postgres
createdb geonode
psql
  ```

  In postgres's shell:

  ```
postgres=#
postgres=# \password postgres
postgres=# CREATE USER geonode WITH PASSWORD 'geonode'; # should be same as password in setting.py
postgres=# GRANT ALL PRIVILEGES ON DATABASE "geonode" to geonode;
postgres=# \q
exit # back to your user
  ```

4. Setup virtual environment

  ```
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python
export WORKON_HOME=~/.venvs
source /usr/local/bin/virtualenvwrapper.sh
export PIP_DOWNLOAD_CACHE=$HOME/.pip-downloads
# Or put those lines in bashrc file, and source it
mkvirtualenv geonode
workon geonode
  ```

5. Get the code

  ```
cd /home/web/
git clone https://github.com/kartoza/geonode.git
  ```

6. Add Nodejs PPA and other tools required for static development https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions
  ```
sudo apt-get install curl
sudo curl --silent --location https://deb.nodesource.com/setup_4.x | sudo bash -
sudo apt-get install nodejs
cd /home/web/geonode/geonode/static/
npm install --save-dev
  ```

7. sudo apt-get install libjpeg-dev
8. cd /home/web/
9. pip install -e geonode
10. Install java-7 (http://andrewelkins.com/blog/2013/08/26/how-to-install-java-7-on-debian-oracle-sucks/_)

  ```
sudo su -
echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee -a /etc/apt/sources.list
echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee -a /etc/apt/sources.list
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EEA14886
apt-get update
sudo apt-get install oracle-java7-installer
  ```

11. Install osgeo in virtual environment

  ```
sudo apt-get -y install libgdal-dev python-gdal # libgdal1h is not available in wheezy
# Check GDAL installed in host env
deactivate geonode
python -c "from osgeo import gdal; print gdal.\_\_version\_\_"
# finish checking
workon geonode
cd ~/.venv/geonode
mkdir build
pip install --download build GDAL==1.9.0
cd build
tar -xvzf GDAL-1.9.0.tar.gz
vim GDAL-1.9.0/setup.cfg
# Replace `gdal_config = ../../apps/gdal-config` with `gdal_config = /usr/bin/gdal-config`
cd GDAL-1.9.0
python setup.py build_ext --include-dirs=/usr/include/gdal
python setup.py install
# Check GDAL installed in virtual environment
cd /
python -c "from osgeo import gdal; print gdal.\_\_version\_\_"
  ```

18. Run geonode
    - paver setup
    - paver start (or paver start -b ip_address:port)

19. Run django (optionally, independently)
    - paver start_django # to start
    - paver stop_django # to stop

***

## Install redis

1. Download and install Redis
    - wget http://download.redis.io/redis-stable.tar.gz
    - tar xvzf redis-stable.tar.gz
    - cd redis-stable
    - make
    - make test # to test
    - if make test fails, because you didn't have tcl installed. Install it first
        - apt-get install tcl
    - make install # to copy redis-server and redis-cli to bin dir
2. Install as a daemon
    - Choose a port number, usually 6379. Every PORT text in the command means this number
    - sudo mkdir /etc/redis /var/redis # create daemon conf and data dir
    - sudo cp utils/redis_init_script /etc/init.d/redis_PORT
    - Edit /etc/init.d/redis_PORT and make sure REDISPORT var is assigned the correct port
    - sudo cp redis.conf /etc/redis/PORT.conf # copy conf file
    - sudo mkdir /var/redis/PORT # create db directory
    - Edit the configuration file, making sure to perform the following changes:
      - Set daemonize to yes (by default it is set to no).
      - Set the pidfile to /var/run/redis_PORT.pid (modify the port if needed).
      - Change the port accordingly.
      - Set your preferred loglevel.
      - Set the logfile to /var/log/redis_PORT.log
      - Set the dir to /var/redis/PORT (very important step!)
    - sudo update-rc.d redis_PORT defaults # Update runlevel daemon
3. Run daemon
    - /etc/init.d/redis_PORT start
4. Test connection using redis-cli
    - redis-cli -p PORT # will enter redis-cli, subsequent command will be from redis-cli
    - ping # should return PONG
    - save # should return OK
    - shutdown # shutting down redis-server

***

## Install celery for geonode

1. Install celery using pip as default root user
    - sudo pip install celery django-celery celery[redis] # because we use redis broker
2. All of the celery client configuration are already written in the geonode/settings.py . Check the BROKER_URL to make sure it is relevant with local redis installation (relevant port number). To override the settings, simply create geonode/local_settings.py and override relevant settings.
   ```
# App specific
# Geosafe - Celery
BROKER_URL = 'redis://localhost:6379/0'
CELERY_RESULT_BACKEND = BROKER_URL
CELERY_ALWAYS_EAGER = False
CELERY_EAGER_PROPAGATES_EXCEPTIONS = True
CELERY_IGNORE_RESULT = False
CELERY_SEND_EVENTS = True
CELERY_TASK_RESULT_EXPIRES = 24 * 3600
CELERY_DISABLE_RATE_LIMITS = True
CELERY_DEFAULT_QUEUE = "default"
CELERY_DEFAULT_EXCHANGE = "default"
CELERY_DEFAULT_EXCHANGE_TYPE = "direct"
CELERY_DEFAULT_ROUTING_KEY = "default"
CELERY_CREATE_MISSING_QUEUES = True

from kombu import Queue

CELERY_QUEUES = [
    Queue('default', routing_key='default'),
    Queue('cleanup', routing_key='cleanup'),
    Queue('update', routing_key='update'),
    Queue('email', routing_key='email'),
    Queue('inasafe-headless', routing_key='inasafe-headless'),
    Queue('geosafe', routing_key='geosafe'),
]

import djcelery
djcelery.setup_loader()

# base url used to resolve layer files accessed by InaSAFE Headless
# This is used so InaSAFE Headless can get the url of the layer files
# supplied by Geonode for the analysis (InaSAFE Headless can receive
# input layer in URL form).
# Set this to base url of the geonode server.
GEONODE_BASE_URL = 'http://geonode.kartoza.com/'
   ```

   We also need to fill celery configuration for InaSAFE Headless and Geonode integration. Assign environment variable for the InaSAFE Headless Broker URL (can be done using sourcing script). This broker is used for communication with InaSAFE Headless. It can be a different broker or the same with Geonode's internal celery broker specified above.

   ```
#!/bin/bash
export INASAFE_HEADLESS_BROKER_HOST=redis://localhost:6379/0
   ```

   Additionally, you can put the configuration in geosafe/tasks/headless/celeryconfig.py to override the settings.

   ```
BROKER_URL = 'redis://localhost:6379/0'
CELERY_RESULT_BACKEND = BROKER_URL
   ```
   
   This is a more preferred way to do it, because it is quite verbose.

3. Install celery worker as daemon
    - sudo ln -s \`pwd\`/scripts/celery/celeryd /etc/init.d/celeryd
    - sudo ln -s \`pwd\`/scripts/celery/celeryd-default /etc/default/celeryd
    - Modify /etc/default/celeryd, variable: CELERY_APP="geosafe" and CELERYD_CHDIR=(root directory of geonode)
    - sudo useradd -M celery && sudo usermod -L celery && sudo usermod -aG celery celery # Create user and group celery, make it non login
    - make sure to create /var/log/celery and /var/run/celery directory, and own it to celery user using chown
        - sudo mkdir /var/log/celery /var/run/celery
        - sudo chown celery:celery /var/log/celery /var/run/celery
        - sudo chmod 775 /var/log/celery /var/run/celery # to make sure member of groups can have write access
    - Now you can start celery worker using your own login name. To make sure, add your user to celery group
        - sudo usermod -aG celery <username>
        - newgrp celery # apply changes in your current shell, now you are in celery group
        - groups <username> # make sure you are listed here as celery member
    - run a worker:
        - celery multi [start/restart] worker1 -A geosafe --pidfile="/var/run/celery/%n.pid" --logfile="/var/log/celery/%n.log"
    - stopping a worker:
        - celery multi stopwait worker1 --pidfile="/var/run/celery/%n.pid"
4. You can run celery worker directly. Easier for development purposes. This will attach terminal to process.
    - celery -A geosafe worker -l info -Q default,cleanup,email,delete,geosafe

***

## Install InaSAFE-headless

1. Clone InaSAFE-headless 
    - git clone https://github.com/lucernae/inasafe-headless.git
2. Clone inasafe src directory:
    - cd deployment
    - ./setup.sh checkout develop # or other branch name
3. If you want, you can checkout specific branch or tag from src/inasafe directory yourself. For example, from lucernae/develop_functionality
    - cd src/inasafe
    - git remote add lucernae https://github.com/lucernae/inasafe.git
    - git fetch lucernae && git checkout lucernae/develop_functionality
4. Override celery app configuration as needed. Configuration file is located at src/inasafe/headless/celeryconfig.py

   ```
# fill broker url with the same broker used for InaSAFE-headless in geonode
BROKER_URL = 'redis://localhost:6379/0'
CELERY_RESULT_BACKEND = BROKER_URL

CELERY_ROUTES = {
    'headless.tasks.inasafe_wrapper': {
        'queue': 'inasafe-headless'
    }
}

CELERYD_CONCURRENCY = 1

# Directory to store analysis result of celery tasks
# This directory will be hosted by webserver (Apache or Nginx)
DEPLOY_OUTPUT_DIR = '/home/web/public_shares/geonode/headless'
# Base url of the hosted analysis result of celery tasks
# Match it with the same hosted url of the webserver
DEPLOY_OUTPUT_URL = 'drop.kartoza.com/geonode/headless'
   ```

5. Install and run simple static webserver to host analysis results. Update relevant configuration of **DEPLOY_OUTPUT_DIR** and **DEPLOY_OUTPUT_URL**. Web server is used to host analysis results. After performing the analysis, InaSAFE Headless needs to store the results somewhere so geonode or whatever entity who request the analysis can get the result via web url. So, this web server is just a simple one to serve that particular url that InaSAFE Headless gave to geonode (via celery tasks). Set **DEPLOY_OUTPUT_DIR** to a physical directory in the server where InaSAFE Headless can write the result to. Set **DEPLOY_OUTPUT_URL** to a base url where that directory will be served by this web server. See example above for staging server for more clarity.

6. Run celery worker for InaSAFE-headless (you can adapt the method used for celery used for geonode). If you use the same broker for celery-geonode, make sure to specify the queue name (inasafe-headless) so it doesn't clash with celery-geonode.
    - cd src/inasafe/
    - celery -A headless.celery_app worker -Q inasafe-headless -l info

7. If you are running in a headless environment (without graphics), then you need to execute command for step 6 using xvfb:
    - xvfb-run -a --server-args="-screen 0, 1024x768x24" celery -A headless.celery_app worker -Q inasafe-headless -l info

***

## Nginx Configuration
1. cd /etc/nginx/sites-enabled
2. sudo ln -s /home/web/geonode/geosafe/geonode.kartoza.nginx.conf .
3. sudo nginx -t (for testing)
4. sudo service nginx restart (restarting nginx to apply the configuration)

***

## Deploy QGIS Server with Apache.
You can read how to deploy qgis-server with Apache in http://hub.qgis.org/projects/quantum-gis/wiki/QGIS_Server_Tutorial#Webserver-configuration

If apache still returns 404 error, then try to enable cgi by doing this:

```
a2enmod cgi
a2enmod cgid
a2enmod fcgid
```

This happens because default apache conf contains include guard for including CGI.

***
## Set up the qgis server plugin
We want to install the plugin to `/home/web/qgis_server_plugins`.
The plugin is hosted here : 
* https://github.com/Gustry/otf-project

1. `mkdir /home/web/qgis_server_plugins`
2. `cd /home/web/qgis_server_plugins`
3. `git clone https://github.com/Gustry/otf-project.git`

Configure apache for the plugin : 
Edit your apache configuration file where you are using qgis server

```
# If you are using Fcgid
FcgidInitialEnv LC_ALL "en_US.UTF-8"
FcgidInitialEnv PYTHONIOENCODING UTF-8
FcgidInitialEnv LANG "en_US.UTF-8"
FcgidInitialEnv QGIS_DEBUG 1
FcgidInitialEnv QGIS_SERVER_LOG_FILE /tmp/qgis.log
FcgidInitialEnv QGIS_SERVER_LOG_LEVEL 0
FcgidInitialEnv QGIS_PLUGINPATH "/home/web/qgis_server_plugins"

# For simple CGI: ignored by fcgid
SetEnv QGIS_DEBUG 1
SetEnv QGIS_SERVER_LOG_FILE /tmp/qgis.log
SetEnv QGIS_SERVER_LOG_LEVEL 0
SetEnv QGIS_PLUGINPATH "/home/web/qgis_server_plugins"
```

Set write permission to the apache user. (we should find better here) : 

`sudo chmod 777 -R /home/web/geonode/geonode/qgis_layer`

Restart apache

`sudo service apache2 restart`

More informations how to install qgis server plugins : 
* http://www.itopen.it/qgis-server-python-plugins-tutorial/
* http://www.itopen.it/qgis-server-python-plugins-ubuntu-setup/

***
## Set Up Geonode to work with QGIS Server
1. Add `'geonode.qgis_server'` in GEONODE_APPS in `settings.py` file
2. Comment out 'geonode.geoserver' in GEONODE_APPS in `settings.py` file
3. Add this in your `local_settings.py`
   
   Set `leaflet` as you default preview library.
   ```python
# Default preview library
LAYER_PREVIEW_LIBRARY = 'leaflet'
```
   Configurations for qgis_server django app. Most of them are merely location of certain files, beside the `qgis_server_url`. It's the url of your qgis-server.
   In our case, we use apache, and we set it to listen to another port, 9995 (since nginx has already taken port 80).
   ```python
# QGIS Server Backend
tiles_directory = os.path.join(PROJECT_ROOT, "qgis_tiles")
QGIS_SERVER_CONFIG = {
    'tiles_directory': tiles_directory,
    'tile_path': tiles_directory + '/%s/%d/%d/%d.png',
    'legend_path': tiles_directory + '/%s/legend.png',
    'thumbnail_path': tiles_directory + '/%s/thumbnail.png',
    'qgis_server_url': 'http://127.0.0.1:9995/cgi-bin/qgis_mapserv.fcgi',
    'layer_directory': os.path.join(PROJECT_ROOT, "qgis_layer")
}
   ```
   Configuration for django-leaflet. Please don't set SRID to None. It will cause an error, see https://github.com/GeoNode/geonode/issues/2267#issuecomment-190591636
   ```python
LEAFLET_CONFIG = {
    'TILES': [
        # Find tiles at:
        # http://leaflet-extras.github.io/leaflet-providers/preview/

        # Map Quest
        ('Map Quest',
         'http://otile4.mqcdn.com/tiles/1.0.0/osm/{z}/{x}/{y}.png',
         'Tiles Courtesy of <a href="http://www.mapquest.com/">MapQuest</a> '
         '&mdash; Map data &copy; '
         '<a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>'),
        # Stamen toner lite.
        # ('Watercolor',
        #  'http://{s}.tile.stamen.com/watercolor/{z}/{x}/{y}.png',
        #  'Map tiles by <a href="http://stamen.com">Stamen Design</a>, \
        #  <a href="http://creativecommons.org/licenses/by/3.0">CC BY 3.0</a> &mdash; Map data &copy; \
        #  <a href="http://openstreetmap.org">OpenStreetMap</a> contributors, \
        #  <a href="http://creativecommons.org/licenses/by-sa/2.0/">CC-BY-SA</a>'),
        # ('Toner Lite',
        #  'http://{s}.tile.stamen.com/toner-lite/{z}/{x}/{y}.png',
        #  'Map tiles by <a href="http://stamen.com">Stamen Design</a>, \
        #  <a href="http://creativecommons.org/licenses/by/3.0">CC BY 3.0</a> &mdash; Map data &copy; \
        #  <a href="http://openstreetmap.org">OpenStreetMap</a> contributors, \
        #  <a href="http://creativecommons.org/licenses/by-sa/2.0/">CC-BY-SA</a>'),
    ],
    'PLUGINS': {
        'esri-leaflet': {
            'js': 'lib/js/esri-leaflet.js',
            'auto-include': True,
        },
        'leaflet-fullscreen': {
            'css': 'lib/css/leaflet.fullscreen.css',
            'js': 'lib/js/Leaflet.fullscreen.min.js',
            'auto-include': True,
        },
    },
    'SRID': 3857
}
```