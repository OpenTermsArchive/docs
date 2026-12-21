---
title: Command line interface
weight: 1
---

# Command line interface

Once the engine module is installed as a dependency within another module, the `ota` command with the following subcommands is available.

In these commands:

- `<service_id>` is the case sensitive name of the service declaration file without the extension. For example, for `Twitter.json`, the service ID is `Twitter`.
- `<terms_type>` is the property name used under the `terms` property in the declaration to declare a terms. For example, in the getting started declaration, the terms type declared is `Privacy Policy`.

## Tracking terms

{{< refItem name="ota track" description="Track the current terms of services according to provided declarations. The declarations, snapshots and versions paths are defined in the configuration. This command automatically runs a technical upgrade pass first to apply any engine, dependency, or declaration updates before tracking." example="npx ota track" />}}

> Note that the snapshots and versions will be recorded at the moment the command is executed, on top of the existing local history. If a shared history already exists and the goal is to add on top of it, that history has to be downloaded before executing that command.

{{< refItem name="ota track --help" description="Show help and available options for track command" example="npx ota track --help" />}}

{{< refItem name="ota track [--services <service_id>...]" description="Track terms of specific services only" example="npx ota track --services \"Facebook\" \"LinkedIn\"" />}}

{{< refItem name="ota track [--services <service_id>...] [--types <terms_type>...]" description="Track specific terms types of specific services only" example="npx ota track --services \"Facebook\" \"LinkedIn\" --types \"Privacy Policy\" \"Terms of Service\"" />}}

{{< refItem name="ota track --schedule [--services <service_id>...] [--types <terms_type>...]" description="Track terms on the schedule defined in the configuration" example="npx ota track --schedule" />}}

## Applying technical upgrades

{{< refItem name="ota apply-technical-upgrades" description="Apply technical upgrades by generating new versions from the latest snapshots using updated declarations, engine logic, or dependencies, and by retrieving any missing snapshots for newly added source documents. Versions created during this process are labeled as technical upgrades to avoid false notifications." example="npx ota apply-technical-upgrades" />}}

{{< refItem name="ota apply-technical-upgrades --help" description="Show help and available options for apply-technical-upgrades command" example="npx ota apply-technical-upgrades --help" />}}

{{< refItem name="ota apply-technical-upgrades [--services <service_id>...]" description="Apply technical upgrades to specific services only" example="npx ota apply-technical-upgrades --services \"Facebook\" \"LinkedIn\"" />}}

{{< refItem name="ota apply-technical-upgrades [--services <service_id>...] [--types <terms_type>...]" description="Apply technical upgrades to specific terms types of specific services only" example="npx ota apply-technical-upgrades --services \"Facebook\" \"LinkedIn\" --types \"Privacy Policy\" \"Terms of Service\"" />}}

## Validating declarations

{{< refItem name="ota validate declarations [--services <service_id>...] [--types <terms_type>...]" description="Check that all declarations allow recording a snapshot and a version properly. If service IDs are provided, check only those services." example="npx ota validate declarations --services \"Facebook\" --types \"Privacy Policy\"" />}}

{{< refItem name="ota validate declarations --schema-only [--services <service_id>...] [--types <terms_type>...]" description="Check that all declarations are readable by the engine. Allows for a much faster check of declarations, but does not check that the terms are actually accessible." example="npx ota validate declarations --schema-only --services \"Facebook\" --types \"Privacy Policy\"" />}}

{{< refItem name="ota validate declarations --modified" description="Run ota validate only on files that have been modified in Git" example="npx ota validate declarations --modified" />}}

## Linting declarations

{{< refItem name="ota lint [--services <service_id>...]" description="Test the format of declarations' normalisation." example="npx ota lint --services \"Facebook\" \"LinkedIn\"" />}}

{{< refItem name="ota lint --fix [--services <service_id>...]" description="Automatically correct formatting mistakes and ensure that all declarations are standardised" example="npx ota lint --fix" />}}

{{< refItem name="ota lint --modified" description="Run ota lint only on files that have been modified in Git" example="npx ota lint --modified" />}}

## Validating metadata file

{{< refItem name="ota validate metadata" description="Check that the metadata file structure is valid" example="npx ota validate metadata" />}}

## Publishing dataset

{{< refItem name="ota dataset [--file <filename>]" description="Export the versions dataset into a ZIP file, stored in the directory defined by `dataset.storagePath` in the configuration (`./data/datasets` by default) alongside a `metadata.json` file describing it. The file name defaults to the dataset title, defined in the configuration, followed by the current date. Only the latest dataset is kept: previous archives in that directory are deleted." example="npx ota dataset --file dataset.zip" />}}

The latest dataset is exposed by the [Collection API]({{< relref "api/collection" >}}).

The [dataset publisher](#publishing-datasets-to-platforms) module publishes it to GitHub or GitLab releases and to data.gouv.fr. The engine can also publish it itself, which the dataset publisher replaces:

{{< refItem name="ota dataset --publish [--file <filename>]" description="Export and publish dataset to all configured platforms" example="npx ota dataset --publish" />}}

The dataset can be published to multiple platforms simultaneously:

- **GitHub releases**: Requires `OTA_ENGINE_GITHUB_TOKEN` environment variable
- **GitLab releases**: Requires `OTA_ENGINE_GITLAB_RELEASES_TOKEN` environment variable (used only if GitHub token is not configured)
- **data.gouv.fr**: Requires `OTA_ENGINE_DATAGOUV_API_KEY` environment variable. To set up data.gouv.fr publishing, see the options of the [`dataset.datagouv`]({{< relref "collections/reference/configuration#datagouvfr-publishing" >}}) configuration entry.

These environment variables can be defined in a [`.env` file]({{< relref "collections/reference/environment-variables" >}}).

> **Note**: If both GitHub and GitLab tokens are configured, GitHub takes precedence. data.gouv.fr can be used alongside either GitHub or GitLab.

To export, and optionally publish, the dataset on the schedule defined by `dataset.publishingSchedule` in the configuration:

{{< refItem name="ota dataset --schedule [--publish] [--file <filename>]" description="Export, and optionally publish, the dataset on the schedule defined in the configuration" example="npx ota dataset --schedule --publish" />}}

> **Note**: The `--remove-local-copy` option was removed in engine v16, as the local copy is now the reference dataset served by the Collection API. Remove it from the `dataset:schedule` script of the collection `package.json`, otherwise the command fails with an unknown option error.

## Exposing the collection API

{{< refItem name="ota serve" description="Start the collection Web API server. The Web API will be available under `<http://localhost>:<port>/<basePath>/<apiVersion>/<resource>`. The server port and base path are defined in the configuration." example="npx ota serve" />}}

## Reporting tracking failures

Once the [issue reporter]({{< relref "collections/how-to/report-tracking-failures" >}}) module is installed as a dependency within a collection, the `ota-issue-reporter` command is available.

{{< refItem name="ota-issue-reporter sync" description="Synchronize the issues of the declarations repository with the tracking results of the latest completed tracking run served by the Collection API, then exit. The forge, the repositories and the Collection API are defined in the configuration." example="npx ota-issue-reporter sync" />}}

{{< refItem name="ota-issue-reporter sync --schedule" description="Keep running and synchronize the issues at every new completed tracking run, checking for one on the schedule defined in the configuration." example="npx ota-issue-reporter sync --schedule" />}}

## Publishing datasets to platforms

Once the [dataset publisher]({{< relref "collections/how-to/publish-datasets" >}}) module is installed as a dependency within a collection, the `ota-dataset-publisher` command is available.

{{< refItem name="ota-dataset-publisher publish" description="Publish the latest dataset served by the Collection API to the configured platforms that do not hold it yet, then exit, with an error status if a platform failed." example="npx ota-dataset-publisher publish" />}}

{{< refItem name="ota-dataset-publisher publish --schedule" description="Keep running: publish the latest dataset right away, then check for a new one on the schedule defined in the configuration, retrying the platforms that failed." example="npx ota-dataset-publisher publish --schedule" />}}
