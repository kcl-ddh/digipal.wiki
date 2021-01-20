Docker is now the recommended way to install the DigiPal framework on your machine, and documentation for this is available on the [DigiPal Docker page](https://registry.hub.docker.com/u/gnoelddh/digipal/) and [[Running DigiPal with Kitematic]]. However, if you are an advanced user and wish to set up DigiPal as a production site then **the following, obsolete notes** written for legacy version 1.0 may contain some helpful information. **For more up to date information please consult the content of the /build folder in github and see how the Docker instance works**.

## Installation tips

We can give no official support for installation. However, here are some pointers to solving problems that people have had in the past, particularly when simply following the Docker build as these steps are not obvious from the Docker file alone.

### Database connection error

Ensure that the PostgreSQL server has the correct database and user: you will probably need to create the database and user and set permissions manually. This is sometimes also the case even when installing from the Docker build. Instructions for PostgreSQL are included under 'Database' below. Be sure that the details of the account match those of your local_settings.py. Of course this needs to be done before running `python manage.py migrate` and the following steps.

### Nginx startup error

If you are installing from scratch, be aware that nginx normally starts automatically after installation. This means that the Archetype `startup.sh` script will fail since port 80 is already occupied. Be sure then that nginx is stopped before running the startup script. (Information on stopping, starting and restarting nginx can be found, for instance, [here](https://phoenixnap.com/kb/nginx-start-stop-restart)).

### Image server connection errors

If you cannot see any images at all, be sure that you have set the correct image server path in local_settings.py. By default this will normally be localhost which is correct if you are running a local installation, but of course it will normally need to be changed for a full instance.

***

# DEPRECATED instructions

### Download DigiPal
Using GIT:You need to have git installed. On a Ubuntu/Debian system, you can do that by running the following command in your terminal:

```
sudo apt-get install git
```
For all the other versions, you can find them at the address <http://git-scm.com/downloads>.
 

The recommended way to download Digipal is to run this the following commands in your terminal: 


```
git clone https://github.com/kcl-ddh/digipal
```
Unless you are a software developer who wants to contribute to DigiPal code base you'll need to switch to the latest stable version:


```
git checkout v1.0
```
Where v1.0 is the version you want to install. For newer versions please regularly consult the [DigiPal releases page](https://github.com/kcl-ddh/digipal/releases).

Alternatively, you can download the project ZIP folder at <https://github.com/kcl-ddh/digipal/archive/master.zip>.

### Installing Requirements
A basic requirement to install DigiPal is having [Python](https://www.python.org/) 2.6+ installed (we don't support Python 3).

Using PIP: Before installing the requirements, please make sure you have the following packages already installed:

* python-dev
* postgresql-9.3
* postgresql-server-dev-9.3
* libmysqlclient-dev
* ImageMagick

After that, run in the terminal the following command:

```
pip install -r requirements.txt
```
To see or manually install all the requirements, consult the requirements.txt file provided in the _doc_ folder.

### 

### Database
**In order to run the DigiPal Database we used a [PostgreSQL](http://www.postgresql.org/) database server. Therefore, we recommend you to use PostgreSQL as well since we cannot ensure that the database will work on other database management systems.**

First you'll need to create an empty database, a database user and grant that user permissions on that database. You can do that with the [PgAdmin](http://www.pgadmin.org/) user interface or from the command line. Either way you'll need sufficient privilege on the database system to carry out those operations. If you've installed PosgreSQL yourself then you can use the 'posgres' user and the its password to access the database shell:

```
psql -U postgres
create database YOUR_DATABASE_NAME;
create user A_USER_NAME with password 'A_PASSWORD';
grant all privileges on database YOUR_DATABASE_NAME to A_USER_NAME;
\q
```
Set up the database in your local_settings.py file and fill the DATABASES object with your settings:


```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'YOUR_DATABASE_NAME',
        'USER': 'A_USER_NAME',
        'PASSWORD': 'A_PASSWORD',
        'HOST': 'localhost',
        'PORT': '',
    }
 }
```
After that, run in your terminal the following commands:


```
python manage.py syncdb
python manage.py migrate 
python manage.py collectstatic --noinput
```

## Running DigiPal
By using the system terminal, go to your DigiPal root folder, and then run:


```
python manage.py runserver
```
Run you browser at the address <http://localhost:8000>

This is enough to get you started, but you should then then set this up with a proper production-level web server according to your local setup.

_Giancarlo Buomprisco_