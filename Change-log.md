Please go to [Archetype Dockerhub](https://hub.docker.com/r/kingsdigitallab/archetype/) page to learn which version you are using and how to upgrade your existing site.

# 2.3.1 - 28 Oct 2019

## New features

* Text Editor panel ratios can be customised from the settings.py file
* Added content attribution and show attributions on preview and text viewer
* Added custom_label to ItemPart

## Bug fixes

* gh-31: hand record page would crash when badly handling utf-8
* Removed hard-coded http(s) prefix from google api
* front-end preview of an image was crashing when it had no item_part linked to it
* Added focus on first input of front-end login form.
* create item part from admin screen would fail due to null IP.custom_label
* Change psycopg2 to psycopg2-binary in requirements
* AC-15: site crashing while using django compressor on django 1.8. due to bug in django caching system
* Fixed bug with the ordering of the images based on the locus

# 2.2.1 - 13 Feb 2018

## New features

The mark-up buttons in the Text Editor can now be customised via local_settings.py. See [[Text Editor (customisations)]] for more details.

## Releases

* released Archetype 2.2.1 on dockerhub (use 'latest' tag or '2.2.1' tag)

