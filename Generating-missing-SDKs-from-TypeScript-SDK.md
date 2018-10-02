# Generating missing SDKs from Node SDK

## Prerequisites

### Repositories

- [Azure/autorest.typescript](https://github.com/Azure/autorest.typescript) (clone with `--recursive` option)
- [Azure/azure-sdk-for-node](https://github.com/Azure/azure-sdk-for-node)
- [Azure/azure-rest-api-specs](https://github.com/Azure/azure-rest-api-specs)

### Tools

- Gulp
  - `npm install --global gulp-cli`
- .NET Core
  - [download](https://www.microsoft.com/net/download)
- autorest
  - `npm install --global autorest`

## Steps

1. Open **autorest-typescript** repository and run following commands (this step needs to be un only once):
    1. `npm install`
    1. `gulp build`
    1. `gulp regenerate`
    1. `gulp test`

1. Open **azure-rest-api-specs** repository, go to "specification/${id of generated service}" (e.g. "specification\batch") and execute following steps:
    1. Choose SDK-type you want to generate (i.e. "*data-plane*" or "*resource-manager*").
    1. Add following line to the *readme.md* file of the particular service in the "Swagger to SDK" section:
        - `- repo: azure-sdk-for-js`
    1. Create `readme.typescript.md` fine and:
        1. Copy contents of the `readme.nodejs.md` file.
        1. Remove `package-version` property.
        1. Change references to nodejs to typescript
            - Command line switches
                > These settings apply only when `--nodejs` is specified on the command line.

                to

                > These settings apply only when `--typescript` is specified on the command line.

                or

                > Please also specify `--`**`node`**`-sdks-folder=<path to root folder of your azure-sdk-for-`**`node`** `clone>`.

                to

                > Please also specify `--`**`typescript`**`-sdks-folder=<path to root folder of your azure-sdk-for-`**`js`** `clone>`.

            - YAML metadata
                > \## Node.js

                to

                > \## TypeScript

                and

                > \``` yaml $(**nodejs**)

                to

                > \``` yaml $(**typescript**)

            - YAML data:
                > nodejs:

                to

                > typescript:

            - Package location
                > output-folder: $(**node**-sdks-folder)/**lib/services/batchManagement**

                to

                > output-folder: $(**typescript**-sdks-folder)/**packages/arm-batch**

            - and package name (this is the most important part)
                > package-name: **azure**-arm-batch

                to

                > package-name: arm-batch
        1. [Optional] If the newly created `readme.typescript.md` file contains all three of following lines:
            ```yaml
            generate-license-txt: true
            generate-package-json: true
            generate-readme-md: true
            ```
            one can compact it into
            ```yaml
            generate-metadata: true
            ```

1. Open **azure-sdk-for-js** repository and run following commands:
    1. `npm install`
    1. `gulp codegen --package ${id of the generated service} [--verbose]` (e.g. `gulp codegen --package arm-batch`)

If everything went fine, commit your new `readme.typescript.md` file in the **azure-rest-api-specs** and whole SDK directory in **azure-sdk-for-js** repository.
