---
title: task_definitions
hide_title: false
hide_table_of_contents: false
keywords:
  - task_definitions
  - iotwireless
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the task_definitions resource in the awscc iotwireless service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>task_definition</code> resource or lists <code>task_definitions</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>task_definitions</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Creates a gateway task definition.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.iotwireless.task_definitions" /></td></tr>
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
    "name": "name",
    "type": "string",
    "description": "The name of the new resource."
  },
  {
    "name": "auto_create_tasks",
    "type": "boolean",
    "description": "Whether to automatically create tasks using this task definition for all gateways with the specified current version. If false, the task must me created by calling CreateWirelessGatewayTask."
  },
  {
    "name": "update",
    "type": "object",
    "description": "Information about the gateways to update.",
    "children": [
      {
        "name": "update_data_source",
        "type": "string",
        "description": ""
      },
      {
        "name": "update_data_role",
        "type": "string",
        "description": ""
      },
      {
        "name": "lo_ra_wan",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "update_signature",
            "type": "string",
            "description": ""
          },
          {
            "name": "sig_key_crc",
            "type": "integer",
            "description": ""
          },
          {
            "name": "current_version",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "package_version",
                "type": "string",
                "description": ""
              },
              {
                "name": "model",
                "type": "string",
                "description": ""
              },
              {
                "name": "station",
                "type": "string",
                "description": ""
              }
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "lo_ra_wan_update_gateway_task_entry",
    "type": "object",
    "description": "The list of task definitions.",
    "children": [
      {
        "name": "current_version",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "package_version",
            "type": "string",
            "description": ""
          },
          {
            "name": "model",
            "type": "string",
            "description": ""
          },
          {
            "name": "station",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "id",
    "type": "string",
    "description": "The ID of the new wireless gateway task definition"
  },
  {
    "name": "task_definition_type",
    "type": "string",
    "description": "A filter to list only the wireless gateway task definitions that use this task definition type"
  },
  {
    "name": "arn",
    "type": "string",
    "description": "TaskDefinition arn. Returned after successful create."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "A list of key-value pairs that contain metadata for the destination.",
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
    "name": "id",
    "type": "string",
    "description": "The ID of the new wireless gateway task definition"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iotwireless-taskdefinition.html"><code>AWS::IoTWireless::TaskDefinition</code></a>.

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
    <td><code>task_definitions</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="AutoCreateTasks, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>task_definitions</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>task_definitions</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>task_definitions_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>task_definitions</code></td>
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

Gets all properties from an individual <code>task_definition</code>.
```sql
SELECT
  region,
  name,
  auto_create_tasks,
  update,
  lo_ra_wan_update_gateway_task_entry,
  id,
  task_definition_type,
  arn,
  tags
FROM awscc.iotwireless.task_definitions
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>task_definitions</code> in a region.
```sql
SELECT
  region,
  id
FROM awscc.iotwireless.task_definitions_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>task_definition</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.iotwireless.task_definitions (
  AutoCreateTasks,
  region
)
SELECT
  '{{ auto_create_tasks }}',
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
INSERT INTO awscc.iotwireless.task_definitions (
  Name,
  AutoCreateTasks,
  Update,
  LoRaWANUpdateGatewayTaskEntry,
  TaskDefinitionType,
  Tags,
  region
)
SELECT
  '{{ name }}',
  '{{ auto_create_tasks }}',
  '{{ update }}',
  '{{ lo_ra_wan_update_gateway_task_entry }}',
  '{{ task_definition_type }}',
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
  - name: task_definition
    props:
      - name: name
        value: '{{ name }}'
      - name: auto_create_tasks
        value: '{{ auto_create_tasks }}'
      - name: update
        value:
          update_data_source: '{{ update_data_source }}'
          update_data_role: '{{ update_data_role }}'
          lo_ra_wan:
            update_signature: '{{ update_signature }}'
            sig_key_crc: '{{ sig_key_crc }}'
            current_version:
              package_version: '{{ package_version }}'
              model: '{{ model }}'
              station: '{{ station }}'
            update_version: null
      - name: lo_ra_wan_update_gateway_task_entry
        value:
          current_version: null
          update_version: null
      - name: task_definition_type
        value: '{{ task_definition_type }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>task_definition</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.iotwireless.task_definitions
SET PatchDocument = string('{{ {
    "Name": name,
    "AutoCreateTasks": auto_create_tasks,
    "Update": update,
    "LoRaWANUpdateGatewayTaskEntry": lo_ra_wan_update_gateway_task_entry,
    "TaskDefinitionType": task_definition_type,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ id }}'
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
DELETE FROM awscc.iotwireless.task_definitions
WHERE
  Identifier = '{{ id }}' AND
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

To operate on the <code>task_definitions</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Update', value: 'update', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
iotwireless:CreateWirelessGatewayTaskDefinition,
iotwireless:TagResource,
iam:GetRole,
iam:PassRole
```

</TabItem>
<TabItem value="update">

```json
iotwireless:GetWirelessGatewayTaskDefinition,
iotwireless:TagResource,
iotwireless:UntagResource
```

</TabItem>
<TabItem value="read">

```json
iotwireless:GetWirelessGatewayTaskDefinition,
iotwireless:ListTagsForResource
```

</TabItem>
<TabItem value="delete">

```json
iotwireless:DeleteWirelessGatewayTaskDefinition
```

</TabItem>
<TabItem value="list">

```json
iotwireless:ListWirelessGatewayTaskDefinitions,
iotwireless:ListTagsForResource
```

</TabItem>
</Tabs>