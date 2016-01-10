Welcome to the MongoFineGrainedAuthorization wiki!

The proposed system takes the privilege control out of the application by running as a proxy between the application and the database. In addition, it uses ABAC mechanism by utilizing the XACML. With the proposed system, the main use case scenario would be as follows:

> 1 User invokes an action which would result in a database access.

> 2 Application in use processes the request and sends a request to the database management system. Application does not check the privileges of the user.

> 3 Database proxy intercepts this request and asks the Policy Decision Point component (PDP) whether the user is authorized for the requested action.

> 4 PDP processes the request against the policies defined in the system and returns the decision to the proxy.

> 5 Database proxy modifies the request and adds some filtering criteria based on the decision received from the PDP. (If the decision is to completely reject the request, the proxy would return an “unauthorized” response to the application. This case is not depicted in this flow.)

> 6 The database management system performs required actions with the modified query and returns the result.

> 7 Database proxy takes the results from the database and passes them to the application.

> 8 Application informs the user about the result of the action.

![](https://github.com/doganomer/MongoFineGrainedAuthorization/blob/master/HighLevelArchitecture.png)