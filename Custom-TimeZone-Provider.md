__DateTimeTagHelper__ now supports per-request time zone resolution, allowing you to render date-times in the user's preferred or localized time zone. This enables more dynamic and context-aware formatting in web applications.

## What it does
* Enables each request to dynamically resolve the time zone at runtime.
* Falls back to a global default if no dynamic time zone is available.
* Integrates seamlessly via ASP.NET Core's `IOptions<T>` system.

## Setting It Up
You can configure the `CurrentTimeZoneProvider` using `IConfigureOptions<T>` or directly during service registration.
1. Register your custom options
```
builder.Services.ConfigureOptions<ConfigureDateTimeTagHelperOptions>();
```
2. Add the DateTimeTagHelper Middleware
```
app.UseDateTimeTagHelperMiddleware();
```


### Example: Global Static Time Zone
```
public class ConfigureDateTimeTagHelperOptions : IConfigureOptions<DateTimeTagHelperOptions>
{
    public void Configure(DateTimeTagHelperOptions options)
    {
        options.DefaultTimeZone = "America/New_York";
        options.Default24Hr = true;
        options.DefaultHideTimeZone = false;

        options.CurrentTimeZoneProvider = () => TimeZoneInfo.FindSystemTimeZoneById("America/New_York");
    }
}
```
And register it in `Program.cs`:

`builder.Services.ConfigureOptions<ConfigureDateTimeTagHelperOptions>();`

### Example: Per-Request Time Zone from `AspNetCore Identity` claims
```
public class ConfigureDateTimeTagHelperOptions : IConfigureOptions<DateTimeTagHelperOptions>
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public ConfigureDateTimeTagHelperOptions(IHttpContextAccessor httpContextAccessor)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    public void Configure(DateTimeTagHelperOptions options)
    {
        options.DefaultTimeZone = "UTC";
        options.Default24Hr = true;
        options.DefaultHideTimeZone = false;

        options.CurrentTimeZoneProvider = () =>
        {
            var httpContext = _httpContextAccessor.HttpContext;
            var tz = httpContext?.User?.FindFirst("timezone")?.Value;

            if (!string.IsNullOrEmpty(tz))
            {
                try
                {
                    return TimeZoneInfo.FindSystemTimeZoneById(tz);
                }
                catch (TimeZoneNotFoundException)
                {
                    // Fall back to default
                }
            }

            return null;
        };
    }
}
```
Register the config:
```
builder.Services.ConfigureOptions<ConfigureDateTimeTagHelperOptions>();
```

