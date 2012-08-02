In order to maximizing configurations flexibility, it could be possible to externalize outside the war package the database configuration file.

When launching the application server where geostore is deployed you have only to set the system variable geostore-ovr to your custom path.

For example using tomcat in a multiple istance installation (see RUNNING.txt inside tomcat distribution for more info) you can edit your setenv.sh (or setenv.bat) script that set this variable:

      CATALINA_BASE=/var/tomcat/$INSTANCE_NAME
      GEOSTORE_OVR_FILE=file:$CATALINA_BASE/conf/geostore-ovr.properties
      [other variables]
      JAVA_OPTS="-Dgeostore-ovr=$GEOSTORE_OVR_FILE [other opts]"

In this manner you can specify the configuration file path relative to your own CATALINA_BASE.

NB: If you want to use a file outside the classpath you have to prepend to file path the suffix _file://_

## How Geostore load the file?
Geostore use Spring as CDI framework. The file applicationContext-geostoreDatasource.xml declare the bean that handle the database connection properties.
Through the PropertyOverrideConfigurer Spring inject the values specified in the file into the bean. 

     <bean class="org.springframework.beans.factory.config.PropertyOverrideConfigurer">
        <property name="ignoreResourceNotFound" value="true"/>
        <property name="order" value="5"/>
        <property name="locations">
        <list>
           <value>classpath*:geostore-datasource-ovr.properties</value>
           <value>${geostore-ovr}</value>
        </list>
        </property>
     </bean>


