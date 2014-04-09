##Resource-based authorization overview##
The GeoStore Authorization system is focused on the grants that an user has on every single resource.
This means that if an user has write and read grants on a resource it can read, update and delete every single attribute or the resource's stored data.

No more fine authorization is possible, in order to allow the user to have a partial access to a resource, nor a less fine authorization, in order to allow the user to have a full access/full deny to all resources that belong to a category.

##Resource ownership and Group membership##
All the authenticated users are able to create new resources. The Resource creator is the **Resource Owner** and it will have read and write grants on that resource. This behavior is static and the resource ownership is not editable.

By default all non-owner users (except the admin) won't be able to access, both in read and write mode, to a new resource. To allow it the admin, or the owner when creating the resource, must assign a security rule that sets grants for a **Usersgroup**. Of course the non-owner user should belong to that Usergroup in order to access to that resource.

Let's going to see some examples: We have 4 geostore users the **admin**, the **userOwner** and other 2 users **user1** and **user2**.

###Example1###

**userOwner** creates *resource1*

**userOwner** has W/R grants on *resource1*, **user1** has no grants on *resource1*, **user2** has no grants on *resource1*, *Admin* has W/R grants on *resource1*,








