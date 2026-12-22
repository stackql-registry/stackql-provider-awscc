---
title: workspaces_pools
hide_title: false
hide_table_of_contents: false
keywords:
  - workspaces_pools
  - workspaces
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the workspaces_pools resource in the awscc workspaces service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>workspaces_pool</code> resource or lists <code>workspaces_pools</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>workspaces_pools</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::WorkSpaces::WorkspacesPool</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.workspaces.workspaces_pools" /></td></tr>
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
    "name": "pool_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "pool_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "capacity",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "desired_user_sessions",
        "type": "integer",
        "description": ""
      }
    ]
  },
  {
    "name": "pool_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "description",
    "type": "string",
    "description": ""
  },
  {
    "name": "created_at",
    "type": "string",
    "description": ""
  },
  {
    "name": "bundle_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "directory_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "application_settings",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "status",
        "type": "string",
        "description": ""
      },
      {
        "name": "settings_group",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "timeout_settings",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "disconnect_timeout_in_seconds",
        "type": "integer",
        "description": ""
      },
      {
        "name": "idle_disconnect_timeout_in_seconds",
        "type": "integer",
        "description": ""
      },
      {
        "name": "max_user_duration_in_seconds",
        "type": "integer",
        "description": ""
      }
    ]
  },
  {
    "name": "running_mode",
    "type": "string",
    "description": ""
  },
  {
    "name": "tags",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": ""
      },
      {
        "name": "value",
        "type": "string",
        "description": ""
      }
    ]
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
    "name": "pool_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-workspaces-workspacespool.html"><code>AWS::WorkSpaces::WorkspacesPool</code></a>.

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
    <td><code>workspaces_pools</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="PoolName, BundleId, DirectoryId, Capacity, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>workspaces_pools</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>workspaces_pools</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>workspaces_pools_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>workspaces_pools</code></td>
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

Gets all properties from an individual <code>workspaces_pool</code>.
```sql
SELECT
  region,
  pool_id,
  pool_arn,
  capacity,
  pool_name,
  description,
  created_at,
  bundle_id,
  directory_id,
  application_settings,
  timeout_settings,
  running_mode,
  tags
FROM awscc.workspaces.workspaces_pools
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ pool_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>workspaces_pools</code> in a region.
```sql
SELECT
  region,
  pool_id
FROM awscc.workspaces.workspaces_pools_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>workspaces_pool</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.workspaces.workspaces_pools (
  Capacity,
  PoolName,
  BundleId,
  DirectoryId,
  region
)
SELECT
  '{{ capacity }}',
  '{{ pool_name }}',
  '{{ bundle_id }}',
  '{{ directory_id }}',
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
INSERT INTO awscc.workspaces.workspaces_pools (
  Capacity,
  PoolName,
  Description,
  BundleId,
  DirectoryId,
  ApplicationSettings,
  TimeoutSettings,
  RunningMode,
  Tags,
  region
)
SELECT
  '{{ capacity }}',
  '{{ pool_name }}',
  '{{ description }}',
  '{{ bundle_id }}',
  '{{ directory_id }}',
  '{{ application_settings }}',
  '{{ timeout_settings }}',
  '{{ running_mode }}',
  '{{ tags }}',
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
  - name: workspaces_pool
    props:
      - name: capacity
        value:
          desired_user_sessions: '{{ desired_user_sessions }}'
      - name: pool_name
        value: '{{ pool_name }}'
      - name: description
        value: '{{ description }}'
      - name: bundle_id
        value: '{{ bundle_id }}'
      - name: directory_id
        value: '{{ directory_id }}'
      - name: application_settings
        value:
          status: '{{ status }}'
          settings_group: '{{ settings_group }}'
      - name: timeout_settings
        value:
          disconnect_timeout_in_seconds: '{{ disconnect_timeout_in_seconds }}'
          idle_disconnect_timeout_in_seconds: '{{ idle_disconnect_timeout_in_seconds }}'
          max_user_duration_in_seconds: '{{ max_user_duration_in_seconds }}'
      - name: running_mode
        value: '{{ running_mode }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>workspaces_pool</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.workspaces.workspaces_pools
SET PatchDocument = string('{{ {
    "Capacity": capacity,
    "Description": description,
    "BundleId": bundle_id,
    "DirectoryId": directory_id,
    "ApplicationSettings": application_settings,
    "TimeoutSettings": timeout_settings,
    "RunningMode": running_mode,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ pool_id }}'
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
DELETE FROM awscc.workspaces.workspaces_pools
WHERE
  Identifier = '{{ pool_id }}' AND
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

To operate on the <code>workspaces_pools</code> resource, the following permissions are required:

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
workspaces:CreateWorkspacesPool,
workspaces:DescribeWorkspacesPools,
workspaces:CreateTags
```

</TabItem>
<TabItem value="read">

```json
workspaces:DescribeWorkspacesPools,
workspaces:DescribeTags
```

</TabItem>
<TabItem value="update">

```json
workspaces:UpdateWorkspacesPool,
workspaces:CreateTags,
workspaces:DeleteTags,
workspaces:DescribeWorkspacesPools,
workspaces:DescribeTags
```

</TabItem>
<TabItem value="delete">

```json
workspaces:DescribeWorkspacesPools,
workspaces:TerminateWorkspacesPool,
workspaces:DeleteTags
```

</TabItem>
<TabItem value="list">

```json
workspaces:DescribeWorkspacesPools,
workspaces:DescribeTags
```

</TabItem>
</Tabs>