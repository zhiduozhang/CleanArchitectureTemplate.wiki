## **Config**
### **Output file location for frontend nswag client file:**
Edit: `nswag\_external\_code\_gen.json`
Line 128: `"output": "../../../web-api-client.ts"`

## Implementation
NSwag is used to generate typescript clients for both the server webapp and also the frontend app. The server webapp expects a Angular client saved in a pre-specified location. Since we run a React frontend using fetch, we hack the system a little to generate a second file for the frontend. This happens by adding an additional [NSwag config file](https://github.com/RicoSuter/NSwag/wiki/NSwag-Configuration-Document) called nswag\_external\_code\_gen.json, which specifies the output location for the file on line 123 

```
"output": "../../../web-api-client.ts"
```

The nswag generator is then executed twice during build to generate the two different files. This is specified in the webui spec:

```
<Target Name="NSwag" AfterTargets="PostBuildEvent" Condition=" '$(Configuration)' == 'Debug' ">
    <Message Importance="High" Text="$(NSwagExe_Net70) run nswag.json /variables:Configuration=$(Configuration)" />
    <Exec WorkingDirectory="$(ProjectDir)" EnvironmentVariables="DOTNET_ENVIRONMENT=Development;JWT_SECRET=Test" Command="$(NSwagExe_Net70) run nswag.json /variables:Configuration=$(Configuration)" />
    <Delete Files="$(ProjectDir)\obj\$(MSBuildProjectFile).NSwag.targets" />
    <!-- Runs NSwag, including code-gen for webclient -->
</Target>

<Target Name="NSwagExternalCodeGen" AfterTargets="PostBuildEvent" Condition=" '$(Configuration)' == 'Debug' ">
    <Message Importance="High" Text="$(NSwagExe_Net70) run nswag_external_code_gen.json /variables:Configuration=$(Configuration)" />
    <Exec WorkingDirectory="$(ProjectDir)" EnvironmentVariables="DOTNET_ENVIRONMENT=Development;JWT_SECRET=Test" Command="$(NSwagExe_Net70) run nswag_external_code_gen.json /variables:Configuration=$(Configuration)" />
    <Delete Files="$(ProjectDir)\obj\$(MSBuildProjectFile).NSwag.targets" />
    <!-- Runs the NSWag but configured to generate code for frontend -->
</Target>
```