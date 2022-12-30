Welcome to the CleanArchitectureTemplate wiki!

# **Template API**
Core Objectives:

Easy to deploy web-API with many preconfigured features

- Easy to deploy to AWS for stage and production, with correct certificates using CICD (Github workflow) (Currently blocked, as elastic beanstalk doesn’t support .NET7 yet)
- NSwag Typescript generation [[NSwag Typescript generation]] (**Config Required**)
- Database using Postgres (to transfer to template)(Documentation pending)
- Authentication using OIDC (using duende) [[Authentication and Authorization]]
  - With proper **protected** API documentation on swagger. (Protection pending)
- Basic logging via Serilog. (Installed. To config as desired. Write documentation for adding to datadog?)
- CORS setup [[CORS]] (** Config Required **)
- Protected SPA
  - Display how to access the client
  - Display how to get JWT token
  - Documentation on how to use the system?
  - Documentation on how to connect to Datadog
  - Documentation on how to setup AWS deployment
