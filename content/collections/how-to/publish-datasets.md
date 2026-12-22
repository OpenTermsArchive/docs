---
title: Publish datasets
weight: 6
aliases:
  - /collections/how-to/publish-to-datagouv/
---

# How to publish datasets

The [dataset publisher](https://github.com/OpenTermsArchive/dataset-publisher) module publishes the datasets of a collection to GitHub or GitLab releases and to [data.gouv.fr](https://www.data.gouv.fr/). It reads the latest dataset that the engine generates with [`ota dataset`]({{< relref "api/cli#exporting-dataset" >}}) and exposes through the [Collection API]({{< relref "api/collection" >}}), and publishes it to the platforms that do not hold it yet.

## Prerequisites

Before starting, ensure you have:

- An engine of version 16.0.0 or later, generating datasets with `ota dataset --schedule`, and its Collection API running
- For GitHub or GitLab, a token of an account allowed to create releases in the versions repository
- For data.gouv.fr, an API key of an account that can create datasets in an organization or update an existing dataset

## Install the module

1. Add the module to the dependencies of the collection, at its root, next to the engine:

   ```shell
   npm install @opentermsarchive/dataset-publisher
   ```

2. Add the following scripts to the `package.json` of the collection:

   ```json
   {
     "scripts": {
       "dataset-publisher": "ota-dataset-publisher publish",
       "dataset-publisher:schedule": "npm run dataset-publisher -- --schedule"
     }
   }
   ```

3. Configure the module in the `config/production.json` of the collection, with the URL of the Collection API and the options of the [platforms](#configure-the-platforms). All options are detailed in the [configuration reference]({{< relref "collections/reference/configuration#dataset-publisher" >}}):

   ```json
   {
     "@opentermsarchive/dataset-publisher": {
       "collectionApi": {
         "url": "http://127.0.0.1:3000/collection-api/v1"
       }
     }
   }
   ```

4. Add the module to the `pm2.config.cjs` of the collection so that it runs alongside the engine:

   ```js
   {
     name: 'ota-dataset-publisher',
     script: 'npm',
     args: 'run dataset-publisher:schedule',
     min_uptime: '10s',
     max_restarts: 10,
     restart_delay: 60 * 60 * 1000, // likely related to a platform availability problem that will take some time to be fixed
     exponential_backoff_restart_delay: true,
     log_date_format: "YYYY-MM-DDTHH:mm:ssZ"
   }
   ```

## Configure the platforms

The module publishes to each platform whose token is provided in the `.env` file of the collection, see the [environment variables reference]({{< relref "collections/reference/environment-variables#dataset-publisher" >}}).

Whatever the platforms, set `versionsRepositoryURL` to the URL of the versions repository: the GitHub or GitLab releases are created in it, and the release notes and the data.gouv.fr description link to it.

### GitHub or GitLab releases

Provide the token as `OTA_DATASET_PUBLISHER_GITHUB_TOKEN` or `OTA_DATASET_PUBLISHER_GITLAB_TOKEN`. On GitLab, also set `gitlab.apiBaseURL`:

```json
{
  "@opentermsarchive/dataset-publisher": {
    "versionsRepositoryURL": "https://gitlab.com/<organization>/<collection_id>-versions",
    "gitlab": {
      "apiBaseURL": "https://gitlab.com/api/v4"
    }
  }
}
```

### data.gouv.fr

Set either `datagouv.organizationIdOrSlug`, for the module to create the dataset in an organization, or `datagouv.datasetId`, to update an existing dataset, and `datagouv.frequency` to how often the engine generates a dataset. Provide the API key as `OTA_DATASET_PUBLISHER_DATAGOUV_API_KEY`:

```json
{
  "@opentermsarchive/dataset-publisher": {
    "versionsRepositoryURL": "https://github.com/<organization>/<collection_id>-versions",
    "datagouv": {
      "organizationIdOrSlug": "open-terms-archive",
      "frequency": "weekly"
    }
  }
}
```

To try the configuration on [demo.data.gouv.fr](https://demo.data.gouv.fr/) first, add `"useDemo": true` to the `datagouv` entry.

## Publish datasets

To check the configuration, publish the latest dataset once with `npm run dataset-publisher`. Once deployed, `npm run dataset-publisher:schedule` publishes it right away, then checks for a new one every hour by default. The module refuses to start if its configuration is incomplete or if the Collection API cannot be reached, so that a misconfiguration is noticed on deployment; with `logger.sendMailOnError`, the reason is sent by email, as the publication errors are. See the [command line interface reference]({{< relref "api/cli#publishing-datasets-to-platforms" >}}).

Before sending a dataset, the module downloads its archive, which may weigh hundreds of megabytes, to the temporary directory of the system. On Debian 13 and later, `/tmp` is held in memory and limited to half of the RAM by default: set `TMPDIR` in the `.env` file of the collection to a directory on disk, such as `TMPDIR=/var/tmp`.

## Migrate from the engine publishing

Up to engine v17 included, the engine published the dataset itself when `ota dataset` ran with the `--publish` option. From v18, this option only logs a warning and the dataset is generated without being published. To avoid any interruption, migrate the collection before upgrading, with any engine from version 16.0.0:

1. Install the module as described above.
2. In the same change, remove `--publish` from the `dataset:schedule` script of the `package.json`, so that an engine older than 18.0.0 does not publish the dataset a second time.
3. From `@opentermsarchive/engine.dataset` to `@opentermsarchive/dataset-publisher`, move `datagouv`, move `apiBaseURL` to `gitlab.apiBaseURL`, and copy `versionsRepositoryURL`, which the engine still uses. Keep the other entries in the engine configuration.
4. In the `.env` file, rename `OTA_ENGINE_GITHUB_TOKEN`, `OTA_ENGINE_GITLAB_RELEASES_TOKEN` and `OTA_ENGINE_DATAGOUV_API_KEY` to `OTA_DATASET_PUBLISHER_GITHUB_TOKEN`, `OTA_DATASET_PUBLISHER_GITLAB_TOKEN` and `OTA_DATASET_PUBLISHER_DATAGOUV_API_KEY`. With an engine older than 17.0.0, keep `OTA_ENGINE_GITHUB_TOKEN` as well, as its reporter still uses it.

The datasets already published by the engine are not published again.
