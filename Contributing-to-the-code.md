# Introduction

Archetype code base is open source. It is written in Python 2 (Django 1.8), Javascript (jQuery), HTML, CSS and XSLT.

The framework is now considered legacy as many parts of the code are 8 year old. 

# Branches

Git branches:
* **develop branch** is the current **development** version. Before being merged into master the branch has to be fully tested. 
* **master branch** is for latest **stable** version of the framework. Small Hotfixes can be done directly in master but they have to carefully tested and the changes must be merged into develop.

**Testing** is currently entirely manual and done by the core Archetype team. All new features should be added to develop branch first, never to master directly. Please always keep _develop_ functional, don't commit something that will break the framework; minor bugs are acceptable.

Since version 2.2.1 our aim is to follow gitflow, with develop, master and releases branches.

https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow

http://www.geekgumbo.com/wp-content/uploads/2011/08/nvie-git-workflow-commands.png
