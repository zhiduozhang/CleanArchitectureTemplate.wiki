# **Authentication and Authorization**
Role vs Attribute based access control

<https://www.youtube.com/watch?v=qTQspkr0ArE>

OIDC - Duende IdentityServer:

The API is secured via Duende IdentityServer following the OIDC standard. In brief, the frontend redirects the user to the backend SPA for authentication, and is given a JWT token for subsequent communication with the API to fetch data.

Currently client systems must be registered with the API beforehand for authentication to occur. Atm, this is hard coded into the software, but could easily be moved to the database in the future. The active clients are stored in Infrastructure/IdentityConfig.cs

For example a new public client can be created in the following way:
```
new Client
{
    ClientId = "interactive",
    ClientSecrets = { new Secret("87ee5084-1c88-4601-b59d-daf499c6ecfb".Sha256()) },
    AllowedGrantTypes = GrantTypes.Code,
    
    // List of URIs we can redirect back to.
    RedirectUris = { "http://localhost:5173/" },
    AllowOfflineAccess = true,
    AllowedScopes = { "openid", "profile", "general\_api.read", "general\_api.write", "general\_api.delete" },
},
```
Note the client secret, in this case “87ee5084-1c88-4601-b59d-daf499c6ecfb" must be shared with the frontend client for this to work correctly.

In the frontend, either [react-oidc-context](https://github.com/authts/react-oidc-context) (React) or [oidc-client-ts](https://github.com/authts/oidc-client-ts) (other libraries) can be used to connect.

Using the react library, and the settings in the sample code above, the following settings should be used:
```
const oidcConfig: AuthProviderProps = {
    authority: "https://localhost:44447",
    client\_id: "interactive",
    redirect\_uri: "http://localhost:5173/",
    client\_secret: "87ee5084-1c88-4601-b59d-daf499c6ecfb"
};
```