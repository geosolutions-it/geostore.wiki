In order to maximize configuration flexibility, it should be possible to use configuration files (e.g.: property files for DB configuration) located outside the .war package.

In GeoStore, you can define an externalized override file by setting the `geostore-ovr` system variable pointing to your file.

An *override file* is a property file where you can override the properties of the Spring beans declared inside the applicationContext file. See also the [Spring javadoc documentation](http://static.springsource.org/spring/docs/3.1.x/javadoc-api/org/springframework/beans/factory/config/PropertyOverrideConfigurer.html).

For instance, when using tomcat in a multiple instance installation (see RUNNING.txt inside tomcat distribution for more info), you can set the `geostore-ovr` variable in your `setenv.sh` (or `setenv.bat`):

      CATALINA_BASE=/var/tomcat/$INSTANCE_NAME
      GEOSTORE_OVR_FILE=file://$CATALINA_BASE/conf/geostore-ovr.properties
      [other variables]
      JAVA_OPTS="-Dgeostore-ovr=$GEOSTORE_OVR_FILE [other opts]"

In this manner you can specify the configuration file path relative to your own CATALINA_BASE.

Make sure your path starts with `file:/` , otherwise the file will be only searched within the classpath. 

## Making the externalization work in Geostore

GeoStore uses Spring as IoC framework.  
The file `applicationContext-geostoreDatasource.xml` declares the bean that handles the database connection properties.
Using the PropertyOverrideConfigurer Spring injects the values specified in the file into the bean. 

     <bean class="org.springframework.beans.factory.config.PropertyOverrideConfigurer">
        <property name="ignoreResourceNotFound" value="true"/>
        <property name="order" value="5"/>
        <property name="locations">
        <list>
           <value>classpath*:geostore-datasource-ovr.properties</value>
           <value>classpath*:${ovrdir}/geostore-datasource-ovr.properties</value>
           <value>${geostore-ovr}</value>
        </list>
        </property>
     </bean>

The above snippet tells Spring to load two files:
* `classpath*:geostore-datasource-ovr.properties` :   We use this one as an internal customization override file.
* `classpath*:${ovrdir}/geostore-datasource-ovr.properties` :   We use this one as a PostgreSQL or Oracle internal customization override file specifying the _ovrdir_ property during the build phase.
* `${geostore-ovr}`: this file is defined using a token. If the java property with the same name is defined, it will be used (this is the case where an externalization is wanted). Anyway, if no such property is defined, Spring will throw an exception. 

In order to make the above configuration work even if no `geostore-ovr` property is defined externally, we have to define a dummy default value for it inside GeoStore.

In the same applicationContext file we're defining the PropertyOverrideConfigurer, we'll also define a PropertyPlaceholderConfigurer:

     <bean class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
        <property name="ignoreResourceNotFound" value="false"/>
        <property name="order" value="0"/>
        <property name="locations">
            <list>
                <value>classpath:geostore-datasource.dummy.properties</value>
                ...YOUR OTHER FILES...
            </list>
        </property>
     </bean>

We'll need to create a file `geostore-datasource.dummy.properties` having these lines:

     # This property file is only needed to init the geostore-ovr prop to a dummy value
     geostore-ovr=dummy-ovr
     ovrdir=dummy_ovrdir
