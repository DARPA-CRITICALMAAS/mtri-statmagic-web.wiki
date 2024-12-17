# Initial setup

Set your project paths:

```
project_dir=/usr/local/project
pythonenv=/usr/local/pythonenv/mtri-statmagic-web-env
```

## Clone repo

```
cd $project_dir
git clone git@github.com:DARPA-CRITICALMAAS/mtri-statmagic-web.git
```


## Set up virtual environment

```
python3 -m venv $pythonenv
source $pythonenv/bin/activate
pip install -r $project_dir/mtri-statmagic-web/requirements.txt
```

## Set up bash file to run the server locally
Create a file in the project directory called **runserver_8013.sh** with this content (replace project and python env directories as needed):

```
#/bin/bash

export CDR_SCHEMAS_DIRECTORY=[insert local path to cdr_schemas repo]
export CDR_API_TOKEN=[insert MTRI's CDR API token here]
/usr/local/pythonenv/mtri-statmagic-web-env/bin/python /usr/local/project/mtri-statmagic-web/manage.py runserver 8013
```

Give that file execute permissions:

`chmod a+x ./runserver_8013.sh`

## Running the app

Start the app locally:

`./runserver_8013.sh`

You can now view the site in your browser at:

`http://localhost:8013/`

# Integrating React/Vite development

## Create a mamba environment with NodeJS
```
mamba create --name react-venv nodejs
mamba activate react-venv
```
## Install the NodeJS dependencies
```
cd mtri-statmagic-web
npm install
```

## Install the `django-vite` python package
```
pip install django_vite
```

## To run the Vite development server
Ensure the following block in `mtri-statmagic-web/statmagic/settings.py` is set to `True`
```python
# Vite configuration
DJANGO_VITE = {
    "default": {
        "dev_mode": True,
    }
}
```
This will enable the Django template tags that connect to and read from the Vite dev server.  

From a terminal where you have activated the `react-venv` mamba environment:
```
cd mtri-statmagic-web
npm run dev
```
This will start the Vite development server and serve scripts specified in your template.

## To build the React static files and have them served by Django
From a terminal where you have activated the `react-venv` mamba environment:
```
cd mtri-statmagic-web
npm run build
```
This will run a build step that bundles and minifies the React files and move them to the
`/usr/local/project/mtri-statmagic-web/static/react/dist` directory.  

From a terminal where you have activated the `mtri-statmagic-web-env` environment:
```
cd mtri-statmagic-web
export DJANGO_USER_STATMAGIC_PGPASS=gimme_gimme_gallium; python manage.py collectstatic
```

Finally, edit the following block in `mtri-statmagic-web/statmagic/settings.py` to disable
`dev_mode` for the `django-vite` plugin.
```python
# Vite configuration
DJANGO_VITE = {
    "default": {
        "dev_mode": False,
    }
}
```
At this point, you can run the webserver using `./runserver_8013.sh` and have Django serve
all the assets, instead of starting the Vite development server.

# PostgreSQL database setup

```
export PG_SUPERUSER=???
export PG_PORT=[database port; default is 5432]
export PG_DJANGO_USER_PASS=[should correspond to ./staffing/settings.py DATABASES['default']['PASSWORD']]
```

`sudo apt install postgresql postgis`

* update `/etc/postgresql/[version]/main/pg_hba.conf`
    * allow access from whatever server is hosting the web app, e.g. add a line like these that give access to MTRI servers:

```
     host	all		all		35.63.67.0/24		md5 # allow MTRI servers
     host	all		all		35.63.66.0/24		md5 # allow MTRI servers
```

* edit `/etc/postgresql/[version]/main/postgresq.conf`
    * listen addresses to *
    * increased shared memory to 4GB
    * change `data_directory` here if needed
        * owner of data directory needs to be `postgres.postgres`
        
* add PostgeSQL *superuser* [command line]:
```
    sudo -i
    su postgres
    createuser -s $PG_SUPERUSER -P
```

* start interactive PostGreSQL session:
```psql -U $PG_SUPERUSER -d postgres -p $PG_PORT```

* add statmagic django role:
```
psql -U $PG_SUPERUSER -d postgres -p $PG_PORT -c "CREATE ROLE django_user_statmagic LOGIN PASSWORD '$PG_DJANGO_USER_PASS'  NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;
```

* create empty database w/ postgis extension:
```
psql -U $PG_SUPERUSER -d postgres -p $PG_PORT -c "GRANT ALL ON DATABASE statmagic TO django_user_statmagic;"
psql -U $PG_SUPERUSER -d statmagic -p $PG_PORT -c "CREATE EXTENSION postgis;"
```

* if needed, dump/restore database:
    * [on per510c]
```
pg_dump -h per510c -p 5433 -U $PG_SUPERUSER -W statmagic | gzip -c > /home/mgbillmi/statmagic_20241124.dump.out.gz
```
    * [on new database server]
```
gunzip statmagic_20241124.dump.out.gz
psql -U $PG_SUPERUSER statmagic < statmagic_20241124.dump.out
```


# Tile server setup

## Install MapServer and required apache libs
```
sudo apt install apache2 mapserver-bin libapache2-mod-fcgid
sudo a2enmod cgi
sudo ln -s /usr/bin/mapserv /usr/lib/cgi-bin/mapserv
```
## Update apache config
```
sudo emacs /etc/apache2/sites-enabled/000-default.conf
```
Add section:
```
ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
<Directory "/usr/lib/cgi-bin">
    Header always set Access-Control-Allow-Origin "*"
    Header always set Access-Control-Allow-Headers "x-requested-with, Content-Type, origin, authorization, accept, client-security-token"
    AllowOverride None
    Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
    Require all granted
</Directory>
```

## Set up mapfile and log directories
```
sudo mkdir /var/ww/mapfiles

sudo mkdir /var/log/mapserver
sudo chown www-data.www-data /var/log/mapserver

sudo chown www-data /var/log/mapserver
sudo service apache2 restart
```

# Beak server setup

(`mtri-statmagic-web` and `[cdr_schemas](https://github.com/DARPA-CRITICALMAAS/cdr_schemas/tree/main)` repos have to be installed on same system)

## Clone repo
```
cd $project_dir
git clone git@github.com:DARPA-CRITICALMAAS/beak-ta3.git
```

## Setup virtual env
See [Setting up a local conda environment](https://github.com/DARPA-CRITICALMAAS/beak-ta3/tree/main?tab=readme-ov-file#setting-up-a-local-conda-environment).

Additional dependencies:
```
pip install ngrok unicorn optuna fastapi somoclu gdal
pip install GDAL==$(gdal-config --version | awk -F'[.]' '{print $1"."$2}') --global-option=build_ext --global-option="-I/usr/include/gdal/"
```

## Create *ngrok* auth token
* Go to [ngrok.com](https://ngrok.com/), log in or sign up.
* On the left, go to *Your Authtoken*, copy the token, and insert into the `export` line below vvv


## Run the listener server
```
export SYSTEM_NAME=beak_via_mtri_usgs_a
export DATALAYER_CACHE_DIR=/home/mgbillmi/PROCESSING/beak_datalayer_cache/
export NGROK_AUTHTOKEN=[NGROK AUTH TOKEN]
export CDR_API_TOKEN=[CDR API TOKEN]
[path to virtual env]/bin/python /usr/local/project/mtri-statmagic-web/cdr/subscriber_server.py &
```

* To disconnect from the terminal session without losing the listener job, type `Ctrl-D`. If the session is lost due to loss of internet connectivity, the job will stop.


