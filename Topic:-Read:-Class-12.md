Read
OAuth2 simplified
Build a Node API with OAuth

You can use RESTful APIs using Node.js that are secured with OAuth to prevent unwanted requests.

OAuth grants websites or apps access to information on other websites but doesn't provide them the passwords. Facebook, Gmail, Microsoft, etc use this user information sharing with third party apps and sites. 

OAuth provides 'secure delegated access' on behalf of a user. Designed for HTTP, OAuth allows access Tokens to be issued to the third-party entity, upon approval of resource owner (e.g. Facebook). 

Important Terms: 

Third-Party Application or "Client" - the application that is attempting to get access to the user's account. It needs to get permission from the user before it can do so.

API or "Resource Server" - the API server used to access the user's information.

Authorization Server - the server that presents the interface where the user approves or denies the request. In smaller implementations, this may be the same server as the API server, but larger scale deployments will often build this as a separate component.

The User or "Resource Owner" - the person who is giving access to some portion of their account.

