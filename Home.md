# WebUntisSharp Documentation

**Welcome to the WebUntisSharp wiki.**

This page will cover all the basics of this library and how to generally use everything but requests.

Take a look at all [Requests and Responses](https://github.com/mrousavy/WebUntisSharp/wiki/Requests-and-Responses), or at the official [JSON PDF](https://github.com/mrousavy/WebUntisSharp/raw/master/Resources/WebUntis_JSON_API.pdf).

## Import WebUntisSharp
### 1. Add Binaries
To use WebUntisSharp, you have to import the Library (`WebUntisSharp.dll`) in your existing _.NET Project_.
   + NuGet
      * [WebUntisSharp is also available on NuGet!](https://www.nuget.org/packages/WebUntisSharp) Install by typing `Install-Package WebUntisSharp` in NuGet Package Manager Console. (Or search for `WebUntisSharp` on NuGet Package Manager)

   + Manually
      1. [Download the latest Library (.dll)](https://github.com/mrousavy/WebUntisSharp/releases/download/1.0.0.2/WebUntisSharp.dll)
      2. Add the .dll to your Project (Right click `References` in the Project Tree View, click `Add References` and `Browse` to the `.dll` File)

### 2. Use namespace
Use the namespace of the Library in a .NET source file (`*.cs`, `*.vb`, `*.fs`, ..) to instantiate a WebUntis object.

Add this line at the very top of your source file:

```C#
using mrousavy.APIs.WebUntisSharp;
```

### 3. Create a Session
Create a new WebUntis object to start a Session.

   + Synchronous
```C#
WebUntis untis = new WebUntis("mrousavy", "password123", "http://<SERVER>/WebUntis/jsonrpc.do");
```

   + Asynchronous
```C#
WebUntis untis = await WebUntis.New("mrousavy", "password123", "http://<SERVER>/WebUntis/jsonrpc.do");
```

Do not use the Synchronous call when you're dealing with User Interface, as the synchronous call will completely block the thread it is called from until it logged in.

### 4. Send your requests
Don't forget to dispose the session after you've sent all needed requests.

+ `using`-block
```C#
using(WebUntis untis = await WebUntis.New(user, pw, server)) {
    // WebUntis calls go here
} // WebUntis session has ended and disposed here
```

+ `Dispose()` call
```C#
WebUntis untis = await WebUntis.New(user, pw, server);
// WebUntis calls go here
untis.Dispose();
```

Find out what requests you have to send and what response you get [here](https://github.com/mrousavy/WebUntisSharp/wiki/Requests-and-Responses).


Thanks for using **WebUntisSharp**!