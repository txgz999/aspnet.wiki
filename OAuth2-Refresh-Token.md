This is a continuation of the OAuth2 access token note, my test code is based on the following article:
* Taiseer Joudeh, [Enable OAuth Refresh Tokens in AngularJS App using ASP .NET Web API 2, and Owin](https://bitoftech.net/2014/07/16/enable-oauth-refresh-tokens-angularjs-app-using-asp-net-web-api-2-owin/)

As we know in the resource owner password credentials grant flow, user submits username and password to the authorization server via client, the server returns back an access token. Then user can access resources in the resource server using the access token. Actually when authorization server returns the access token, optionally it can return an additional refresh token. Later on when the access token expires, the client can use the refresh token to request a new access token from the authorization server.

![](https://i.stack.imgur.com/WPQA0.png)