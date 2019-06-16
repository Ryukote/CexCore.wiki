# Where to place credentials in your project

Create **appsettings.json** file if you already don't have it in your project. Store your cex.io sensitive information there.

**IMPORTANT!**: Make sure your **appsettings.json** have next setting:

- **Copy to Output Directory**: "Copy always"

Steps to use that **appsettings.json** file:

1. Install NuGet package:

```
install-package Microsoft.Extensions.Configuration.Json
```

2. Call that **appsettings.json** from your code:

    2.1. Use **IConfiguration**:

```csharp
IConfiguration configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional:true, reloadOnChange:true)
    .Build();
```

In first parameter of **AddJsonFile** method, make sure you have included relative path to that json file.

2.2. Make sure you pass **IConfiguration** to whatever place you need. Package by itself doesn't include any constructor with **IConfiguration**, because I don't want to force
anyone to use **IConfiguration** (and **appsettings.json**) if they don't want to.

2.3. Get any of needed value from **appsettings.json** by using **IConfiguration**:

```csharp
var value = _configuration.GetSection("cexCredentials")
    .GetSection("userId")
    .Value;
```

**IMPORTANT**: I have used code above with example string values. Instead of "cexCredentials" you can name your JSON object whatever you like
and same goes with value "userId" (key in JSON object).

You will pass those _configuration values in constructor of any object that requires your credentials.
