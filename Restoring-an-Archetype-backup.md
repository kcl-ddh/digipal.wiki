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

## 4. Start Archetype

Start a terminal session in your archetype folder and run the following command:

`TODO`


