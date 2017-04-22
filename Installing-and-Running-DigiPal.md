The recommended way to install and run DigiPal on a desktop computer for personal use is with Docker. Note that installing DigiPal this way is for private use only, in the sense that it will only work on your computer and will not be visible to others over the internet. If you wish to set up a public version of DigiPal, or one for a team to use on the Web, then you will need to find a Docker hosting site to set it up for you. In that case please see the instructions at [[Installing DigiPal on a Web Server]].

Note also that these instructions assume that you do not have an old version of Docker Toolbox installed, and that your system is compatible with the latest version of Docker. If you need or prefer to use the old Docker Toolbox then see [[Running DigiPal with Kitematic]].

**Warning**: To create and run a new instance of DigiPal on your computer, you will need to download and install approximately 1 GB of files. Please ensure that you have enough hard disk space, as well as a good internet connection.

## Installing and Setting Up DigiPal for the first time

The procedure to install and set up DigiPal takes a bit of time but should only need to be done once.

1. Download and install [Docker for Mac](https://docs.docker.com/docker-for-mac/), [Docker for Windows](https://docs.docker.com/docker-for-windows/) or [Docker for Linux](https://docs.docker.com/engine/installation/linux/).
1. Run Docker. This will start the Docker Virtual Machine which can take a while, depending on your machine. Be patient.
1. Open a command line on your computer. On the Mac, run 'Terminal'; on the PC it's 'cmd'
1. In the terminal that appears, type the following line **exactly** (the best is to copy and paste it), then hit Return:
  `docker run -d -t -i -p 8080:8080 -p 8081:8081 -p 2222:22 gnoelddh/digipal`
  The system will automatically start downloading the DigiPal framework. You will see a lot of strange messages on the screen; don't worry about what they mean. This step may take some time, however, as it is downloading approximately 1GB of data. Be patient!

You should now have a functioning and running version of the DigiPal instance, which you should be able to see by pointing your browser to `http://localhost:8080`. However, depending on your system and which version of Docker you run, it may be that this URL does not work. In that case, you will have to run Kitematic (see below) and go to the page from there. If this happens then you will probably also have a problem where the images do not appear properly, in which case you will need to follow the instructions in [[Fixing Broken Images in Docker]].

## Running, Starting and Stopping DigiPal

### Running, Starting and Stopping DigiPal from Kitematic (Windows or Mac)

Once you have successfully installed DigiPal then the easiest way to start, stop or restart it do the following:

1. Run Docker if necessary. If you can see the Docker icon (a whale with boxes on it) then Docker is already running.
1. From the Docker icon, launch Kitematic
1. In the left-hand bar of the Kitematic interface, you should see a heading 'Container', with one entry. Click on that. (If you have more than one then select the one with 'digipal' written faintly beneath it.) 
1. You will then see a 'Start' or 'Stop' button (depending on whether DigiPal is already running or not) and a 'Reset' button. You can use these to start and stop the website as you wish.

By default, Docker will start automatically whenever you restart your computer, but you can change this from 'Preferences' in the Docker menu.

### Running, Starting and Stopping DigiPal from the Command Line (Windows, Mac or Linux)
As an alternative to Kitematic, you can also start and stop Docker from the command line. First, you need to find out the name of the container by running `docker -ps -a` in the terminal or command line to get the name of all containers; make note of the name of your container. Then you can simply use `docker start [container]` and `docker stop [container]` to start and stop.

## Running Multiple Instances of DigiPal

If you wish then you can run more than one separate instance of DigiPal on your computer, perhaps for different projects or to experiment with different things. Assuming that you already have DigiPal running on your computer, you can repeat the procedure given above under 'Setting up and Installing DigiPal', starting from Step 2, and if necessary then 'Fixing the Image Server' as well. This will create new containers which you can start and stop using Kitematic as described above.

## What Next?

In order to start adding new content, you will need to log in to [[The Admin Interface]]. To do this, the login and password are `admin` and `admin`. **You must change these immediately to something more secure** (for which see further [[Changing or Resetting Passwords]]). You can then start to add new content, for which see [[Adding Items (Manuscripts)]], [[Adding Images]], and so on.

_Advanced_: If you want to do more advanced changes to the framework then you can access the server by clicking on the Exec icon in Kitematic. This will then give you access to the Django framework where you can edit the python code directly. If you expect to do this often then you will probably want to change the default shell (from sh); to do this, with your container running, in Kitematic go to the 'Settings' tab, then the 'General' tab, where you can add a new environment variable (e.g. with a key of 'SHELL' and a value of '/bin/bash'). See further [Adding Environment Variables](https://docs.docker.com/kitematic/userguide/#adding-environment-variables) in the Kitematic User Guide.