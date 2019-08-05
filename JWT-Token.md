* AJ Kerezstes, [Token Based Authentication in ASP.Net using JWTs Part 1](https://blogs.ibs.com/2017/11/22/token-based-authentication-in-asp-net-using-jwts-part-1/)
* Taiseer Joudeh, [Enable OAuth Refresh Tokens in AngularJS App using ASP .NET Web API 2, and Owin](https://bitoftech.net/2014/10/27/json-web-token-asp-net-web-api-2-jwt-owin-authorization-server/)
* https://stackoverflow.com/questions/26679111/how-is-the-owin-oauth-2-token-actually-created

https://github.com/aspnet/AspNetKatana/blob/dev/src/Microsoft.Owin.Security.OAuth/OAuthAuthorizationServerOptions.cs

> AccessTokenFormat: The data format used to protect the information contained in the access token. If not provided by the application the default data protection provider depends on the host server. The SystemWeb host on IIS will use ASP.NET machine key data protection, and HttpListener and other self-hosted servers will use DPAPI data protection. If a different access token provider or format is assigned, a compatible instance must be assigned to the OAuthBearerAuthenticationOptions.AccessTokenProvider or OAuthBearerAuthenticationOptions.AccessTokenFormat property of the resource server.
