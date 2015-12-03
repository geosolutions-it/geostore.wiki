The goal of this proposal is to add auditing capabilities to GeoStore. The terms auditing, monitoring and logging are often used interchangeably but they have different goals:

* auditing: allow us to understand how the external world interact with our application;
* monitoring: give us information related to the internal execution of our application;
* logging: produces very widespread information that can be very detailed about the whole execution;

That say, if we want to know which is the user that spends more time on a certain map, we will look a the auditing information. If we want to track some performance issue, we will look at the monitoring information. If I want to understand a crash or an unexpected behavior, we will look at the logging information.

In a typical system, auditing information is produced intercepting externals requests to the system. The auditing information is composed of the information contained in the request itself and the information produced during is execution, for example the result code for an HTTP request is only available after the request execution.

Auditing information is typically consumed by third-party applications that will produces reports or provide a user friendly visualization of the data. Keeping this in mind it can be useful to have a customizable output format.

It is crucial that the auditing capabilities should not have an impact on the application performance. Furthermore, it should be possible to enable or disable the auditing capabilities during runtime. 

## Proposal
We propose to:

* intercept the requests to the REST endpoints and produce auditing information using the request data and available execution data;
* implement a non blocking file output strategy, i.e. the auditing module will not block on heavy load;
* implement a customizable output format based on templating;
* fine-grained configuration that will allow the activation or deactivation of auditing capabilities per REST endpoint;

External dependencies:

* [Apache Common IO](https://commons.apache.org/proper/commons-io/)
* [Apache FreeMarker](http://freemarker.incubator.apache.org/)

The [auditing module of GeoServer](http://docs.geoserver.org/stable/en/user/extensions/monitoring/audit.html) can be viewed as an example.

## Roadmap
## Related Issues
https://github.com/geosolutions-it/geostore/issues/128
## Related Pull Requests
