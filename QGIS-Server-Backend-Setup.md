# I.Geonode with QGIS Server
The first task is to get Geonode working with a QGIS Server backend.
## Setup
* Ubuntu 16.04 xenial
* Geonode kartoza/geonode, qgis_server branch in `/home/data`  
* QGIS 2.14.3
* PostgreSQL 9.5
* GDAL 1.11.3
* Django 1.8.7
* Toolbox : `apt-get install git python-pip python-virtualenv`

## Apache
* `apt-get install apache2 libapache2-mod-wsgi `

## QGIS Server and the plugin OTF-Project
* QGIS Server  
```
echo 'deb http://qgis.org/debian xenial main' >> /etc/apt/sources.list 
apt-get update
apt-get install qgis-server python-qgis libapache2-mod-fcgid
```
I got this problem with libapache2-mod-fcgid: 
```
perl: warning: Setting locale failed.
perl: warning: Please check that your locale settings:
        LANGUAGE = "en_ZA:en",
        LC_ALL = (unset),
        LC_TIME = "fr_FR.UTF-8",
        LC_MONETARY = "fr_FR.UTF-8",
        LC_ADDRESS = "fr_FR.UTF-8",
        LC_TELEPHONE = "fr_FR.UTF-8",
        LC_NAME = "fr_FR.UTF-8",
        LC_MEASUREMENT = "fr_FR.UTF-8",
        LC_IDENTIFICATION = "fr_FR.UTF-8",
        LC_NUMERIC = "fr_FR.UTF-8",
        LC_PAPER = "fr_FR.UTF-8",
        LANG = "en_ZA.UTF-8"
    are supported and installed on your system.
perl: warning: Falling back to a fallback locale ("en_ZA.UTF-8").
locale: Cannot set LC_ALL to default locale: No such file or directory
```
So to fix this problem :  
`export LC_ALL="C"`  
Maybe : 
```
export LC_ALL="en_US.UTF-8"
export LC_CTYPE="en_US.UTF-8"
sudo dpkg-reconfigure locales
```


* Let's configure Apache for QGIS Server
```
a2enmod fcgid
a2enconf serve-cgi-bin 
```

* OTF Project, a plugin for QGIS Server  
```
sudo mkdir -p /opt/qgis-server/plugins
cd /opt/qgis-server/plugins
git clone https://github.com/kartoza/otf-project.git
cd otf-project/ && git checkout 0a44fa4ccc40a5645af7d4349c63b9bb2f995595 && cd ..
```
Edit Apache, this is just a test configuration **as we will override these settings later with django**:
`vim /etc/apache2/sites-available/001-qgis-server.conf`  

Copy/paste with changing directory (check the other apache config below)
```
<VirtualHost *:80>
  ServerAdmin webmaster@localhost
  DocumentRoot /var/www/html

  ErrorLog ${APACHE_LOG_DIR}/qgis-server-error.log
  CustomLog ${APACHE_LOG_DIR}/qgis-server-access.log combined

  FcgidIOTimeout 120
  FcgidInitialEnv LC_ALL "en_US.UTF-8"
  FcgidInitialEnv PYTHONIOENCODING UTF-8
  FcgidInitialEnv LANG "en_US.UTF-8"
  FcgidInitialEnv QGIS_DEBUG 1
  FcgidInitialEnv QGIS_SERVER_LOG_FILE /tmp/qgis-000.log
  FcgidInitialEnv QGIS_SERVER_LOG_LEVEL 0
  FcgidInitialEnv QGIS_PLUGINPATH "/opt/qgis-server/plugins"

  ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
  <Directory "/usr/lib/cgi-bin">
      AllowOverride All
      Options +ExecCGI -MultiViews +FollowSymLinks
      # for apache2 > 2.4
      Require all granted
      #Allow from all
  </Directory>
 </VirtualHost>
```  
```
a2dissite 000-default
a2ensite 001-qgis-server
service apache2 restart
```

* Checking that QGIS Server is running : 
`http://humanitarian.kartoza.com/cgi-bin/qgis_mapserv.fcgi` should give : 
```
<ServiceExceptionReport version="1.3.0"><ServiceException code="Service configuration error">Service unknown or unsupported</ServiceException></ServiceExceptionReport>
```
* Checking that OTF plugin is working in QGIS :
`http://humanitarian.kartoza.com/cgi-bin/qgis_mapserv.fcgi?SERVICE=MAPCOMPOSITION` should give : 
`PROJECT is missing.`

## PostgreSQL
* PostgreSQL  
`apt-get install postgresql postgresql-contrib`  

Username and password should be set in ansible.
Configuration : 
```
sudo -u postgres createuser -P geonode` # password `geonode`
sudo -u postgres createdb -O geonode geonode
exit
```

Edit `/etc/postgresql/9.5/main/pg_hba.conf`  
Replace : 
```
# "local" is for Unix domain socket connections only
local   all             all                                     peer 
```
by
```
# "local" is for Unix domain socket connections only
local   all             all                                     md5 
```
Edit `/etc/postgresql/9.5/main/postgresql.conf`  
Replace `port = 5433` by `port = 5432`  

`service postgresql restart`  

## Geonode [from geonode doc](http://docs.geonode.org/en/master/tutorials/admin/install/custom_install.html#configure-manually):      

`apt-get install gcc gdal-bin gettext libgeos-dev libjpeg-dev libpng-dev libpq-dev libproj-dev libxml2-dev libxslt-dev python-dev python-gdal python-imaging python-pastescript python-psycopg2 python-urlgrabber`

### Virtualenv and GIT : 
Next block updated for **ANSIBLE**
```
cd /home/data  
virtualenv venv --system-site-packages # virtualenv -p /usr/bin/python venv --system-site-packages
source venv/bin/activate
git clone --depth 1 https://github.com/geonode/geonode.git
```
* Now, we are inside the virtualenv  

Without sudo : 
Next block updated for **ANSIBLE**
```
This needs to be executed in the /home/data/geonode directory:
pip install pip==8.1.1 # There is a problem with 8.1.2 provided by default, we need to downgrade.  
pip install -e .
pip install https://github.com/kartoza/geonode_qgis_server/archive/develop.zip
```
We have some expected failures with these commands, but we need them.
``` 
This also needs to be executed in the /home/data/geonode directory:

python manage.py migrate base # Expected failure
python manage.py migrate layers # Expected failure
python manage.py syncdb
```
```
python manage.py createsuperuser # geonode geonode, need to be setup by the user in the ansible script
python manage.py collectstatic
```
In the virtualenv, check that `python -c "from osgeo import gdal; print gdal.__version__"` is working : 1.11.3

### Geonode settings and permissions 
```
cd /home/data/geonode/geonode
cp local_settings.py.qgis.sample local_settings.py
```

In `local_settings.py` : 
  * Change `TIME_ZONE = 'America/Chicago'` to the good timezone : `Africa/Johannesburg`
  * Change `SITEURL = 'http://localhost:8000/` to your domain.
  * If the user/password for DB is different than geonode/geonode, you need to update the credentials too.
These settings should be in the ansible script.

In `settings.py` : 
  * Comment the line 'geoserver' in the INSTALLED_APPS.
  * Uncomment the line 'qgis_server' in the INSTALLED_APPS.

Geonode will check if the OS environment variable `DEBUG` is present. The ansible script should set this variable using a ansible variable. True or False.

Give right to QGIS Server to write in the directory.
```
sudo chown www-data -R /home/data/geonode/geonode/qgis_layer
sudo mkdir -p /home/data/geonode/geonode/qgis_tiles
sudo chown www-data -R /home/data/geonode/geonode/qgis_tiles
sudo mkdir -p /home/data/geonode/geonode/uploaded
sudo chown www-data -R /home/data/geonode/geonode/uploaded
```

## Geonode and apache
Edit `sudo nano /etc/apache2/sites-available/000-default.conf`  
The name of the WSGI process `geonode-wsgi`, `ServerName` and `ServerAdmin` need to be setup by the user in the ansible script with some ansible variables.

```
<VirtualHost *:80>
        ServerName www.YOUR_SERVER.com

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html

        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        Alias /static /home/data/geonode/geonode/static_root/
        <Directory /home/data/geonode/geonode/static_root>
           Require all granted
        </Directory>

        <Directory /home/data/geonode/geonode>
           <Files wsgi.py>
               Require all granted
           </Files>
        </Directory>

        WSGIDaemonProcess geonode-wsgi python-home=/home/data/venv python-path=/home/data/geonode
        WSGIProcessGroup geonode-wsgi
        WSGIScriptAlias / /home/data/geonode/geonode/wsgi.py

        # ErrorLog ${APACHE_LOG_DIR}/qgis-server-error.log
        # CustomLog ${APACHE_LOG_DIR}/qgis-server-access.log combined

        FcgidIOTimeout 120
        FcgidInitialEnv LC_ALL "en_US.UTF-8"
        FcgidInitialEnv PYTHONIOENCODING UTF-8
        FcgidInitialEnv LANG "en_US.UTF-8"
        FcgidInitialEnv QGIS_DEBUG 1
        FcgidInitialEnv QGIS_SERVER_LOG_FILE /var/log/qgis-server.log-000.log
        FcgidInitialEnv QGIS_SERVER_LOG_LEVEL 0
        FcgidInitialEnv QGIS_PLUGINPATH "/opt/qgis-server/plugins"

        ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
        <Directory "/usr/lib/cgi-bin">
           AllowOverride All
           Options +ExecCGI -MultiViews +FollowSymLinks
           Require all granted
        </Directory>

        #Include conf-available/serve-cgi-bin.conf
</VirtualHost>
```
```
sudo a2dissite 001-qgis-server
sudo a2ensite 000-default
sudo service apache2 reload
```

# II. Geonode with GeoSAFE
We need another Ansible script for that part. This work needs Geonode working with the QGIS backend.
Use geonode that contains QGIS Server that we setup previously. Make sure python is from virtualenv we set up earlier, so it have access to geonode package, osgeo, and celery.

## A. InaSAFE Headless

This is to setup InaSAFE Headless, which is a system GeoSAFE needed to calculate InaSAFE analysis.

## Setting up a celery broker

* Install Redis

  Now it is included by default in ubuntu xenial package.

  ```
sudo apt-get install redis-server
pip install redis celery[redis]
  ```

## Setup webserver to use as deployment server for analysis result

1. Install Apache as webserver (should already be done in previous step)
2. Define two ansible variable, with this value (the following is not a command, but just the context for the next part)

   ```
DEPLOY_OUTPUT_DIR=/var/www/html/geosafe/inasafe-headless
SERVER_NAME=http://inasafe-headless.kartoza.com # (Whatever the server domain name where apache is)
DEPLOY_OUTPUT_URL=SERVER_NAME/inasafe-headless
DOCUMENT_ROOT=/var/www/html/geosafe
   ```

3. Put site configuration. Use the value we set defined previously. DOCUMENT_ROOT is DEPLOY_OUTPUT_DIR up one level. Put it on /etc/apache2/sites-available as 000-inasafe-headless.conf

   ```
<VirtualHost *:80>
	ServerName SERVER_NAME

	ServerAdmin webmaster@localhost
	DocumentRoot DOCUMENT_ROOT

</VirtualHost>
   ```

4. Make sure Apache can read DEPLOY_OUTPUT_DIR

   ```
sudo chgrp -R www-data DEPLOY_OUTPUT_DIR
sudo chmod -R +r DEPLOY_OUTPUT_DIR
   ```
5. Enable site

   ```
a2ensite 000-inasafe-headless.conf
sudo service apache2 reload
   ```

## Setup InaSAFE Headless

1. Create a working directory for InaSAFE Headless, for now we will call it [root]. Perhaps in /home/src ?

   ```
mkdir -p /home/src
cd /home/src
   ```

2. Checkout InaSAFE develop branch:

   ```
git clone https://github.com/inasafe/inasafe.git
   ```

3. Use [root]/headless/celeryconfig_sample.py as template. The file result will be [root]/headless/celeryconfig.py

4. Sample configuration for production instance. Don't forget to fill in DEPLOY_OUTPUT_DIR and DEPLOY_OUTPUT_URL using values we setup in the previous step. Just replace the value using ansible templating.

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
DEPLOY_OUTPUT_DIR = '/var/www/html/geosafe/inasafe-headless'
# Base url of the hosted analysis result of celery tasks
# Match it with the same hosted url of the webserver
DEPLOY_OUTPUT_URL = 'http://inasafe-headless.kartoza.com/geosafe/inasafe-headless'
   ```

5. Create new user called inasafe-headless. Assign to group www-data. Own DEPLOY_OUTPUT_DIR

   ```
sudo useradd -r -s /bin/false inasafe-headless
sudo usermod -aG www-data inasafe-headless
sudo chown -R inasafe-headless DEPLOY_OUTPUT_DIR
   ```

6. Run celery worker for InaSAFE Headless as inasafe-headless user. Execute it on [root] folder (to find run-env-linux.sh).

   ```
sudo apt-get install xvfb
sudo su inasafe-headless
source run-env-linux.sh /usr
xvfb-run -a --server-args="-screen 0, 1024x768x24" celery -A headless.celery_app worker -Q inasafe-headless -l info
   ```

## B. GeoSAFE in Geonode

1. Go to root folder that contains the geonode repo. Clone geosafe django app. This will create geosafe folder with the same level as geonode folder and manage.py script.

   ```
git clone https://github.com/kartoza/geosafe.git
cd geosafe
git checkout v0.1.1
   ```

2. Create geosafe settings by copying it from local_settings.sample.py in geosafe folder. From the root folder of geosafe repo. Use local_settings.sample.py as template. File result would be local_settings.py in the same folder

   ```
cp local_settings.sample.py local_settings.py
   ```

   Set this variable:

   ```
BROKER_URL='redis://localhost:6379/0'
GEONODE_BASE_URL=(The URL for this geonode instance, accessible from public network. Ends with slash /)
   ```

4. Import this settings (geosafe/local_settings.py) in the last line of geonode's local_settings.py. That way, this settings will be included when geonode settings is initialized. Add this following line to [geonode repo]/geonode/geonode/local_settings.py

   ```
from geosafe.local_settings import *
   ```

5. Create Geosafe-InaSAFE Headless settings by copying it from tasks/headless/celeryconfig_sample.py in geosafe folder. You might use this file as ansible template. Replace BROKER_URL value with previous ansible variable.

   ```
cp tasks/headless/celeryconfig_sample.py tasks/headless/celeryconfig.py
   ```

6. After this, GeoSAFE will be included in django, when geonode is started. Restart Geonode to apply settings. From geonode repo folder.

   ```
paver stop_django
paver start_django
   ```

7. Run celery worker for geonode (and geosafe). Run it from geonode repo root directory (where there is geonode, geosafe, and manage.py file)

   ```
celery -A geosafe worker -l info -Q default,cleanup,email,delete,geosafe
   ```