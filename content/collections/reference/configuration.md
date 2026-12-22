---
title: Configuration
weight: 3
---

# Configuration options

This reference documentation details all available configuration options that can be specified in a collection's configuration file to configure the Open Terms Archive engine, under the `@opentermsarchive/engine` key, the [issue reporter]({{< relref "collections/how-to/report-tracking-failures" >}}), under the `@opentermsarchive/issue-reporter` key, and the [dataset publisher]({{< relref "collections/how-to/publish-datasets" >}}), under the `@opentermsarchive/dataset-publisher` key.

As an example, see the [production configuration file](https://github.com/OpenTermsArchive/demo-declarations/blob/main/config/production.json) of the [Demo collection](https://github.com/OpenTermsArchive/demo-declarations).

## Options

{{< refItem
    name="trackingSchedule"
    type="string"
    description="Defines how often the engine should check for changes in terms. Uses standard cron syntax to set the schedule. By default, it runs every 12 hours at minute 30."
    default="30 */12 * * *"
/>}}

{{< refItem
    name="collectionPath"
    type="string"
    description="Path to the collection's directory containing declarations directory and metadata file, relative to the engine execution location"
    example="../collections/demo-declarations"
    default="./"
/>}}

### Recorder

The recorder section manages how versions and snapshots of terms are stored, supporting multiple storage backends.

{{< refItem
    name="recorder.versions.storage"
    type="object"
    description="Configuration for storing versions. Supports Git and MongoDB. See [Storage Repositories](#storage-repositories) for more information."
/>}}

{{< refItem
    name="recorder.snapshots.storage"
    type="object"
    description="Configuration for storing snapshots. Supports Git and MongoDB. See [Storage Repositories](#storage-repositories) for more information."
/>}}

### Tracking results

The tracking results section configures the repository in which the engine records the tracking status of each terms and the lifecycle of each tracking run. Tracking results are recorded by default; set `tracking-results` to `null` to disable them. To publish them, see [how to create the tracking results repository]({{< relref "collections/how-to/create-repositories#create-tracking-results-repository" >}}).

{{< refItem
    name="tracking-results.storage.type"
    type="string"
    description="Type of storage backend. Only Git is supported, as its history is what makes tracking results tamper-evident."
    default="git"
    allowedValues="git"
/>}}

{{< refItem
    name="tracking-results.storage.git.path"
    type="string"
    description="Path to the tracking results repository."
    default="./data/tracking-results"
/>}}

{{< refItem
    name="tracking-results.storage.git.publish"
    type="boolean"
    description="Set to `true` to push the tracking results to the `origin` remote of the repository at the end of each tracking run. Unlike versions and snapshots, tracking results are not published by default in production."
    default="false"
/>}}

{{< refItem
    name="tracking-results.storage.git.author.name"
    type="string"
    description="Author name for changes."
    default="Open Terms Archive Bot"
/>}}

{{< refItem
    name="tracking-results.storage.git.author.email"
    type="string"
    description="Author email for changes."
    default="bot@opentermsarchive.org"
/>}}

### Fetcher

The fetcher section configures how the engine retrieves documents from the web.

{{< refItem
    name="fetcher.waitForElementsTimeout"
    type="number"
    description="Maximum wait time for elements to appear in a page (milliseconds)."
    default="10000"
/>}}

{{< refItem
    name="fetcher.navigationTimeout"
    type="number"
    description="Maximum wait time for a page to load (milliseconds)."
    default="30000"
/>}}

{{< refItem
    name="fetcher.language"
    type="string"
    description="Comma-separated priority list of language tags used for the `Accept-Language` request header and the browser language, e.g. `en` or `en-IE,en-GB,en`. Quality factors (`;q=…`) are not supported."
    default="en"
/>}}

### Logger

The logger section configures logging and error notification settings.

{{< refItem
    name="logger.smtp.host"
    type="string"
    description="SMTP server hostname."
/>}}

{{< refItem
    name="logger.smtp.port"
    type="number"
    description="SMTP server port."
/>}}

{{< refItem
    name="logger.smtp.username"
    type="string"
    description="Username for SMTP server authentication."
/>}}

{{< refItem
    name="logger.sendMailOnError.to"
    type="string"
    description="Email address for error notifications."
    example="admin@example.com"
/>}}

{{< refItem
    name="logger.sendMailOnError.from"
    type="string"
    description="Sender email address for error notifications."
    example="noreply@example.com"
/>}}

{{< refItem
    name="logger.sendMailOnError.sendWarnings"
    type="boolean"
    description="Set to true to also send email in case of warning."
    default="false"
/>}}

{{< refItem
    name="logger.timestampPrefix"
    type="boolean"
    description="Set to false to avoid duplicate timestamps if logs are managed by a process manager."
    default="true"
/>}}

### Dataset

The dataset section configures how datasets are generated, stored and published. The latest generated dataset is stored locally and exposed through the [Collection API]({{< relref "api/collection" >}}), from which the [dataset publisher]({{< relref "collections/how-to/publish-datasets" >}}) publishes it. The engine can also publish it itself to GitHub releases, GitLab releases, and/or data.gouv.fr with the `--publish` option of `ota dataset`, which the dataset publisher replaces. If both GitHub and GitLab tokens are configured, GitHub takes precedence.

{{< refItem
    name="dataset.title"
    type="string"
    description="Title of the dataset."
    example="Contrib collection dataset"
    required=true
/>}}

{{< refItem
    name="dataset.versionsRepositoryURL"
    type="string"
    description="URL of the versions repository, linked from the README of the dataset, and in which the releases are created when the engine publishes the dataset with `--publish`."
    example="https://github.com/OpenTermsArchive/contrib-versions"
    required=true
/>}}

{{< refItem
    name="dataset.exportSchedule"
    type="string"
    description="Cron expression for dataset generation, and publishing when run with `--publish`. By default, it runs every Monday at 8:30 AM. If publishing to data.gouv.fr, remember to update the `datagouv.frequency` entry to match the actual generation frequency. Named `dataset.publishingSchedule` before engine v18."
    default="30 8 * * MON"
/>}}

{{< refItem
    name="dataset.storagePath"
    type="string"
    description="Path to the directory where the latest generated dataset archive is stored, alongside a `metadata.json` file describing it. This directory is managed by the engine, which deletes any `.zip` archive it does not reference at each generation, so it must not be shared with other files. Its content is exposed by the Collection API."
    default="./data/datasets"
/>}}

#### data.gouv.fr publishing

The data.gouv.fr section configures publishing to the French government's open data platform when the engine publishes the dataset with `--publish`. Either `datasetId` or `organizationIdOrSlug` must be configured.

{{< refItem
    name="dataset.datagouv.datasetId"
    type="string"
    description="ID of an existing dataset on data.gouv.fr. Use this to publish to an existing dataset. Either this or `organizationIdOrSlug` is required."
    example="6914a64b17a0a91bb0a61222"
    required=true
/>}}

{{< refItem
    name="dataset.datagouv.organizationIdOrSlug"
    type="string"
    description="ID or slug of the organization on data.gouv.fr. Use this to automatically create and publish a dataset. The dataset will be created with the title from `dataset.title` if it doesn't exist. Either this or `datasetId` is required."
    example="open-terms-archive"
    required=true
/>}}

{{< refItem
    name="dataset.datagouv.frequency"
    type="string"
    description="Update frequency of the dataset. Used when creating or updating a dataset on data.gouv.fr. See [data.gouv.fr API](https://www.data.gouv.fr/api/1/datasets/frequencies/) for all allowed values."
    example="weekly"
    required=true
/>}}

{{< refItem
    name="dataset.datagouv.useDemo"
    type="boolean"
    description="Set to `true` to use the demo.data.gouv.fr environment for testing."
    default="false"
/>}}

### Collection API

The collection API section sets the parameters for the API server.

{{< refItem
    name="collection-api.api.port"
    type="number"
    description="Port number for the API server."
    example="8080"
    required=true
/>}}

{{< refItem
    name="collection-api.api.basePath"
    type="string"
    description="Base path for API endpoints."
    example="/collection-api"
    required=true
/>}}

{{< refItem
    name="collection-api.feed.limit"
    type="number"
    description="Maximum number of entries returned by feed endpoints."
    default="100"
/>}}

{{< refItem
    name="collection-api.feed.versionUrlTemplate"
    type="string"
    description="Template for the `alternate` link of feed entries. `%VERSION_ID` will be replaced with the actual version ID."
    example="https://github.com/OpenTermsArchive/demo-versions/commit/%VERSION_ID"
/>}}

---

## Storage Repositories

The storage repositories section set the parameters for supported backends for storing versions and snapshots, supporting Git and MongoDB.

{{< refItem
    name="storage.type"
    type="string"
    description="Type of storage backend."
    default="git"
    allowedValues="git, mongo"
/>}}

### Git

The Git storage configuration allows to store versions in a Git repository.

{{< refItem
    name="storage.git.path"
    type="string"
    description="Path to the versions database directory."
    default="./data/versions"
/>}}

{{< refItem
    name="storage.git.publish"
    type="boolean"
    description="Boolean to push changes to the origin."
    default="false"
/>}}

{{< refItem
    name="storage.git.snapshotIdentiferTemplate"
    type="string"
    description="Template for snapshot ID reference. `%SNAPSHOT_ID` will be replaced with the actual snapshot ID."
    default="./data/snapshots/%SNAPSHOT_ID"
/>}}

{{< refItem
    name="storage.git.author.name"
    type="string"
    description="Author name for changes."
    default="Open Terms Archive Bot"
/>}}

{{< refItem
    name="storage.git.author.email"
    type="string"
    description="Author email for changes."
    default="bot@opentermsarchive.org"
/>}}

### MongoDB

The MongoDB storage configuration allows to store versions in a MongoDB database.

{{< refItem
    name="storage.mongo.connectionURI"
    type="string"
    description="MongoDB connection URI."
    default="mongodb://127.0.0.1:27017"
/>}}

{{< refItem
    name="storage.mongo.database"
    type="string"
    description="Database name."
    default="open-terms-archive"
/>}}

{{< refItem
    name="storage.mongo.collection"
    type="string"
    description="Collection name."
    default="snapshots"
/>}}

## Issue reporter

The following options configure the [issue reporter]({{< relref "collections/how-to/report-tracking-failures" >}}), under the `@opentermsarchive/issue-reporter` key of the configuration file.

{{< refItem
    anchorPrefix="issue-reporter"
    name="type"
    type="string"
    description="Type of forge hosting the declarations repository."
    example="github"
    allowedValues="github, gitlab"
    required=true
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="repositories.declarations"
    type="string"
    description="Repository hosting the declarations, in which the issues are created, in the `<owner>/<repo>` format."
    example="OpenTermsArchive/demo-declarations"
    required=true
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="repositories.versions"
    type="string"
    description="Repository hosting the versions, to link the latest version of the terms from the issues."
    example="OpenTermsArchive/demo-versions"
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="repositories.snapshots"
    type="string"
    description="Repository hosting the snapshots, to link the latest snapshots of the terms from the issues."
    example="OpenTermsArchive/demo-snapshots"
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="baseURL"
    type="string"
    description="Base URL of the GitLab instance (if applicable)."
    default="https://gitlab.com"
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="apiBaseURL"
    type="string"
    description="Base URL of the API of the GitLab instance (if applicable)."
    default="https://gitlab.com/api/v4"
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="collectionApi.url"
    type="string"
    description="URL of the Collection API of the collection, including its base path and version."
    example="http://127.0.0.1:3000/collection-api/v1"
    required=true
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="schedule"
    type="string"
    description="Cron expression of the checks for a new completed tracking run, when run with `--schedule`."
    default="*/15 * * * *"
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="logger.timestampPrefix"
    type="boolean"
    description="Prefix log lines with a timestamp."
    default="true"
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="logger.sendMailOnError"
    type="object"
    description="Set to `{ \"to\": \"<recipient>\", \"from\": \"<sender>\" }` to send errors by email, which requires the `logger.smtp` entries and the `OTA_ISSUE_REPORTER_SMTP_PASSWORD` environment variable."
    default="false"
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="logger.smtp.host"
    type="string"
    description="SMTP server sending the error emails."
    example="smtp-relay.brevo.com"
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="logger.smtp.port"
    type="number"
    description="Port of the SMTP server."
    example="587"
/>}}

{{< refItem
    anchorPrefix="issue-reporter"
    name="logger.smtp.username"
    type="string"
    description="Username on the SMTP server."
    example="admin@opentermsarchive.org"
/>}}

## Dataset publisher

The following options configure the [dataset publisher]({{< relref "collections/how-to/publish-datasets" >}}), under the `@opentermsarchive/dataset-publisher` key of the configuration file.

{{< refItem
    anchorPrefix="dataset-publisher"
    name="collectionApi.url"
    type="string"
    description="URL of the Collection API of the collection, including its base path and version."
    example="http://127.0.0.1:3000/collection-api/v1"
    required=true
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="versionsRepositoryURL"
    type="string"
    description="URL of the versions repository, in which the GitHub or GitLab releases are created, and to which the release notes and the data.gouv.fr description link."
    example="https://github.com/OpenTermsArchive/demo-versions"
    required=true
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="gitlab.apiBaseURL"
    type="string"
    description="Base URL of the API of the GitLab instance hosting the versions repository."
    example="https://gitlab.com/api/v4"
    required="for GitLab"
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="datagouv.organizationIdOrSlug"
    type="string"
    description="ID or slug of the organization on data.gouv.fr, in which the dataset is created if it does not exist. The dataset is looked up by the `dataset.title` of the engine configuration. Either this or `datagouv.datasetId` is required."
    example="open-terms-archive"
    required="for data.gouv.fr"
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="datagouv.datasetId"
    type="string"
    description="ID of an existing dataset on data.gouv.fr. Either this or `datagouv.organizationIdOrSlug` is required."
    example="6914a64b17a0a91bb0a61222"
    required="for data.gouv.fr"
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="datagouv.frequency"
    type="string"
    description="Update frequency of the dataset on data.gouv.fr, matching the `dataset.exportSchedule` of the engine. See the [data.gouv.fr API](https://www.data.gouv.fr/api/1/datasets/frequencies/) for all allowed values."
    example="weekly"
    required="for data.gouv.fr"
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="datagouv.useDemo"
    type="boolean"
    description="Set to `true` to use the demo.data.gouv.fr environment for testing."
    default="false"
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="schedule"
    type="string"
    description="Cron expression of the checks for a new dataset to publish, when run with `--schedule`."
    default="0 * * * *"
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="logger.timestampPrefix"
    type="boolean"
    description="Prefix log lines with a timestamp."
    default="true"
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="logger.sendMailOnError"
    type="object"
    description="Set to `{ \"to\": \"<recipient>\", \"from\": \"<sender>\" }` to send errors by email, including a refusal to start, which requires the `logger.smtp` entries and the `OTA_DATASET_PUBLISHER_SMTP_PASSWORD` environment variable."
    default="false"
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="logger.smtp.host"
    type="string"
    description="SMTP server sending the error emails."
    example="smtp-relay.brevo.com"
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="logger.smtp.port"
    type="number"
    description="Port of the SMTP server."
    example="587"
/>}}

{{< refItem
    anchorPrefix="dataset-publisher"
    name="logger.smtp.username"
    type="string"
    description="Username on the SMTP server."
    example="admin@opentermsarchive.org"
/>}}
