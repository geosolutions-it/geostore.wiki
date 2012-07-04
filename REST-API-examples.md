In this section you find some examples about the use of REST APIs. **To run the follow commands you need [cURL](http://curl.haxx.se/download.html).**

USER ADD
--------------------
```
curl -u admin:admin -XPOST -H 'Content-type: text/xml' -d '<User><name>username</name><newPassword>password</newPassword><role>USER</role></User>' 'http://localhost:9191/geostore/rest/users'
```

USER MOD
--------------------
```
curl -u geosolutions:geosolutions -XPUT -H 'Content-type: text/xml' -d '<User><name>username</name><newPassword>password</newPassword><role>USER</role></User>' 'http://192.168.1.130:9191/geostore/rest/users/usr/{ID}'
```
USER ADD (ATTRIBUTES)
--------------------
```
curl -u geostore:geostore -XPUT -H 'Content-type: text/xml' -d '<User><attribute><name>attr3</name><value>value updated</value></attribute><attribute><name>attr4</name><value>98765</value></attribute><name>username</name><newPassword>password</newPassword><role>USER</role></User>' http://192.168.1.130:9191/geostore/rest/users/user/155
```

USER DEL
--------------------
To delete the user ‘name_of_user’ (where id == 65).
```
curl -u admin:admin -XDELETE 'http://localhost:8383/geostore/rest/users/user/65'
```

RESOURCES ADD
--------------------
```
curl -XPOST -H 'Content-type: text/xml' -d '<Resource><description></description><metadata></metadata><name>name</name><category><name>MAP</name></category><store><data><![CDATA[ {BLOB} ]]></data></store></Resource>' http://192.168.1.130:9191/geostore/rest/resources
```

RESOURCES ADD (ATTRIBUTES)
--------------------
```
curl -u admin:admin -XPOST -H 'Content-type: text/xml' -d '<Resource><Attributes><attribute><name>attr1</name><type>DATE</type><value>2011-09-19 16:28:27.551</value></attribute><attribute><name>attr2</name><type>NUMBER</type><value>231424.0</value></attribute><attribute><name>attr3</name><type>STRING</type><value>text</value></attribute></Attributes><description>description</description><metadata>variuos metadata</metadata><name>resource</name><category><name>SLD</name></category><store><data>kiji</data></store></Resource>' http://192.168.1.130:9191/geostore/rest/resources     
```

CATEGORY DEL
--------------------
```
curl -u admin:admin -XDELETE http://192.168.1.130:9191/geostore/rest/categories/category/{id}
```

CATEGORY ADD
--------------------
```
curl -u geostore:geostore -XPOST -H 'Content-type: text/xml' -d '<Category><name>SLD</name></Category>' http://192.168.1.130:9191/geostore/rest/categories
```

see:

* src: src/server/modules/rest/impl/src/main/resources
* src: master@src/server/modules/rest/impl/src/main/resources
* src: src/server/modules/rest/api/src/main/java/it/geosolutions/geostore/services/rest
