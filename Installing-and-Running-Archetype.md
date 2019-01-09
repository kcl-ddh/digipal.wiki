## Personal instance of Archetype

To try out Archetype or use it for your personal research please install it using Docker:

https://hub.docker.com/r/kingsdigitallab/archetype/

Please make sure you read the important comments storing your data outside the Docker container.

## Shared instance of Archetype

If you want to expose your Archetype site to the public or you want to allow other people to edit the content then the Docker instance won't be enough. You will need an experienced software developer or system administrator to deploy Archetype on a web server for you. Please contact the [Archetype Team](https://archetype.ink/) of [King's Digital Lab](https://www.kdl.kcl.ac.uk/contact-us/) if you need assistance with that.

Although we have deployed many instances of the site for research projects, we don't have complete, detailed or up to date instructions on how to do it. If you have the system admin skills, you can get a long way by installing Archetype with Docker on your machine then stepping inside the container to look at the way it works. All the information you need is in Github, within the /build folder. The architecture is robust but you'll need to review the configuration and installation details to make sure it matches your own production requirements.

To you install Archetype manually, outside docker, you'll need to clone the digipal repository, create your own project configuration and link the digipal folders from within your project folder. You can see a working example of that in the Scriba project repo, check the readme file and the structure of the repo:

https://github.com/kingsdigitallab/archetype-scriba
