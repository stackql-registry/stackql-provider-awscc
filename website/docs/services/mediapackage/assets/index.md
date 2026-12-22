---
title: assets
hide_title: false
hide_table_of_contents: false
keywords:
  - assets
  - mediapackage
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the assets resource in the awscc mediapackage service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>asset</code> resource or lists <code>assets</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>assets</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource schema for AWS::MediaPackage::Asset</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.mediapackage.assets" /></td></tr>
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
    "name": "arn",
    "type": "string",
    "description": "The ARN of the Asset."
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "The time the Asset was initially submitted for Ingest."
  },
  {
    "name": "egress_endpoints",
    "type": "array",
    "description": "The list of egress endpoints available for the Asset.",
    "children": [
      {
        "name": "packaging_configuration_id",
        "type": "string",
        "description": "The ID of the PackagingConfiguration being applied to the Asset."
      },
      {
        "name": "url",
        "type": "string",
        "description": "The URL of the parent manifest for the repackaged Asset."
      }
    ]
  },
  {
    "name": "id",
    "type": "string",
    "description": "The unique identifier for the Asset."
  },
  {
    "name": "packaging_group_id",
    "type": "string",
    "description": "The ID of the PackagingGroup for the Asset."
  },
  {
    "name": "resource_id",
    "type": "string",
    "description": "The resource ID to include in SPEKE key requests."
  },
  {
    "name": "source_arn",
    "type": "string",
    "description": "ARN of the source object in S3."
  },
  {
    "name": "source_role_arn",
    "type": "string",
    "description": "The IAM role_arn used to access the source S3 bucket."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "A collection of tags associated with a resource",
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
    "description": "The unique identifier for the Asset."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-mediapackage-asset.html"><code>AWS::MediaPackage::Asset</code></a>.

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
    <td><code>assets</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Id, PackagingGroupId, SourceArn, SourceRoleArn, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>assets</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>assets_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>assets</code></td>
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

Gets all properties from an individual <code>asset</code>.
```sql
SELECT
  region,
  arn,
  created_at,
  egress_endpoints,
  id,
  packaging_group_id,
  resource_id,
  source_arn,
  source_role_arn,
  tags
FROM awscc.mediapackage.assets
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>assets</code> in a region.
```sql
SELECT
  region,
  id
FROM awscc.mediapackage.assets_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>asset</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.mediapackage.assets (
  Id,
  PackagingGroupId,
  SourceArn,
  SourceRoleArn,
  region
)
SELECT
  '{{ id }}',
  '{{ packaging_group_id }}',
  '{{ source_arn }}',
  '{{ source_role_arn }}',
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
INSERT INTO awscc.mediapackage.assets (
  EgressEndpoints,
  Id,
  PackagingGroupId,
  ResourceId,
  SourceArn,
  SourceRoleArn,
  Tags,
  region
)
SELECT
  '{{ egress_endpoints }}',
  '{{ id }}',
  '{{ packaging_group_id }}',
  '{{ resource_id }}',
  '{{ source_arn }}',
  '{{ source_role_arn }}',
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
  - name: asset
    props:
      - name: egress_endpoints
        value:
          - packaging_configuration_id: '{{ packaging_configuration_id }}'
            url: '{{ url }}'
      - name: id
        value: '{{ id }}'
      - name: packaging_group_id
        value: '{{ packaging_group_id }}'
      - name: resource_id
        value: '{{ resource_id }}'
      - name: source_arn
        value: '{{ source_arn }}'
      - name: source_role_arn
        value: '{{ source_role_arn }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.mediapackage.assets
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

To operate on the <code>assets</code> resource, the following permissions are required:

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
mediapackage-vod:CreateAsset,
mediapackage-vod:DescribeAsset,
mediapackage-vod:TagResource,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
mediapackage-vod:DescribeAsset
```

</TabItem>
<TabItem value="delete">

```json
mediapackage-vod:DescribeAsset,
mediapackage-vod:DeleteAsset
```

</TabItem>
<TabItem value="list">

```json
mediapackage-vod:ListAssets,
mediapackage-vod:DescribePackagingGroup
```

</TabItem>
</Tabs>