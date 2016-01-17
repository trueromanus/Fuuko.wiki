### Synopsis
HttFluent is small library based on [HttpClient](https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx) class and simplifying performing HTTP queries in a declarative style (like Linq).
The purpose of this project to make easier the execution of HTTP requests.

### Quick Examples

Get google search page

```
//Create instance HttFluentRequest and pass into first parameter NetHttpBroker.

var response = new HttFluentRequest ( new NetHttpBroker () )`
	.Url ( "https://www.google.ru/webhp" ) //define full url`
	.Method ( RequestMethod.Get ) // define HTTP method`
	.Parameter ( "q" , "cats" ) // define parameter q=cats`
	.Parameter ( "ie" , "UTF-8" ) // define parameter ie=UTF-8`
	.Send (); //send request synchronized`

//output to console some response properties`

Console.WriteLine ( "Content-Type: {0}" , response.Response.ContentType );`
Console.WriteLine ( "Content-Length: {0}" , response.Response.ContentLength );`
Console.WriteLine ( "Status: {0}" , response.Response.StatusCode );`
Console.WriteLine ( "Protocol version: {0}" , response.Response.ProtocolVersion );`
Console.WriteLine ( "Content: {0}" , response.GetContentAsString ( Encoding.UTF8 ) );`
```