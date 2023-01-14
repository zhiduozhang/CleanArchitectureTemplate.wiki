## Deploying to Windows

Follow [AWS Deploy Quickstart](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_NET.quickstart.html) and deploy a Windows environment for the system.

## Setting up certificate for OIDC

Remote desktop into the system and create a new certificate using the following command:

```
    New-SelfsignedCertificate 
      -KeyExportPolicy Exportable 
      -Subject "CN=MyApplication" 
      -KeySpec Signature 
      -KeyAlgorithm RSA 
      -KeyLength 2048 
      -HashAlgorithm SHA256 
      -CertStoreLocation "cert:\LocalMachine\my"
```

Move the certificate to the Web Hosting folder using the certificate manager app.

## Setting up https

Follow [this guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/configuring-https-elb.html)
