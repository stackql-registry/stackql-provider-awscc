---
title: data_sources
hide_title: false
hide_table_of_contents: false
keywords:
  - data_sources
  - datazone
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the data_sources resource in the awscc datazone service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>data_source</code> resource or lists <code>data_sources</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>data_sources</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>A data source is used to import technical metadata of assets (data) from the source databases or data warehouses into Amazon DataZone.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.datazone.data_sources" /></td></tr>
</tbody>
</table>

## Fields
<Tabs
    defaultValue="get"
    values={[
        { label: 'get (all properties)', value: 'get' },
        { label: 'list (identifiers only)', value: 'list' }
    ]}
>
<TabItem value="get">

<SchemaTable fields={[
  {
    "name": "asset_forms_input",
    "type": "array",
    "description": "The metadata forms that are to be attached to the assets that this data source works with.",
    "children": [
      {
        "name": "form_name",
        "type": "string",
        "description": "The name of the metadata form."
      },
      {
        "name": "type_identifier",
        "type": "string",
        "description": "The ID of the metadata form type."
      },
      {
        "name": "type_revision",
        "type": "string",
        "description": "The revision of the metadata form type."
      },
      {
        "name": "content",
        "type": "string",
        "description": "The content of the metadata form."
      }
    ]
  },
  {
    "name": "connection_id",
    "type": "string",
    "description": "The unique identifier of a connection used to fetch relevant parameters from connection during Datasource run"
  },
  {
    "name": "connection_identifier",
    "type": "string",
    "description": "The unique identifier of a connection used to fetch relevant parameters from connection during Datasource run"
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "The timestamp of when the data source was created."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of the data source."
  },
  {
    "name": "domain_id",
    "type": "string",
    "description": "The ID of the Amazon DataZone domain where the data source is created."
  },
  {
    "name": "domain_identifier",
    "type": "string",
    "description": "The ID of the Amazon DataZone domain where the data source is created."
  },
  {
    "name": "enable_setting",
    "type": "string",
    "description": "Specifies whether the data source is enabled."
  },
  {
    "name": "environment_id",
    "type": "string",
    "description": "The unique identifier of the Amazon DataZone environment to which the data source publishes assets."
  },
  {
    "name": "environment_identifier",
    "type": "string",
    "description": "The unique identifier of the Amazon DataZone environment to which the data source publishes assets."
  },
  {
    "name": "id",
    "type": "string",
    "description": "The unique identifier of the data source."
  },
  {
    "name": "configuration",
    "type": "object",
    "description": "Configuration of the data source. It can be set to either glueRunConfiguration or redshiftRunConfiguration."
  },
  {
    "name": "last_run_asset_count",
    "type": "number",
    "description": "The number of assets created by the data source during its last run."
  },
  {
    "name": "last_run_at",
    "type": "string",
    "description": "The timestamp that specifies when the data source was last run."
  },
  {
    "name": "last_run_status",
    "type": "string",
    "description": "The status of the last run of this data source."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of the data source."
  },
  {
    "name": "project_id",
    "type": "string",
    "description": "The ID of the Amazon DataZone project to which the data source is added."
  },
  {
    "name": "project_identifier",
    "type": "string",
    "description": "The identifier of the Amazon DataZone project in which you want to add the data source."
  },
  {
    "name": "publish_on_import",
    "type": "boolean",
    "description": "Specifies whether the assets that this data source creates in the inventory are to be also automatically published to the catalog."
  },
  {
    "name": "recommendation",
    "type": "object",
    "description": "Specifies whether the business name generation is to be enabled for this data source.",
    "children": [
      {
        "name": "enable_business_name_generation",
        "type": "boolean",
        "description": "Specifies whether automatic business name generation is to be enabled or not as part of the recommendation configuration."
      }
    ]
  },
  {
    "name": "schedule",
    "type": "object",
    "description": "The schedule of the data source runs.",
    "children": [
      {
        "name": "timezone",
        "type": "string",
        "description": "The timezone of the data source run."
      },
      {
        "name": "schedule",
        "type": "string",
        "description": "The schedule of the data source runs."
      }
    ]
  },
  {
    "name": "status",
    "type": "string",
    "description": "The status of the data source."
  },
  {
    "name": "type",
    "type": "string",
    "description": "The type of the data source."
  },
  {
    "name": "updated_at",
    "type": "string",
    "description": "The timestamp of when this data source was updated."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
<TabItem value="list">

<SchemaTable fields={[
  {
    "name": "domain_id",
    "type": "string",
    "description": "The ID of the Amazon DataZone domain where the data source is created."
  },
  {
    "name": "id",
    "type": "string",
    "description": "The unique identifier of the data source."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-datazone-datasource.html"><code>AWS::DataZone::DataSource</code></a>.

## Methods

<table>
<tbody>
  <tr>
    <th>Name</th>
    <th>Resource</th>
    <th>Accessible by</th>
    <th>Required Params</th>
  </tr>
  <tr>
    <td><CopyableCode code="create_resource" /></td>
    <td><code>data_sources</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, DomainIdentifier, ProjectIdentifier, Type, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>data_sources</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>data_sources</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>data_sources_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>data_sources</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get (all properties)', value: 'get' },
        { label: 'list (identifiers only)', value: 'list' }
    ]}
>
<TabItem value="get">

Gets all properties from an individual <code>data_source</code>.
```sql
SELECT
  region,
  asset_forms_input,
  connection_id,
  connection_identifier,
  created_at,
  description,
  domain_id,
  domain_identifier,
  enable_setting,
  environment_id,
  environment_identifier,
  id,
  configuration,
  last_run_asset_count,
  last_run_at,
  last_run_status,
  name,
  project_id,
  project_identifier,
  publish_on_import,
  recommendation,
  schedule,
  status,
  type,
  updated_at
FROM awscc.datazone.data_sources
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ domain_id }}|{{ id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>data_sources</code> in a region.
```sql
SELECT
  region,
  domain_id,
  id
FROM awscc.datazone.data_sources_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>data_source</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

<Tabs
    defaultValue="required"
    values={[
      { label: 'Required Properties', value: 'required', },
      { label: 'All Properties', value: 'all', },
      { label: 'Manifest', value: 'manifest', },
    ]
}>
<TabItem value="required">

```sql
/*+ create */
INSERT INTO awscc.datazone.data_sources (
  DomainIdentifier,
  Name,
  ProjectIdentifier,
  Type,
  region
)
SELECT
  '{{ domain_identifier }}',
  '{{ name }}',
  '{{ project_identifier }}',
  '{{ type }}',
  '{{ region }}'
RETURNING
  ErrorCode,
  EventTime,
  Identifier,
  Operation,
  OperationStatus,
  RequestToken,
  ResourceModel,
  RetryAfter,
  StatusMessage,
  TypeName
;
```
</TabItem>
<TabItem value="all">

```sql
/*+ create */
INSERT INTO awscc.datazone.data_sources (
  AssetFormsInput,
  ConnectionIdentifier,
  Description,
  DomainIdentifier,
  EnableSetting,
  EnvironmentIdentifier,
  Configuration,
  Name,
  ProjectIdentifier,
  PublishOnImport,
  Recommendation,
  Schedule,
  Type,
  region
)
SELECT
  '{{ asset_forms_input }}',
  '{{ connection_identifier }}',
  '{{ description }}',
  '{{ domain_identifier }}',
  '{{ enable_setting }}',
  '{{ environment_identifier }}',
  '{{ configuration }}',
  '{{ name }}',
  '{{ project_identifier }}',
  '{{ publish_on_import }}',
  '{{ recommendation }}',
  '{{ schedule }}',
  '{{ type }}',
  '{{ region }}'
RETURNING
  ErrorCode,
  EventTime,
  Identifier,
  Operation,
  OperationStatus,
  RequestToken,
  ResourceModel,
  RetryAfter,
  StatusMessage,
  TypeName
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`version: 1
name: stack name
description: stack description
providers:
  - aws
globals:
  - name: region
    value: '{{ vars.AWS_REGION }}'
resources:
  - name: data_source
    props:
      - name: asset_forms_input
        value:
          - form_name: '{{ form_name }}'
            type_identifier: '{{ type_identifier }}'
            type_revision: '{{ type_revision }}'
            content: '{{ content }}'
      - name: connection_identifier
        value: '{{ connection_identifier }}'
      - name: description
        value: '{{ description }}'
      - name: domain_identifier
        value: '{{ domain_identifier }}'
      - name: enable_setting
        value: '{{ enable_setting }}'
      - name: environment_identifier
        value: '{{ environment_identifier }}'
      - name: configuration
        value: null
      - name: name
        value: '{{ name }}'
      - name: project_identifier
        value: '{{ project_identifier }}'
      - name: publish_on_import
        value: '{{ publish_on_import }}'
      - name: recommendation
        value:
          enable_business_name_generation: '{{ enable_business_name_generation }}'
      - name: schedule
        value:
          timezone: '{{ timezone }}'
          schedule: '{{ schedule }}'
      - name: type
        value: '{{ type }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>data_source</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.datazone.data_sources
SET PatchDocument = string('{{ {
    "AssetFormsInput": asset_forms_input,
    "Description": description,
    "EnableSetting": enable_setting,
    "Configuration": configuration,
    "Name": name,
    "PublishOnImport": publish_on_import,
    "Recommendation": recommendation,
    "Schedule": schedule
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ domain_id }}|{{ id }}'
RETURNING
  ErrorCode,
  EventTime,
  Identifier,
  Operation,
  OperationStatus,
  RequestToken,
  ResourceModel,
  RetryAfter,
  StatusMessage,
  TypeName
;
```


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.datazone.data_sources
WHERE
  Identifier = '{{ domain_id }}|{{ id }}' AND
  region = '{{ region }}'
RETURNING
  ErrorCode,
  EventTime,
  Identifier,
  Operation,
  OperationStatus,
  RequestToken,
  ResourceModel,
  RetryAfter,
  StatusMessage,
  TypeName
;
```


## Additional Parameters

Mutable resources in the Cloud Control provider support additional optional parameters which can be supplied with `INSERT`, `UPDATE`, or `DELETE` operations. These include:

| Parameter | Description |
|-----------|-------------|
| <CopyableCode code="ClientToken" /> | <details><summary>A unique identifier to ensure the idempotency of the resource request.</summary>This allows the provider to accurately distinguish between retries and new requests.<br />A client token is valid for 36 hours once used.<br />After that, a resource request with the same client token is treated as a new request.<br />If you do not specify a client token, one is generated for inclusion in the request.</details> |
| <CopyableCode code="RoleArn" /> | <details><summary>The ARN of the IAM role used to perform this resource operation.</summary>The role specified must have the permissions required for this operation.<br />If you do not specify a role, a temporary session is created using your AWS user credentials.</details> |
| <CopyableCode code="TypeVersionId" /> | <details><summary>For private resource types, the type version to use in this resource operation.</summary>If you do not specify a resource version, the default version is used.</details> |

## Permissions

To operate on the <code>data_sources</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Update', value: 'update', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
datazone:CreateDataSource,
iam:PassRole,
datazone:GetDataSource,
datazone:DeleteDataSource
```

</TabItem>
<TabItem value="read">

```json
datazone:GetDataSource
```

</TabItem>
<TabItem value="update">

```json
datazone:UpdateDataSource,
datazone:GetDataSource,
datazone:DeleteDataSource
```

</TabItem>
<TabItem value="delete">

```json
datazone:DeleteDataSource,
datazone:GetDataSource
```

</TabItem>
<TabItem value="list">

```json
datazone:ListDataSources
```

</TabItem>
</Tabs>