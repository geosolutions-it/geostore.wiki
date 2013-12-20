The use case of this proposal is the integration of GeoStore in an external security infrastructure, where users are managed externally and cannot be controlled directly.
In these use case often is a requirement that new users are automatically recognized by the system with basic permissions (something more of an anymous user, we can call it a registered and named user).
It is also desiderable that users could be recognized by other means than the default HTTP basic authentication.

## Proposal
We propose to:
 * add new configuration options to enable users auto-create (with or without password), with given attributes/permissions
 * allow user recognition by external, configurable headers (other than the HTTP basic authentication Authorization header) or environment variables, set by the external security infrastructure.

An example of application is the integration of GeoStore into a Shibboleth controlled security infrastructure. Shibboleth adds headers or environment variables to each GeoStore request, that should be used to recognize users and allow them access to the system.

## Roadmap
Both features have been implemented in a [specific branch](https://github.com/mbarto/geostore/tree/shibboleth_auth) for the Destination project.
If there is interest in the proposal we can generalize it a bit and merge it on the master branch.

## Related Issues
_Created from [issue #43](https://github.com/geosolutions-it/geostore/issues/43) and [issue #44](https://github.com/geosolutions-it/geostore/issues/44)_