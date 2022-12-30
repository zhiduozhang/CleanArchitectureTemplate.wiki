## Configuration
Origins should be set to the correct urls before using.

## Implementation

Basic cors is setup with the following code in Program.cs:

```
var CorsOrigins = "_CorsOrigins";

builder.Services.AddCors(options =>
{
    options.AddPolicy(name: CorsOrigins,
                      policy =>
                      {
                          policy.
                          SetIsOriginAllowedToAllowWildcardSubdomains()
                          .WithOrigins("http://*.securetary.com",
                                              "https://localhost:5173",
                                              "http://localhost:5173",
                                              "localhost:5173")
                            .AllowAnyMethod()
                            .AllowCredentials()
                            .AllowAnyHeader()
                            .Build();
                      });
});
```

And:
```
app.UseCors(CorsOrigins);
```