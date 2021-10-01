# Context

Archetype is now legacy framework which is no longer maintained by their authors at King's College London. It was designed to run natively on a Linux web server. This is the deployment model of all the instances created for the research projects that have funded the development of Archetype. 

This model, also called '**native**', uses a now deprecated software stack and lacks deployment documentation. It is possible for an engineer to deploy the code base hosted in this repository and run it on a legacy OS (e.g. Ubuntu 18) but this is not recommended, for obvious security reasons, and will require a lot of patience to configure it properly.

The alternative model is designed to run as a personal research instance on **Docker**. It is simpler to deploy on a personal computer because the entire legacy software stack is packaged & pre-configured into a single file that can be downloaded from Dockerhub. However the same warning applies about the security issues if such Docker instance is made public.

The docker version of Archetype is unconventional in the sense that it is made of a single image (and thus container) running all the services in the stack. This is a bad practice. It was designed that way for various reasons: convenience for the end users (less moving parts), lack of support for composition at the time this was done, ability to preserve a full application in a single, stand-alone, file.

A script is provided in the /build folder to create a zip from a Docker or Native instance. The zip file will contain all the project data & customisations and can be re-injected into a Docker instance and possibly a native instance.

# Quick guide

## Launching a new Docker instance

## Packaging your project content

## Restoring your package into a Docker instance

