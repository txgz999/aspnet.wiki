##### Attribute Routing in WebApi
The following articles explains attribute routing well
* [Attribute Routing in ASP.NET Web API 2](https://docs.microsoft.com/en-us/aspnet/web-api/overview/web-api-routing-and-actions/attribute-routing-in-web-api-2)

We often use the RoutePrefix attribute at the controller level with Route attribute at the method level.

There is a convention to detect the http verb a method support based on method name:
```C#
// POST: api/fcm/SendMessage
[Route("sendmessage")]
public async Task<IHttpActionResult> PostMessage(
```
but we have have complete custom method name with a http verb attribute as follows:
```C#
// POST: api/fcm/SendMessage
[Route("sendmessage")]
[HttpPost]
public async Task<IHttpActionResult> SendMessage(
```



