# Token based authentication filters

GeoStore supports authentication using a token specified with each request, through a specific header.

This is enabled by default with the following behaviour:
 * the token is fetched from the **Authorization** HTTP Header
 * the token is checked only if the header has a particular prefix, **Bearer**, for compatibility with [OAuth 2.0](https://tools.ietf.org/html/rfc6750)

Both the header name and prefix can be configured through bean properties.

```xml
<bean class="it.geosolutions.geostore.services.rest.security.UserAttributeTokenAuthenticationFilter"
        id="authenticationTokenProcessingFilter">
    <property name="tokenHeader" value="Authorization"/>
    <property name="tokenPrefix" value="Bearer "/>
</bean>
```
