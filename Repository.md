Table of contents

- [Repository structure](#repository-structure)
- [Repository settings](#repository-settings)
- [API Bundling](#api-bundling)
- [Pipelines / Workflows](#pipelines--workflows)
- [Releases](#releases)

## Repository structure

All the API specification source files are contained in the `src` folder with a cantained folder for each API and folder `generics` containing files shared among all APIs.
An API folder contains the root `API.yaml` which references files in folders structured by the redocly convention:

```md
{name}
├── API.yaml
├── paths
├── components
│   ├── headers
│   ├── parameters
│   ├── schemas
│   ├── examples
```
During the bundling and linting process, executed by a pipeline on PullRequest, for the API in scope (given by tag name) a bundled file `{name}API.yaml` is created and committed to root level of the repository.

## Repository settings

The access rights to the repository are structured in the following manner:

**Teams**
- Admin -> Can administrate repository need to approve Pull-Requests for merge

**User Roles**
Role | Permissions
-- | --
Read | View code, issues, pull requests
Triage | Manage issues and pull requests (label, assign, close)
Write | Push code, manage branches
Maintain | Manage repository settings, secrets, workflows
Admin | Full control: delete repo, manage collaborators

**Branch protection**

Only the **main** branch is protected:

- Changes only via pull-request
- Most recent commit must be reviewed
- Only admin team can merge


## API bundling

The split down of an extensive API specification into components (in the form of files) is powerful tool for life cycle management, traceability and re-usability of the specification.
REDOCLY provides a powerful open source CLI tool for building, validating and documentation creation of APIs from split down components.
OpenWealth Repository uses `redocly cli` to generate bundles and validate/lint APIs for each pull request.
The bundled API is then published to root of the repository folder with the according naming convention

The OpenWealth repository consists of a number of components separated into files, such as schema definition for types, resources and responses.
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

## Pipelines & workflows

If changes to the specification are committed and pushed and a pull-request is opened we use pipelines to create the publishable artifacts (complete specification file) and to validate the changes in line with a set of rules and guidelines in line with the [SFTI guidelines](https://github.com/swissfintechinnovations/.github/wiki/Style-Guide-Common-APIs).

For this purpose the following two workflows/actions are triggered:

**Bundle workflow**
- triggered by PR to main
- bundles the API in scope, given by the PR tag (`custody`, `trading`, `customer`) and creates a bundled output file using `redocly cli`
- triggers the **lint workflow**

**Lint workflow**
- Lints the API in scope given by parameters: API name (`custody`, `trading`, `customer`) and a commit SHA using `redocly cli`

## Releases

Release artifacts are currently created manually by setting a tag on a given commit and using the GitHub built in Release UI.
The naming convention for the tags are:

`vX.Y.Z-{apiName}`

where X denotes major, Y minor and Z bugfix verion and {apiName} stands for the API in scope: `custody`, `trading`, `customer`