### OAuth Roles

![](http://bitoftech.net/wp-content/uploads/2014/09/OAuthRoles.jpg)

The following terminology are used frequently in OAauth:
* Resource: data, e.g. photos, articles, products, orders
* Resource Owner: the person (user) who owns the resource. In a corporate environment, the resource might be owned by the organization, and the person can be an employee there and thus has access to that resource
* Resource Server: a web server that stores the resource that the user needs to access
* Authentication Server: a web server that holds user identity; it holds some secret of the user (e.g. username, password, email address) and can uses it to verify if the user is who he claims
* Client: the software user uses, e.g. a browser, an APP on the phone. The user uses the client to talk to the resource servers and the authentication server. The client often consumes the resource
* Token: the resource server does not communicate with the authentication server directly. Instead both communicate with the client only. 

The user owners the resource, but the resource is at the resource server. Not every user can access those resources. Only the resource owner can access those resources. Then how does the resource server know that the user who wants to access the resource has the right to access it, i.e. is the resource owner. That is the job of the authentication server. The authentication server can be the resource server itself (i.e. the resource server check user identify by itself), or a separate server that the resource server trusts.

There needs an extra conderation when the client is a browser. The browser downloads and displays web pages and run code from any web server. So the browser puts some restrictions on what the code it runs can do. The web server that the browser gets the current web page from is called origin. When the code on the web page tries to communicate with other web servers. The browser may do as the code commands, but it normally would not give the data it gets from other web servers to the code it runs. This is called same origin policy. 
