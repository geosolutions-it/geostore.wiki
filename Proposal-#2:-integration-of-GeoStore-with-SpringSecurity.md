Most of our Geo-components, GeoServer, GeoFence, OpenSDI and others, rely on Spring Security as a security infrastructure, by using or implementing Authentication Providers allowing us to connect to external AA systems, like LDAP and CAS.

GeoStore is developed with Apache CXF, using JAX-RS and JAXB for the RESTfull services implementation. The issue with this frameworks is that is very difficult, and sometimes impossible, to integrate them with Spring Security (also known as ACEGI).

## Proposal
We propose to:
 * refactor the GeoStore REST modules using the framework https://jersey.java.net/
 * refactor the AA infrastructure using Spring Security

## Roadmap
The first main milestone is to refactor the RESTfull infrastructure using Jersey. We don't need to touch the logic, we only need to tweak the dependencies, change the annotations and the beans declarations on WEB.XML and applicationContext.xml and make sure the output is backward compatible.

Once we have the GeoStore REST-Jeresy implementation, the Spring Security integration comes for free.
The basic AA shipped with the default GeoStore implementation must be revised a bit, since we need to configure a Spring Auth Provider for that, but this is also a minor improvement.

## Related Issues
_Created from [issue #49](https://github.com/geosolutions-it/geostore/issues/49) and [issue #50](https://github.com/geosolutions-it/geostore/issues/50)_

