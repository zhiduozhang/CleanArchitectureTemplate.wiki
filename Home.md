Welcome to the CleanArchitectureTemplate wiki!

# **Template API**
Core Objectives:

Easy to deploy web-API with many preconfigured features

- Easy to deploy to AWS for stage and production, with correct certificates using CICD (Github workflow) (Currently blocked, as elastic beanstalk doesn’t support .NET7 yet)
- Database using Postgres (to transfer to template)
- Authentication using OIDC (duende)
  - With proper **protected** API documentation on swagger. (to make NSwag generate multiple documents).
- Basic logging via Serilog. (Installed. To config as desired. Write documentation for adding to datadog?)
- Protected SPA
  - Display how to access the client
  - Display how to get JWT token
  - Documentation on how to use the system?
  - Documentation on how to connect to Datadog
  - Documentation on how to setup AWS deployment
