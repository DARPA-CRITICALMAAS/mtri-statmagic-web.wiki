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







