# QGIS Server Backend Configuration

The fastest way to get QGIS Server backend setup is by using docker recipe.
An example of orchestration can be seen here: [docker-geosafe](https://github.com/kartoza/docker-geosafe).
This article will explain the necessary step to setup GeoNode server with QGIS Server backend.

## QGIS Server setup

To get QGIS Server running easily, we can use existing docker images.
For more in depth article about QGIS Server itself, you can go here: [QGIS As OGC Server](http://docs.qgis.org/2.14/en/docs/user_manual/working_with_ogc/ogc_server_support.html).
You can use the following docker-compose entry to add qgis-server services (modify accordingly).

```
qgis-server:
    image: kartoza/qgis-server:LTR
    environment:
      - DEBUG=False
      - QGIS_LOG_FILE=/tmp/qgis-server/qgis.log
      - QGIS_SERVER_LOG_FILE=/tmp/qgis-server/qgis-server.log
      # Log level 0 is the lowest (catch all), 5 is the highest (only fatal error)
      - QGIS_DEBUG=5
      - QGIS_SERVER_LOG_LEVEL=5
      - QGIS_PLUGINPATH=/opt/qgis-server/plugins/
      # It is important to include this environment variable
      # QGIS-Server:LTR cgi needs it
      - QGIS_PROJECT_FILE=
    network_mode: "bridge"
```

Above yaml configuration will spawn the bare minimum of QGIS Server backend. Next, we have to add some more configuration to mount necessary volumes, depending on your configuration.

To test that QGIS Server is running, you can try access it via HTTP. To be able to access it easily in your local machine, expose 80 port to another port in your local machine.

```
qgis-server:
    image: kartoza/qgis-server:LTR
    environment:
      - DEBUG=False
      - QGIS_LOG_FILE=/tmp/qgis-server/qgis.log
      - QGIS_SERVER_LOG_FILE=/tmp/qgis-server/qgis-server.log
      # Log level 0 is the lowest (catch all), 5 is the highest (only fatal error)
      - QGIS_DEBUG=5
      - QGIS_SERVER_LOG_LEVEL=5
      - QGIS_PLUGINPATH=/opt/qgis-server/plugins/
      # It is important to include this environment variable
      # QGIS-Server:LTR cgi needs it
      - QGIS_PROJECT_FILE=
    network_mode: "bridge"
    ports:
      # exposing port 80 to 9003 in your local machine
      - '9003:80'
```

To access it, just use 'localhost:9003' as the url. The following messages should appear:

```
<ServiceExceptionReport xmlns="http://www.opengis.net/ogc" version="1.3.0">
<ServiceException code="Service configuration error">Service unknown or unsupported</ServiceException>
</ServiceExceptionReport>
```

### OTF Project

OTF Project is a QGIS Server plugin needed to support QGIS Server as GeoNode backend. You can get the plugin here:
https://github.com/kartoza/otf-project. To install the plugin, we need to mount the code to QGIS_PLUGINPATH location. Let's suppose the directory that contains OTF Project is [otf-project], then we add volumes mounting option to our docker-compose configuration:

```
qgis-server:
    image: kartoza/qgis-server:LTR
    volumes:
      - './[otf-project]:/opt/qgis-server/plugins/otf-project'
    environment:
      - DEBUG=False
      - QGIS_LOG_FILE=/tmp/qgis-server/qgis.log
      - QGIS_SERVER_LOG_FILE=/tmp/qgis-server/qgis-server.log
      # Log level 0 is the lowest (catch all), 5 is the highest (only fatal error)
      - QGIS_DEBUG=5
      - QGIS_SERVER_LOG_LEVEL=5
      - QGIS_PLUGINPATH=/opt/qgis-server/plugins/
      # It is important to include this environment variable
      # QGIS-Server:LTR cgi needs it
      - QGIS_PROJECT_FILE=
    network_mode: "bridge"
    ports:
      # exposing port 80 to 9003 in your local machine
      - '9003:80'
```

Restart the container and test this following url: 'http://localhost:9003/?SERVICE=MAPCOMPOSITION'. It should return ```PROJECT is missing.```

### Mount QGIS folder locations

The next step is to mount the path where GeoNode used to store QGIS Layer. The default location is on `[geonode]/geonode/qgis_layer` (layer location) and `[geonode]/geonode/qgis_tiles` (caching). These location needs to be able to be accessed by QGIS Server directly, so give read and write permission for this folder.
To mount this to QGIS Server, we need to use a path convention so that both QGIS Server and GeoNode appears to have seen the same path location. For example, in the default geonode service provided in docker-compose.yml, `[geonode]` directory was mounted to /usr/src/app. That means, we can use the following docker-compose volumes for qgis-server:

```
qgis-server:
    image: kartoza/qgis-server:LTR
    volumes:
      - './[geonode]:/usr/src/app'
      - './[otf-project]:/opt/qgis-server/plugins/otf-project'
    environment:
      - DEBUG=False
      - QGIS_LOG_FILE=/tmp/qgis-server/qgis.log
      - QGIS_SERVER_LOG_FILE=/tmp/qgis-server/qgis-server.log
      # Log level 0 is the lowest (catch all), 5 is the highest (only fatal error)
      - QGIS_DEBUG=5
      - QGIS_SERVER_LOG_LEVEL=5
      - QGIS_PLUGINPATH=/opt/qgis-server/plugins/
      # It is important to include this environment variable
      # QGIS-Server:LTR cgi needs it
      - QGIS_PROJECT_FILE=
    network_mode: "bridge"
    ports:
      # exposing port 80 to 9003 in your local machine
      - '9003:80'
```

### Log file

If needed, you can mount log location too, so it can be viewed directly in your local machine.

```
qgis-server:
    image: kartoza/qgis-server:LTR
    volumes:
      - './[geonode]:/usr/src/app'
      - './[otf-project]:/opt/qgis-server/plugins/otf-project'
      - './[log-location]:/tmp/qgis-server
    environment:
      - DEBUG=False
      - QGIS_LOG_FILE=/tmp/qgis-server/qgis.log
      - QGIS_SERVER_LOG_FILE=/tmp/qgis-server/qgis-server.log
      # Log level 0 is the lowest (catch all), 5 is the highest (only fatal error)
      - QGIS_DEBUG=5
      - QGIS_SERVER_LOG_LEVEL=5
      - QGIS_PLUGINPATH=/opt/qgis-server/plugins/
      # It is important to include this environment variable
      # QGIS-Server:LTR cgi needs it
      - QGIS_PROJECT_FILE=
    network_mode: "bridge"
    ports:
      # exposing port 80 to 9003 in your local machine
      - '9003:80'
```

## GeoNode configuration

We need to comment out 'geonode.geoserver' and use 'geonode.qgis_server' instead in INSTALLED_APPS. Sample configuration can be seen in folder: `geonode/local_settings.py.qgis.sample`

```
import os

try:
    # import geonode settings
    from geonode.settings import *
except ImportError:
    pass

INSTALLED_APPS += ("geonode.qgis_server", )
INSTALLED_APPS = list(INSTALLED_APPS)

# QGIS Server Backend settings

# Delete Geoserver settings

try:
    INSTALLED_APPS.remove("geonode.geoserver")
    MAP_BASELAYERS.remove(LOCAL_GEOSERVER)
    del LOCAL_GEOSERVER
except:
    pass

# Leaflet config
LAYER_PREVIEW_LIBRARY = 'leaflet'
LEAFLET_CONFIG = {
    'TILES': [
        # Map Quest
        ('Map Quest',
         'http://otile4.mqcdn.com/tiles/1.0.0/osm/{z}/{x}/{y}.png',
         'Tiles Courtesy of <a href="http://www.mapquest.com/">MapQuest</a> '
         '&mdash; Map data &copy; '
         '<a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>'),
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
    'SRID': 3857,
    'RESET_VIEW': False
}

# Legacy from Geoserver
OGC_URL_INSIDE = os.environ.get('OGC_URL_INSIDE', SITEURL)
OGC_SERVER = {
    'default': {
        'LOCATION': OGC_URL_INSIDE + 'qgis-server/',
        'PUBLIC_LOCATION': SITEURL + 'qgis-server/'
    }
}

# OGC (WMS/WFS/WCS) Server Settings
tiles_directory = os.path.join(PROJECT_ROOT, "qgis_tiles")
QGIS_SERVER_URL = os.environ.get(
    'QGIS_SERVER_URL', 'http://qgis-server/')
QGIS_SERVER_CONFIG = {
    'tiles_directory': tiles_directory,
    'tile_path': tiles_directory + '/%s/%d/%d/%d.png',
    'legend_path': tiles_directory + '/%s/legend.png',
    'thumbnail_path': tiles_directory + '/%s/thumbnail.png',
    'map_tile_path': os.path.join(
        tiles_directory, '%s', 'map_tiles', '%s', '%s', '%s', '%s.png'),
    'qgis_server_url': QGIS_SERVER_URL,
    'layer_directory': os.path.join(PROJECT_ROOT, "qgis_layer")
}


on_travis = os.environ.get('ON_TRAVIS', False)
SKIP_GEOSERVER_TEST = on_travis
```

At the moment, QGIS Server Backend only supports leaflet layer preview library. Save this configuration as 'local_settings.py' so it gets loaded by GeoNode's settings.py