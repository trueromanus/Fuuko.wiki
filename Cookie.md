## Define cookie

You can defining cookie with method **Cookie(some arguments)**.

Examples:

```csharp
var httpFluentRequest = new HttpFluentRequest(...);
httpFluentRequest
    .Cookie("session", "12190920191940012901920910940234902901") // add single cookie
    .Cookie(
         new Dictionary<string,string> { 
             { "userId", "1" },
             { "userType", "5" }
         }
     ) // add multiple cookies
```

## How to change cookie value?

```csharp
var httpFluentRequest = new HttpFluentRequest(...);
httpFluentRequest.Cookie("userId", "1"); // define cookie

//some code

httpFluentRequest.Cookie("userId", "2") // change cookie value
```

## Remove all cookies

In order to delete all cookies just call method **ClearCookie()**

```csharp
var httpFluentRequest = new HttpFluentRequest(...);
httpFluentRequest.Cookie("userId", "1"); // define cookie

httpFluentRequest.ClearCookie(); // clear all cookie
```

## Delete the specific cookie or few cookies

In order to delete specific cookie you can use method **RemoveCookie(name)**

```csharp
var httpFluentRequest = new HttpFluentRequest(...);
httpFluentRequest.Cookie("userId", "1"); // define cookie

httpFluentRequest.RemoveCookie("userId"); // remove cookie with name "userId"
```
For delete multiple cookies use method **RemoveCookie([]names)**

```csharp
var httpFluentRequest = new HttpFluentRequest(...);
//define cookies
httpFluentRequest.Cookie("userId", "1");
httpFluentRequest.Cookie("userType", "5");
httpFluentRequest.Cookie("userAvatar", "cat.jpg");

httpFluentRequest.RemoveCookie(new []{ "userId", "userAvatar" }); // remove cookie with names "userId" and "userAvatar"
```