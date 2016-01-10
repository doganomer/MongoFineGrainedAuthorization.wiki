### Database Proxy
> Database Proxy is based on the MongoDb database wire protocol. It can process the MongoDb requests, communicate with MongoDb and return a MongoDb like response to the application. [Code](https://github.com/doganomer/MongoFineGrainedAuthorization/tree/master/MongoDatabaseProxy)

### Policy Decision Point (PDP)
> Policy Decision Point (PDP), Policy Administration Point (PAP) and Policy Information Point (PIP) are standard components of an XACML and Attribute Based Access Control (ABAC) systems. For more details, see [Wikipedia Page](https://en.wikipedia.org/wiki/XACML), [OASIS Brief Introduction](https://www.oasis-open.org/committees/download.php/2713/Brief_Introduction_to_XACML.html) and [the standard](http://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html).

For augmenting PDP rules, attributes and values are extracted by [Attribute Finder extension which is plugged to WSO2 Middleware](https://github.com/doganomer/MongoFineGrainedAuthorization/tree/master/AttributeFinder)
