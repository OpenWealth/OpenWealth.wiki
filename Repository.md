## Introduction

- Structure
- Pipelines
- Bundling

## Repository Structure

TBD

## Pipelines

TBD

## API bundling

The split down of an extensive API specification into components (in the form of files) is powerful tool for life cycle management, traceability and re-usability of the specification.
REDOCLY provides a powerful open source CLI tool for building, validating and documentation creation of APIs from split down components.
OpenWealth Repository uses `redocly cli` to generate bundles and validate/lint APIs for each pull request.
The bundled API is then published to root of the repository folder with the according naming convention

The Open Wealth repository consists of a number of components separated into files, such as schema definition for types, resources and responses.
In order to create a single bundled file containing all references there is a simple bundling CLI available here:
<https://redocly.com/docs/cli/guides/>

Install the CLI with this command (npm):

```console
npm i -g @redocly/cli@latest
```

Bundle a specification with this command

```console
redocly bundle src/custody/API.yaml --ext yaml --output custodyAPI.yaml
```

where 'src/custody/API.yaml' is the OAS source file and 'custodyAPI.yaml' denotes the bundled output file in YAML format.