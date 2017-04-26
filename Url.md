## Define url

For define full url you need invoke **Url()**

```csharp
var request = new HttpFluentRequest ( new NetHttpBroker () )
    .Url ( "http://www.thomas-bayer.com/sqlrest/CUSTOMER/" ); //define basic url
```

## Change url

```csharp
var request = new HttpFluentRequest ( new NetHttpBroker () )
    .Url ( "http://www.thomas-bayer.com/sqlrest/CUSTOMER/" ); //define basic url

//some code

request.Url ("http://test.com/") // now url is "http://test.com/"
```
## Dynamic add url part

You can change last part url instead changing full url

```csharp
var request = new HttpFluentRequest ( new NetHttpBroker () )
    .Url ( "http://www.thomas-bayer.com/sqlrest/CUSTOMER/" )
    .ExtraParameterUri ( $"/{1}/" ); // full url "http://www.thomas-bayer.com/sqlrest/CUSTOMER/1/"

request.ExtraParameterUri ( $"/{1}/" ); // now url is "http://www.thomas-bayer.com/sqlrest/CUSTOMER/2/"
```