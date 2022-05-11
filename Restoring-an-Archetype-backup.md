# How do I restore an Archetype backup?

This document explains how to restore restore the backup of an Archetype instance.
The file is usually named archetype.tar.gz and contains all the database content
the image files, the configuration and customisations of your Archetype instance.
The software itself is hosted on Dockerhub and can be downloaded and run on
your machine using Docker.

## 1. Save your backup on a separate disk

**Before** restoring your backup, it is **strongly recommended** to save a copy to a separate
disk (USB key or external hard drive). This will save space on your computer and reduce 
the risk of an accidental removal.

## 2. Unzip the backup file in an empty folder

Create a new folder and unzip the file there. 
You should be able to do that from a file manager.
Otherwise you can also use the following commands in a terminal:

```bash
mkdir archetype
cd archetype
# now copy your archetype.tar.gz in the archetype folder
gunzip archetype.tar.gz
```

## 3. Install Docker Desktop

Please refer to [the Docker Desktop documentation](https://docs.docker.com/get-docker/) 
for instructions on how to download, install and start Docker.

## 4. Install Archetype

Start a terminal session in your archetype folder and run the following command:

`docker stop archetype; docker run --name archetype -v  ~/src/prj/archdock/content/mparispal/tst:/home/digipal/digipal_project:cached -p 9080:80 kingsdigitallab/archetype:latest`

The first time you run this command, it may take several minutes before the site is launched. This is because the content is unpacked, the database restored and the search re-indexed. Please be patient as some of these steps can appear to move very slowly.

If all goes well you should eventually see the following output at the end:
```
==================
WEBSITE IS RUNNING
==================
```

## 5. Visit your Archetype web site

Point your browser to the following address [http://localhost:9080/](http://localhost:9080/) and the home page should appear.

## 6. Create a new superuser

In many cases you'll want to log into Archetype (see the link in the footer) to edit or view all your content. 
If you already have a user and remember the password you can skip this step. 
Otherwise you'll need to create a new superuser (i.e. a user that has full permission to the content and admin interface).

Open a new terminal session and type the following command:

`docker exec -ti archetype python manage.py createsuperuser`

Then fill in the form.
```bash
Username (leave blank to use 'root'): jsmith    
Email address: 
Password: 
Password (again): 
Superuser created successfully.
```

You can now log in using that user and password.

## 7. Stop your web site

To stop the Archetype, you can use Docker Desktop interface 
or use the following command from the terminal:

`docker stop archetype`

## 8. Restart Archetype

Use Docker Desktop to restart Archetype, 
or use the following command from the terminal:

`docker start archetype`
