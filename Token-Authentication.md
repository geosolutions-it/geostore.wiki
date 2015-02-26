# Token based authentication filters

GeoStore supports authentication using a token specified with each request, through a specific header.

This is enabled by default with the following behaviour:
 * the token is fetched from the **Authorization** HTTP Header
 * the token is checked only if the header has a particular prefix, **Bearer**, for compatibility with [OAuth 2.0](https://tools.ietf.org/html/rfc6750)

Both the header name and prefix can be configured through bean properties (in the _geostore-spring-security.xml_ file).

```xml
<bean class="it.geosolutions.geostore.services.rest.security.UserAttributeTokenAuthenticationFilter"
        id="authenticationTokenProcessingFilter">
    <property name="tokenHeader" value="Authorization"/>
    <property name="tokenPrefix" value="Bearer "/>
</bean>
```

Currently, two different implementation for token validation exist:
 * user attribute based (enabled by default)
 * external web service based

It is possible to enable one of the two (or another custom filter) changing the default bean definition. In the standard _geostore-spring-security.xml_ an example of both standard filters configuration can be found.

An internal cache is used to allow fast token validity check. The cache can be configured specifying:
 * the maximum # of entries
 * the entry expiration time (in seconds)

```xml
<bean class="it.geosolutions.geostore.services.rest.security.UserAttributeTokenAuthenticationFilter"
        id="authenticationTokenProcessingFilter">
    <property name="cacheSize" value="1000"/>
    <property name="cacheExpiration" value="60"/>
</bean>
```