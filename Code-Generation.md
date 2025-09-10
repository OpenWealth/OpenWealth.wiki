## Introduction

In this file we show some techniques for specification, documentation and code creation.
The community for Open API Specification (OAS) has grown rapidly and there are several tools avilable.
In the following we will cover a few helpful tools

## API Server/Client creation

The following project supports the creation of a code basis in various languages for OpenWealth providers (Server) and OpenWealth consumers (clients). This typically consists of an auto-generated object oriented class design of the OAS as well as code for serving and consuming requests.
<https://openapi-generator.tech/>

Installation (npm)

```console
npm install @openapitools/openapi-generator-cli -g
```

Examle of creating an AspNetCore server:

```console
openapi-generator-cli generate -i custodyAPI.yaml -g aspnetcore -o OpenWealth --package-name OpenWealth --output build/OpenWealth
```

where 'custodyAPI.yaml' is the OAS spec file. There are a number of parameters such as targetFramework, naming conventions etc that can be added to the command.
