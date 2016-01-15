**GeoStore** is an open source Java enterprise application for storing, searching and retrieving data on the fly.

GeoStore performs authentication internally (auth framework shall be pluggable), and internal authorization rules grant permissions on single Resources or whole Categories.

A comprehensive [REST API](wiki/REST-API) allows an easy handling of internal resources, so that client side applications can easily query the store, while remote server side application can integrate with GeoStore using the GeoStoreClient, an utility java class that hides the REST communications complexities.

You can [download](http://maven.geo-solutions.it/it/geosolutions/geostore/geostore-webapp/1.3/geostore-webapp-1.3.war) latest geostore release (GeoStore 1.3) and quick deploy it in your servlet container.

### Continuous Integration and Nightly Builds

Continuous Integration via Jenkins is runnig for the Master branch (1.3.x) [here](http://geoserver.geo-solutions.it/jenkins/view/GeoStore/). Nightly Builds for the same branch can be downloaded [here](http://geoserver.geo-solutions.it/geostore/).

Documentation 
-------------
For more information check the [GeoStore documentation page](https://github.com/geosolutions-it/geostore/wiki/Documentation-index).

License
------------
**GeoStore** core modules are free and Open Source software, released under the [GPL v3](http://www.gnu.org/licenses/gpl.html) license.

Proposing new features or extensive enhancements
------------------------------------------------
It is important that extensive enhancements or new features go through a proposal process before pushing them to the repository. In [this page](https://github.com/geosolutions-it/geostore/wiki/Change-Proposal-Process) we have formalized this process.

* [go to Proposal page](https://github.com/geosolutions-it/geostore/wiki/Proposals)