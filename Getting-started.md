In this section we briefly show you how to get started with the OpenWealth APIs:

- [Read the API spec](#read-the-api-spec) - How to open an API spec in a UI
- [Use the API spec](#use-the-api-spec) - How to work with the API spec
- [Contribute](#contribute) - How to ask questions, raise issues and contribute
- [Sandbox](#sandbox) - How to test and work with the API in a sandbox environment

## Read the API spec

You can open the latest version of the API in Swagger Editor here (click the link):

- <a href="https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/OpenWealth/OpenWealth/refs/heads/main/customerManagementAPI.yaml" target="_blank">Customer API</a>
- <a href="https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/OpenWealth/OpenWealth/refs/heads/main/custodyAPI.yaml" target="_blank">Custody API</a>
- <a href="https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/OpenWealth/OpenWealth/refs/heads/main/tradingAPI.yaml" target="_blank">Trading API</a>

You can very easily browse the contained API endpoints (urls) and the associated payload schemes in the UI

**What is contained in a spec?**

The specs covers information about endpoint paths (API URLs), headers and parameters (such as filter params, cursor and pagination related params etc.) that need to be added to the requests and also the data schemes of the returned data.

## Use the API spec

With the API specification given in the OpenAPI Format (OAS3) it is very easy to create a code skeleton in your preferred language with the open code generators available here:

[OpenAPI Generator](https://openapi-generator.tech/docs/generators)

There are generators that provide the code foundation for both serving data requests as well as reading data according to the given specification.

## Contribute

### Ask questions

We encourage everyone to raise questions in the discussions section of the OpenWealth repository:

[Discussions](https://github.com/OpenWealth/OpenWealth/discussions)

Here you also find all past and resolved questions.
You can also reach out to us by mail: [openwealth@synpulse.com](mailto:openwealth@synpulse.com)

### Raise issues

Raise an issue or request for change or improvement in the issues section:

[Issues](https://github.com/OpenWealth/OpenWealth/issues)

Issues can be raised directly from a code/spec line - [how to](https://github.com/OpenWealth/OpenWealth/wiki/contribution#raise-issues)

### Propose changes

Fork the repo and send a Pull-Request!
We are also happy to welcome you on the team to directly create feature branches on the repo.
You find more details on the repository and the source files [here](https://github.com/OpenWealth/OpenWealth/wiki/repository).

## Sandbox

A Sandbox for all OpenWealth APIs is managed by Synpulse.
You can create an account and start exploring [here](https://sandbox.openwealth.synpulse8.com/about)