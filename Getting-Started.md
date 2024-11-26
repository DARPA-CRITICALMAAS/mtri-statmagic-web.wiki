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

## Integrating React/Vite development

### Create a mamba environment with NodeJS
```
mamba create --name react-venv nodejs
mamba activate react-venv
```
### Install the NodeJS dependencies
```
cd mtri-statmagic-web
npm install
```

### Install the `django-vite` python package
```
pip install django_vite
```

### To run the Vite development server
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

### To build the React static files and have them served by Django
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




