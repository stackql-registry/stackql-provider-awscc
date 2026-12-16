---
title: flywheels
hide_title: false
hide_table_of_contents: false
keywords:
  - flywheels
  - comprehend
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the flywheels resource in the awscc comprehend service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>flywheel</code> resource or lists <code>flywheels</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>flywheels</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The AWS::Comprehend::Flywheel resource creates an Amazon Comprehend Flywheel that enables customer to train their model.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.comprehend.flywheels" /></td></tr>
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
    "name": "active_model_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "data_access_role_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "data_lake_s3_uri",
    "type": "string",
    "description": ""
  },
  {
    "name": "data_security_config",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "model_kms_key_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "vpc_config",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "security_group_ids",
            "type": "array",
            "description": ""
          },
          {
            "name": "subnets",
            "type": "array",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "flywheel_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "model_type",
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
    "name": "task_config",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "language_code",
        "type": "string",
        "description": ""
      },
      {
        "name": "document_classification_config",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "mode",
            "type": "string",
            "description": ""
          },
          {
            "name": "labels",
            "type": "array",
            "description": ""
          }
        ]
      },
      {
        "name": "entity_recognition_config",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "entity_types",
            "type": "array",
            "description": "",
            "children": [
              {
                "name": "type",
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
    "name": "arn",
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
<TabItem value="list">

<SchemaTable fields={[
  {
    "name": "arn",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-comprehend-flywheel.html"><code>AWS::Comprehend::Flywheel</code></a>.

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
    <td><code>flywheels</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="FlywheelName, DataAccessRoleArn, DataLakeS3Uri, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>flywheels</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>flywheels</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>flywheels_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>flywheels</code></td>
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

Gets all properties from an individual <code>flywheel</code>.
```sql
SELECT
  region,
  active_model_arn,
  data_access_role_arn,
  data_lake_s3_uri,
  data_security_config,
  flywheel_name,
  model_type,
  tags,
  task_config,
  arn
FROM awscc.comprehend.flywheels
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>flywheels</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.comprehend.flywheels_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>flywheel</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.comprehend.flywheels (
  DataAccessRoleArn,
  DataLakeS3Uri,
  FlywheelName,
  region
)
SELECT
  '{{ data_access_role_arn }}',
  '{{ data_lake_s3_uri }}',
  '{{ flywheel_name }}',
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
INSERT INTO awscc.comprehend.flywheels (
  ActiveModelArn,
  DataAccessRoleArn,
  DataLakeS3Uri,
  DataSecurityConfig,
  FlywheelName,
  ModelType,
  Tags,
  TaskConfig,
  region
)
SELECT
  '{{ active_model_arn }}',
  '{{ data_access_role_arn }}',
  '{{ data_lake_s3_uri }}',
  '{{ data_security_config }}',
  '{{ flywheel_name }}',
  '{{ model_type }}',
  '{{ tags }}',
  '{{ task_config }}',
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
  - name: flywheel
    props:
      - name: active_model_arn
        value: '{{ active_model_arn }}'
      - name: data_access_role_arn
        value: '{{ data_access_role_arn }}'
      - name: data_lake_s3_uri
        value: '{{ data_lake_s3_uri }}'
      - name: data_security_config
        value:
          model_kms_key_id: '{{ model_kms_key_id }}'
          volume_kms_key_id: null
          data_lake_kms_key_id: null
          vpc_config:
            security_group_ids:
              - '{{ security_group_ids[0] }}'
            subnets:
              - '{{ subnets[0] }}'
      - name: flywheel_name
        value: '{{ flywheel_name }}'
      - name: model_type
        value: '{{ model_type }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: task_config
        value:
          language_code: '{{ language_code }}'
          document_classification_config:
            mode: '{{ mode }}'
            labels:
              - '{{ labels[0] }}'
          entity_recognition_config:
            entity_types:
              - type: '{{ type }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>flywheel</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.comprehend.flywheels
SET PatchDocument = string('{{ {
    "ActiveModelArn": active_model_arn,
    "DataAccessRoleArn": data_access_role_arn,
    "DataSecurityConfig": data_security_config,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}'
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
DELETE FROM awscc.comprehend.flywheels
WHERE
  Identifier = '{{ arn }}' AND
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

To operate on the <code>flywheels</code> resource, the following permissions are required:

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
iam:PassRole,
comprehend:CreateFlywheel,
comprehend:DescribeFlywheel,
comprehend:ListTagsForResource
```

</TabItem>
<TabItem value="read">

```json
comprehend:DescribeFlywheel,
comprehend:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
iam:PassRole,
comprehend:DescribeFlywheel,
comprehend:UpdateFlywheel,
comprehend:ListTagsForResource,
comprehend:TagResource,
comprehend:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
comprehend:DeleteFlywheel,
comprehend:DescribeFlywheel
```

</TabItem>
<TabItem value="list">

```json
comprehend:ListFlywheels
```

</TabItem>
</Tabs>