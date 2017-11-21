# Simple Sitecore Package Installer
# Intro
This feature was designed to help with installation of .UPDATE packages overt HTTP protocols and by using Sitecore standard WebAPI.

## Installation
1. Add JWT token to ConnectionStrings.config file:   
 ` <add name="Sitecore.Services.Token.SecurityKey" connectionString="key=GHUwnYMxb75Td25yqyVdQQ8QQ8RzBG6T"/>`

2.Deploy this code to Sitecore 8.X/9.X instance.

### Usage
1. Using postman, make a request to get JWT token: https://HOST/sitecore/api/ssc/auth/login. In the body, specify username, password, and domain. Check [this](http://borisbrodsky.com/sitecore/sitecore-webapi-servicesapicontroller-and-jwt-token-security/) for more details.
2. Using JWT token in the header, make a request with form-data set to a Sitecore .update package.

Quick demonstration of usage can be found [here](http://borisbrodsky.com/uncategorized/sitecore-cicd-demo/)