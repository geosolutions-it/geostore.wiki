Authenticating using an LDAP repository requires:
 * adding a specific authentication-provider in the authentication-manager section of the geostore-spring-security file:

```xml
<security:authentication-manager>
    <security:authentication-provider ref='geostoreLdapProvider' />
</security:authentication-manager>
```

 * properly configure the provider (with appropriate Authenticator and AuthoritiesPopulator):

```xml
<bean id="geostoreLdapProvider"
    class="it.geosolutions.geostore.services.rest.security.UserLdapAuthenticationProvider">
    <constructor-arg>
        <bean
            class="org.springframework.security.ldap.authentication.BindAuthenticator">
            ...
        </bean>
    </constructor-arg>
    <constructor-arg>
        <bean
            class="it.geosolutions.geostore.services.rest.security.GeoStoreLdapAuthoritiesPopulator">
            ...
        </bean>
    </constructor-arg>
    ...
</bean>
```