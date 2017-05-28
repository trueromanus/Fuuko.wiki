### Synopsis
Fuuko is small library based on [HttpClient](https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx) class. It allows to make HTTP queries in declarative style (like Linq). The purpose of this project is to make the execution of HTTP requests easier.

### Table of contents

1. [Parameters](https://github.com/trueromanus/Fuuko/wiki/Parameters) - Description of how to define and change parameters.
2. [Cookie](https://github.com/trueromanus/Fuuko/wiki/Cookie) - Use cookies in queries
3. [Url](https://github.com/trueromanus/Fuuko/wiki/Url) - This parameter can be static or dynamic from a query to a query, depending on the need.
4. Headers - Description how to add headers to query
5. Fluent execution - This api allows you to configure queries in various ways

### Quick Examples

Get google search page

```csharp
//Create instance HttpFluentRequest and pass into first parameter NetHttpBroker.

var response = new HttpFluentRequest ( new NetHttpBroker () )
	.Url ( "https://www.google.ru/webhp" ) //define full url
	.Method ( RequestMethod.Get ) // define HTTP method
	.Parameter ( "q" , "cats" ) // define parameter q=cats
	.Parameter ( "ie" , "UTF-8" ) // define parameter ie=UTF-8
	.Send (); //send request synchronized

//output to console some response properties

Console.WriteLine ( "Content-Type: {0}" , response.Response.ContentType );
Console.WriteLine ( "Content-Length: {0}" , response.Response.ContentLength );
Console.WriteLine ( "Status: {0}" , response.Response.StatusCode );
Console.WriteLine ( "Protocol version: {0}" , response.Response.ProtocolVersion );
Console.WriteLine ( "Content: {0}" , response.GetContentAsString ( Encoding.UTF8 ) );
```
