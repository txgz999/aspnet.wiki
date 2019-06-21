JWT: JSON Web Token

OAuth2: https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2

The name “Bearer authentication” can be understood as “give access to the bearer of this token.” https://swagger.io/docs/specification/authentication/bearer-authentication/

### Add JWT Token Authorization in ASP.NET Web Application Starting From Empty Template
Following the following articles
* Asif Khan, [12 Steps to Token Authentication using OWIN](https://khanasif1.wordpress.com/2015/08/25/12-steps-to-token-authentication-using-owin/)
* Taiseer Joudeh, [Token Based Authentication using ASP.NET Web API 2, Owin, and Identity](http://bitoftech.net/2014/06/01/token-based-authentication-asp-net-web-api-2-owin-asp-net-identity/)

Develop Server-Side Web Api Site in VS 2015/2017
* create an ASP.NET Web Application project with the Empty template and with "Web API" selected for "Add folders and core references for"
* install package Microsoft.Owin.Host.SystemWeb (OWIN server that enables OWIN-based applications to run on IIS using the ASP.NET request pipeline), which contains Microsoft.Owin.Host.SystemWeb.dll
* install package Microsoft.AspNet.WebApi.Owin (OWIN Middleware that allows you to host ASP.NET Web API within an OWIN server and provides access to additional OWIN features), which contains System.Web.Http.Owin.dll
* install package Microsoft.Owin.Security.OAuth (OWIN Middleware that enables an application to support any standard OAuth 2.0 authentication workflow), which contains Microsoft.Owin.Security.OAuth.dll
* create a class Startup.cs
```C#
public class Startup {
    public void Configuration(IAppBuilder app) {
        ConfigureOAuth(app); //Configure OAuth
        HttpConfiguration config = new HttpConfiguration();
        WebApiConfig.Register(config);
        app.UseWebApi(config);
    }
    public void ConfigureOAuth(IAppBuilder app) {
        OAuthAuthorizationServerOptions oAuthServerOptions = new OAuthAuthorizationServerOptions() {
            AllowInsecureHttp=true,
            TokenEndpointPath = new PathString("/token"),
            AccessTokenExpireTimeSpan=TimeSpan.FromDays(1),
            Provider = new SimpleAuthorizationServerProvider()
        };
        //Token Generation
        app.UseOAuthAuthorizationServer(oAuthServerOptions);
        // Token Verification
        app.UseOAuthBearerAuthentication(new OAuthBearerAuthenticationOptions());
    }
}
```
* create a class SimpleAuthorizationServerProvider.cs, which verifies the user credential and generates JWT token
```C#
public class SimpleAuthorizationServerProvider : OAuthAuthorizationServerProvider {
    public override async Task ValidateClientAuthentication(OAuthValidateClientAuthenticationContext context) {
        context.Validated();
    }
    public override async Task GrantResourceOwnerCredentials(OAuthGrantResourceOwnerCredentialsContext context) {
        //context.OwinContext.Response.Headers.Add("Access-Control-Allow-Origin", new[] { "*" });

        if (context.UserName != "test" || context.Password != "test") {
            context.SetError("invalid_grant", "The user name or password is incorrect.");
            return;
        }

        var identity = new ClaimsIdentity(context.Options.AuthenticationType);
        identity.AddClaim(new Claim("sub", context.UserName));
        identity.AddClaim(new Claim("role", "user"));
        context.Validated(identity);
    }
}
```
![](https://khanasif1.files.wordpress.com/2015/08/owner-resource-authentication-flow.jpg)
![](http://bitoftech.net/wp-content/uploads/2014/09/OAuthRoles.jpg)
* for testing purpose, create a secure api resource: TestController.cs
```C#
[RoutePrefix("api/Test")]
public class TestController: ApiController {
    [Authorize]
    public IHttpActionResult Get() {
        return Ok("Hello World");
    }
}
```

Test from Postman
* send a get request to http://localhost:57525/api/test, get response "Authorization has been denied for this request"
* send a post request to http://localhost:57525/token with request body: 
```
grant_type=password&username=test&password=test
```
get response similar to the following:
```
{
    "access_token": "aoiOw1HkyfIBYjdBrz-5irfz7s_vWxCmSYSU8FBNYmvqzbsa1GGN-YboU2GUFHKsOduzXFbCc5JHS6LXaMg47dh7260gY38yUFsgL6q-uippb2iiIF3Tz0Z1VKKmUN3vRHjTZD1yUYdKCpQt3RYqgWXckiVelC8aIQrjPUUVbToGnLadPaQdsAKwAQ7mpgW9JZIHSOfYTMi8z1w1v0Sd3l1TU7C3r1WzstgsUBnbIhw",
    "token_type": "bearer",
    "expires_in": 86399
}
```
* send a get request to http://localhost:57525/api/test with authrization header: 
```
Bearer aoiOw1HkyfIBYjdBrz-5irfz7s_vWxCmSYSU8FBNYmvqzbsa1GGN-YboU2GUFHKsOduzXFbCc5JHS6LXaMg47dh7260gY38yUFsgL6q-uippb2iiIF3Tz0Z1VKKmUN3vRHjTZD1yUYdKCpQt3RYqgWXckiVelC8aIQrjPUUVbToGnLadPaQdsAKwAQ7mpgW9JZIHSOfYTMi8z1w1v0Sd3l1TU7C3r1WzstgsUBnbIhw
```
and get the response: "Hello World"

The package Microsoft.Owin.Security.OAuth plays very important roles, it generates access token, as well as verifies the access token client submits. Although we specify the TokenEndpointPath value, we do not to provide a handler, that is because Microsoft.Owin.Security.OAuth handles requests to that url.

### CORS
CORS: Cross-Origin Resource Sharing

Say my WebApi site is http://localhost:57525, now I create second site http://localhost:59586, and I want to send an ajax request to my WebApi site from browser in a page loaded from the second site. That page contains a login button and a getData button, when clicking the following code get called:
```javascript
function login() {
    $.ajax({
        type: "POST",
        url: "http://localhost:57525/token",
        data: "grant_type=password&username=test&password=test",
        success: function (result) {
            localStorage.setItem("access_token", result.access_token);
        },
        error: function (a, b, c) {
            alert('error: ' + b);
        }
    });
}

function getData() {
    var access_token = localStorage.getItem("access_token");
    $.ajax({
        url: "http://localhost:57525/api/test",
        headers: { 'Authorization': 'Bearer ' + access_token },
        success: function (result) {
            alert('success: ' + result);
        },
        error: function (a, b, c) {
            alert('error: ' + b);
        }
    });
}
```
The code above would not work because of the browser’s same-origin policy restriction. The browser may still send request to the server and the server may still send the response back, but that response would not be available to the javascript code. Error like the following would be seen in the Chrome development tool:
> Access to XMLHttpRequest at 'http://localhost:57525/api/test' from origin 'http://localhost:59586' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.

In order to make this call to work, I need to add CORS support to my WebApi project: add the following
```xml
<httpProtocol>
  <customHeaders>
    <add name="Access-Control-Allow-Origin" value="http://localhost:59586" />
    <add name="Access-Control-Allow-Methods" value="*" />
    <add name="Access-Control-Allow-Headers" value="*" />
    <add name="Access-Control-Allow-Credentials" value="true" />
  </customHeaders>
</httpProtocol>
```
to the system.webServer section in web.config file. 

I also have to remove the following section from web.config:
```xml
    <handlers>
      <remove name="ExtensionlessUrlHandler-Integrated-4.0" />
      <remove name="OPTIONSVerbHandler" />
      <remove name="TRACEVerbHandler" />
      <add name="ExtensionlessUrlHandler-Integrated-4.0" path="*." verb="*" type="System.Web.Handlers.TransferRequestHandler" preCondition="integratedMode,runtimeVersionv4.0" />
    </handlers>
```
because otherwise the following error occurs:
> Access to XMLHttpRequest at 'http://localhost:57525/api/test' from origin 'http://localhost:59586' has been blocked by CORS policy: Response to preflight request doesn't pass access control check: It does not have HTTP ok status.
This section was added by the Microsoft.AspNet.WebApi.Core package (as seen in its Content\web.config.transform file), which is a dependency of Microsoft.AspNet.WebApi.Owin (seen from the PackageReference->Dependencies tab on https://www.nuget.org/packages/Microsoft.AspNet.WebApi.Owin/).

Now the call to get token and get api data both work fine. There is no need to install any extra Nuget packages, although though packages provide more granular control. The following packages are mentioned:
* Microsoft.Owin.Cors in http://bitoftech.net/2014/06/01/token-based-authentication-asp-net-web-api-2-owin-asp-net-identity/
* Microsoft.AspNet.WebApi.Cors in https://docs.microsoft.com/en-us/aspnet/web-api/overview/security/enabling-cross-origin-requests-in-web-api

### Decouple Authentication Server from Resource Server

Taiseer Joudeh's article, [Decouple OWIN Authorization Server from Resource Server](http://bitoftech.net/2014/09/24/decouple-owin-authorization-server-resource-server-oauth-2-0-web-api/), explains that the bearer token is generated using the machine key, so to have separate authentication server and resource server, they have to have the same machine key.

To set up an Authentication Server
* create an ASP.NET Web Application project with the Empty template and with nothing selected for "Add folders and core references for"
* install package Microsoft.Owin.Host.SystemWeb
* install package Microsoft.Owin.Security.OAuth
* create a class Startup.cs
```C#
public class Startup {
    public void Configuration(IAppBuilder app) {
        ConfigureOAuth(app);
    }
    public void ConfigureOAuth(IAppBuilder app) {
        OAuthAuthorizationServerOptions oAuthServerOptions = new OAuthAuthorizationServerOptions() {
            AllowInsecureHttp=true,
            TokenEndpointPath = new PathString("/token"),
            AccessTokenExpireTimeSpan=TimeSpan.FromDays(1),
            Provider = new SimpleAuthorizationServerProvider()
        };
        //Token Generation
        app.UseOAuthAuthorizationServer(oAuthServerOptions);
    }
}
```
* create a class SimpleAuthorizationServerProvider.cs, which verifies the user credential and generates JWT token
```C#
public class SimpleAuthorizationServerProvider : OAuthAuthorizationServerProvider {
    public override async Task ValidateClientAuthentication(OAuthValidateClientAuthenticationContext context) {
        context.Validated();
    }
    public override async Task GrantResourceOwnerCredentials(OAuthGrantResourceOwnerCredentialsContext context) {
        //context.OwinContext.Response.Headers.Add("Access-Control-Allow-Origin", new[] { "*" });

        if (context.UserName != "test" || context.Password != "test") {
            context.SetError("invalid_grant", "The user name or password is incorrect.");
            return;
        }

        var identity = new ClaimsIdentity(context.Options.AuthenticationType);
        identity.AddClaim(new Claim("sub", context.UserName));
        identity.AddClaim(new Claim("role", "user"));
        context.Validated(identity);
    }
}
```

To setup a Resource Server:
* create an ASP.NET Web Application project with the Empty template and with "Web API" selected for "Add folders and core references for" (or with the Empty template and with nothing selected for "Add folders and core references for" then install the package Microsoft.AspNet.WebApi, then create a WebApiConfig class)
* install package Microsoft.Owin.Host.SystemWeb
* install package Microsoft.AspNet.WebApi.Owin
* install package Microsoft.Owin.Security.OAuth
* create a class Startup.cs
```C#
public class Startup {
    public void Configuration(IAppBuilder app) {
        ConfigureOAuth(app); //Configure OAuth
        HttpConfiguration config = new HttpConfiguration();
        WebApiConfig.Register(config);
        app.UseWebApi(config);
    }
    public void ConfigureOAuth(IAppBuilder app) {
        // Token Verification
        app.UseOAuthBearerAuthentication(new OAuthBearerAuthenticationOptions());
    }
}
```
* for testing purpose, create a secure api resource: TestController.cs
```C#
[RoutePrefix("api/Test")]
public class TestController: ApiController {
    [Authorize]
    public IHttpActionResult Get() {
        return Ok("Hello World");
    }
}
```

### Add JTW Authorization in Web API Project with Individual User Accounts Authentication
In VS2015/2017, Create a ASP.NET Web Application (.NET Framework) project using the Web API template, choose the Individual User Accounts for Authenctication (which is the default option in VS2015, in VS2017, the default is No Authentication). Then the project generated already contains packages that we have to install manually when using the Empty template (that template does not allow to choose Authentication), including
* Microsoft.AspNet.WebApi.Owin
* Microsoft.Owin.Host.SystemWeb
* Microsoft.Owin.Security.OAuth

Also notice that Startup.cs already exists contain a partial class Startup. The other part of the class definition is in App_Start/Startup.Auth.cs, which contains the method ConfigureAuth. It seems to me the code there is for authenticate user from a third party (e.g. Google). I modify it a little to use the SimpleAuthorizationServerProvider class I had before
```C#
public static OAuthAuthorizationServerOptions OAuthOptions { get; private set; }
public static string PublicClientId { get; private set; }

// For more information on configuring authentication, please visit http://go.microsoft.com/fwlink/?LinkId=301864
public void ConfigureAuth(IAppBuilder app) {
    // Configure the application for OAuth based flow
    PublicClientId = "self";
    OAuthOptions = new OAuthAuthorizationServerOptions {
        TokenEndpointPath = new PathString("/Token"),
        Provider = new SimpleAuthorizationServerProvider(),
        AuthorizeEndpointPath = new PathString("/api/Account/ExternalLogin"),
        AccessTokenExpireTimeSpan = TimeSpan.FromDays(14),
        // In production mode set AllowInsecureHttp = false
        AllowInsecureHttp = true
    };

    // Enable the application to use bearer tokens to authenticate users
    app.UseOAuthBearerTokens(OAuthOptions);
}
```
That are all I need to do in the WebApi project. Then I can use Postman to test it.
* send a get request to /api/Values, get the following message:
>    "Message": "Authorization has been denied for this request."
* login from /token just like I did before, and get access token from the response
* send a get request to /api/Values with the Bearer token, now I see the 
the value back
> [ "value1", "value2" ]

### Resources
* [Secure a Web API with Individual Accounts and Local Login in ASP.NET Web API 2.2](https://docs.microsoft.com/en-us/aspnet/web-api/overview/security/individual-accounts-in-web-api)

