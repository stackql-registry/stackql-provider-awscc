---
title: s3access_point_attachments
hide_title: false
hide_table_of_contents: false
keywords:
  - s3access_point_attachments
  - fsx
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the s3access_point_attachments resource in the awscc fsx service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>s3access_point_attachment</code> resource or lists <code>s3access_point_attachments</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>s3access_point_attachments</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource type definition for AWS::FSx::S3AccessPointAttachment</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.fsx.s3access_point_attachments" /></td></tr>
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
    "description": "The Name of the S3AccessPointAttachment"
  },
  {
    "name": "type",
    "type": "string",
    "description": ""
  },
  {
    "name": "open_zf_sconfiguration",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "volume_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "file_system_identity",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "type",
            "type": "string",
            "description": ""
          },
          {
            "name": "posix_user",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "uid",
                "type": "number",
                "description": ""
              },
              {
                "name": "gid",
                "type": "number",
                "description": ""
              },
              {
                "name": "secondary_gids",
                "type": "array",
                "description": ""
              }
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "s3_access_point",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "resource_arn",
        "type": "string",
        "description": ""
      },
      {
        "name": "alias",
        "type": "string",
        "description": ""
      },
      {
        "name": "vpc_configuration",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "vpc_id",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "policy",
        "type": "object",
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
    "name": "name",
    "type": "string",
    "description": "The Name of the S3AccessPointAttachment"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-fsx-s3accesspointattachment.html"><code>AWS::FSx::S3AccessPointAttachment</code></a>.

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
    <td><code>s3access_point_attachments</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, Type, OpenZFSConfiguration, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>s3access_point_attachments</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>s3access_point_attachments_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>s3access_point_attachments</code></td>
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

Gets all properties from an individual <code>s3access_point_attachment</code>.
```sql
SELECT
  region,
  name,
  type,
  open_zf_sconfiguration,
  s3_access_point
FROM awscc.fsx.s3access_point_attachments
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>s3access_point_attachments</code> in a region.
```sql
SELECT
  region,
  name
FROM awscc.fsx.s3access_point_attachments_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>s3access_point_attachment</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.fsx.s3access_point_attachments (
  Name,
  Type,
  OpenZFSConfiguration,
  region
)
SELECT
  '{{ name }}',
  '{{ type }}',
  '{{ open_zf_sconfiguration }}',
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
INSERT INTO awscc.fsx.s3access_point_attachments (
  Name,
  Type,
  OpenZFSConfiguration,
  S3AccessPoint,
  region
)
SELECT
  '{{ name }}',
  '{{ type }}',
  '{{ open_zf_sconfiguration }}',
  '{{ s3_access_point }}',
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
  - name: s3access_point_attachment
    props:
      - name: name
        value: '{{ name }}'
      - name: type
        value: '{{ type }}'
      - name: open_zf_sconfiguration
        value:
          volume_id: '{{ volume_id }}'
          file_system_identity:
            type: '{{ type }}'
            posix_user:
              uid: null
              gid: null
              secondary_gids:
                - gid: null
      - name: s3_access_point
        value:
          resource_arn: '{{ resource_arn }}'
          alias: '{{ alias }}'
          vpc_configuration:
            vpc_id: '{{ vpc_id }}'
          policy: {}`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.fsx.s3access_point_attachments
WHERE
  Identifier = '{{ name }}' AND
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

To operate on the <code>s3access_point_attachments</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
fsx:CreateAndAttachS3AccessPoint,
fsx:DescribeS3AccessPointAttachments,
s3:CreateAccessPoint,
s3:GetAccessPoint,
s3:PutAccessPointPolicy
```

</TabItem>
<TabItem value="read">

```json
fsx:DescribeS3AccessPointAttachments,
s3:GetAccessPoint
```

</TabItem>
<TabItem value="delete">

```json
fsx:DescribeS3AccessPointAttachments,
fsx:DetachAndDeleteS3AccessPoint,
s3:DeleteAccessPoint,
s3:GetAccessPoint
```

</TabItem>
<TabItem value="list">

```json
fsx:DescribeS3AccessPointAttachments,
s3:GetAccessPoint
```

</TabItem>
</Tabs>