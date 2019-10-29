https://developer.okta.com/blog/2019/10/21/illustrated-guide-to-oauth-and-oidc

OAuth2 is a protocol for resource owner to grant access for a client to access resources stored on a resource server.

### Authorization Code grant flow
Authorization Code grant flow is one of the four grant flows OAuth2 supports. It is used when the resource owner has limited trust to the client.

The authorization server verifies both the resource owner and the client.
* It verifies the resource owner by asking user to login, i.e. providing userID and password.
* It verifies the client by asking client to provider clientID and client secret.

The trust between the resource owner and the client is limited. Therefore
* The submission of userID and password from the resource owner should be done from the resource owner to the authorization server directly, outside the access of the client'.
* The submission of the clientID and client secret should be done from the client to the authorization server directly, outside the access of the resource owner.

Some prerequisites need to be established before OAuth2 grant flow can be established
* the resource owner needs to register to the authorization server, and get userID and password.
* the client needs to register to the authorization server, and get clientID and client secret.

The authorization code grant flow normally starts after resource owner logs into the client. 
It contains 3 main sections:
* the communication between the resource owner and the client.
* the communication between the resource owner and the authorization server.
* the communication between the client and the authorization server.
Once this grant flow is done, the client can communicate with the resource server.

The first section contains the following steps:
* the resource owner indicates to the client its intention to allow the client to access certain on a resource server
* the client redirects the resource owner to the authorization server's login page, and provides
 some additional information
  * clientID
  * redirectUrl: the url of a page of the client. After the resource owner finishes communicating with the authorization server, the authorization server should redirect the user to that url so the client can finish the rest of the flow.
  * responseType: the type of the response the client expect the authorization server to provide after the communication between the resource owner and the authorization server is done.
  * scope: what resource the client wants to access.

The second section contains the following steps:
1) the authorization server checks if the resource owner has logged in. If not, ask the resource owner to login.
2) ask the resource owner if he wants to grant the client to access certain resources (described in the scope) on the resource server.
3) if the source owner indicates he grants the permission, the authorization server redirects the resource owner to a page of the client (specified in the redirectUrl), and provides an authorization code to the client. We can expect the authorization code contains the information about the resource owner and the grant scope.

Question: can the OAuth2 protocol just allow the client to use the authorization code to access the resource? No, because the identity of the client has not be verified by the authorization server.

The third section contains the following steps:
* the clients sends clientID, client secret and the authorization code to the authorization server. Once the authorization server verifies the client through the clientID and client secret, it generates an access key and returns it to the client. With the access key, the client can access certain resources on the resource server.


![](https://d33wubrfki0l68.cloudfront.net/e65239bdbd8b982d8eda9f1da9f486efdb11af1d/1cc5c/assets-jekyll/blog/illustrated-guide-to-oauth-and-oidc/tpotd-authorization-code-flow-f959373be5520c3f3a78fbd0a340c5ea67e75cf27979476cf66670914de5e6ba.jpg)

### Implicit grant flow
Implicit grant flow is another grant flow OAuth2 supports. The difference of if with Authorization Code grant flow is the authorization server returns an access token instead of an authorization code, and thus the last step in Authorization Code grant flow is not needed. As a consequence, the client is not authentication.