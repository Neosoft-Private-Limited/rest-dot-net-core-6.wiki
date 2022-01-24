
### Description
[Swagger UI](https://swagger.io/tools/swagger-ui/) allows anyone — be it your development team or your end consumers — to visualize and interact with the API’s resources without having any of the implementation logic in place. It’s automatically generated from your OpenAPI (formerly known as Swagger) Specification, with the visual documentation making it easy for back-end implementation and client side consumption.

### Browser Support
Swagger UI works in the latest versions of Chrome, Safari, Firefox, and Edge.

### NuGet Packages
We need to install **Swashbuckle.AspNetCore** and **Swashbuckle.AspNetCore.Swagger** packages from NuGet Package Manager.


### Code Snippet


We need to write extension service class code for *AddSwaggerExtension* as below,
```bash
public static void AddSwaggerExtension(this IServiceCollection services)
        {
            services.AddSwaggerGen(c =>
            {
                c.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
                {
                    Description = @"JWT Authorization header using the Bearer scheme. \r\n\r\n 
                      Enter 'Bearer' [space] and then your token in the text input below.
                      \r\n\r\nExample: 'Bearer 12345abcdef'",
                    Name = "Authorization",
                    In = ParameterLocation.Header,
                    Type = SecuritySchemeType.ApiKey,
                    Scheme = "Bearer"
                });

                c.AddSecurityRequirement(new OpenApiSecurityRequirement()
                  {
                    {
                      new OpenApiSecurityScheme
                      {
                        Reference = new OpenApiReference
                          {
                            Type = ReferenceType.SecurityScheme,
                            Id = "Bearer"
                          },
                          Scheme = "oauth2",
                          Name = "Bearer",
                          In = ParameterLocation.Header,

                        },
                        new List<string>()
                      }
                    });
                c.OperationFilter<FileResultContentTypeOperationFilter>();
            });
        }
```

Now we need to configure *AddSwaggerExtension* and *AddSwaggerGen* services in Program.cs class. Please refer to the below code snippet which is required to set up Swagger UI.

```bash 
services.AddSwaggerExtension();
services.AddSwaggerVersionedApiExplorer();
services.AddTransient<IConfigureOptions<SwaggerGenOptions>, ConfigureSwaggerOptions>();
services.AddSwaggerGen(options => options.OperationFilter<SwaggerDefaultValues>());


builder.Services.AddSwaggerGen();
```

```bash
app.UseSwagger();

// Enable middleware to serve swagger-ui (HTML, JS, CSS, etc.),  
// specifying the Swagger JSON endpoint.  
IApiVersionDescriptionProvider provider = app.Services.GetRequiredService<IApiVersionDescriptionProvider>();

app.UseSwaggerUI(
options =>
{
                // build a swagger endpoint for each discovered API version  
    foreach (var description in provider.ApiVersionDescriptions)
    {
        options.SwaggerEndpoint($"/swagger/{description.GroupName}/swagger.json", description.GroupName.ToUpperInvariant());
    }
});
```



Swagger UI Page will look like as below, 

![Swagger](https://user-images.githubusercontent.com/80381121/131624965-8348c7f3-d37c-41ef-9903-bdbd2e5c7ceb.PNG)

### Demo

Demo video to get the clear result view of above implemented module.

[![Swagger](https://user-images.githubusercontent.com/80381121/131610890-64e6f273-da39-430c-b2f3-67ccc105d87b.png)](https://user-images.githubusercontent.com/80381121/131336267-27fe6895-547f-4dbb-b53a-36ba565cd133.mp4)

