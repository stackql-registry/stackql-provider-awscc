---
title: assets
hide_title: false
hide_table_of_contents: false
keywords:
  - assets
  - iotsitewise
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the assets resource in the awscc iotsitewise service using SQL"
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
<tr><td><b>Description</b></td><td>Resource schema for AWS::IoTSiteWise::Asset</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.iotsitewise.assets" /></td></tr>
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
    "name": "asset_id",
    "type": "string",
    "description": "The ID of the asset"
  },
  {
    "name": "asset_external_id",
    "type": "string",
    "description": "The External ID of the asset"
  },
  {
    "name": "asset_model_id",
    "type": "string",
    "description": "The ID of the asset model from which to create the asset."
  },
  {
    "name": "asset_arn",
    "type": "string",
    "description": "The ARN of the asset"
  },
  {
    "name": "asset_name",
    "type": "string",
    "description": "A unique, friendly name for the asset."
  },
  {
    "name": "asset_description",
    "type": "string",
    "description": "A description for the asset"
  },
  {
    "name": "asset_properties",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "id",
        "type": "string",
        "description": "Customer provided actual UUID for property"
      },
      {
        "name": "external_id",
        "type": "string",
        "description": "String-friendly customer provided external ID"
      },
      {
        "name": "logical_id",
        "type": "string",
        "description": "Customer provided ID for property."
      },
      {
        "name": "alias",
        "type": "string",
        "description": "The property alias that identifies the property."
      },
      {
        "name": "notification_state",
        "type": "string",
        "description": "The MQTT notification state (ENABLED or DISABLED) for this asset property."
      },
      {
        "name": "unit",
        "type": "string",
        "description": "The unit of measure (such as Newtons or RPM) of the asset property. If you don't specify a value for this parameter, the service uses the value of the assetModelProperty in the asset model."
      }
    ]
  },
  {
    "name": "asset_hierarchies",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "id",
        "type": "string",
        "description": "Customer provided actual UUID for property"
      },
      {
        "name": "external_id",
        "type": "string",
        "description": "String-friendly customer provided external ID"
      },
      {
        "name": "logical_id",
        "type": "string",
        "description": "The LogicalID of a hierarchy in the parent asset's model."
      },
      {
        "name": "child_asset_id",
        "type": "string",
        "description": "The ID of the child asset to be associated."
      }
    ]
  },
  {
    "name": "tags",
    "type": "array",
    "description": "A list of key-value pairs that contain metadata for the asset.",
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
    "name": "asset_id",
    "type": "string",
    "description": "The ID of the asset"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iotsitewise-asset.html"><code>AWS::IoTSiteWise::Asset</code></a>.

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
    <td><CopyableCode code="AssetName, AssetModelId, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>assets</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>assets</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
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
  asset_id,
  asset_external_id,
  asset_model_id,
  asset_arn,
  asset_name,
  asset_description,
  asset_properties,
  asset_hierarchies,
  tags
FROM awscc.iotsitewise.assets
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ asset_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>assets</code> in a region.
```sql
SELECT
  region,
  asset_id
FROM awscc.iotsitewise.assets_list_only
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
INSERT INTO awscc.iotsitewise.assets (
  AssetModelId,
  AssetName,
  region
)
SELECT
  '{{ asset_model_id }}',
  '{{ asset_name }}',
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
INSERT INTO awscc.iotsitewise.assets (
  AssetExternalId,
  AssetModelId,
  AssetName,
  AssetDescription,
  AssetProperties,
  AssetHierarchies,
  Tags,
  region
)
SELECT
  '{{ asset_external_id }}',
  '{{ asset_model_id }}',
  '{{ asset_name }}',
  '{{ asset_description }}',
  '{{ asset_properties }}',
  '{{ asset_hierarchies }}',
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
      - name: asset_external_id
        value: '{{ asset_external_id }}'
      - name: asset_model_id
        value: '{{ asset_model_id }}'
      - name: asset_name
        value: '{{ asset_name }}'
      - name: asset_description
        value: '{{ asset_description }}'
      - name: asset_properties
        value:
          - id: '{{ id }}'
            external_id: '{{ external_id }}'
            logical_id: '{{ logical_id }}'
            alias: '{{ alias }}'
            notification_state: '{{ notification_state }}'
            unit: '{{ unit }}'
      - name: asset_hierarchies
        value:
          - id: '{{ id }}'
            external_id: '{{ external_id }}'
            logical_id: '{{ logical_id }}'
            child_asset_id: '{{ child_asset_id }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>asset</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.iotsitewise.assets
SET PatchDocument = string('{{ {
    "AssetExternalId": asset_external_id,
    "AssetModelId": asset_model_id,
    "AssetName": asset_name,
    "AssetDescription": asset_description,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ asset_id }}'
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
DELETE FROM awscc.iotsitewise.assets
WHERE
  Identifier = '{{ asset_id }}' AND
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
      { label: 'Update', value: 'update', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
iotsitewise:AssociateAssets,
iotsitewise:CreateAsset,
iotsitewise:DescribeAsset,
iotsitewise:DescribeAssetModel,
iotsitewise:ListAssociatedAssets,
iotsitewise:ListTagsForResource,
iotsitewise:TagResource,
iotsitewise:ListAssetModelProperties,
iotsitewise:ListAssetProperties,
iotsitewise:ListAssetModelCompositeModels,
iotsitewise:UpdateAssetProperty
```

</TabItem>
<TabItem value="read">

```json
iotsitewise:DescribeAsset,
iotsitewise:DescribeAssetModel,
iotsitewise:ListAssociatedAssets,
iotsitewise:ListAssetModelProperties,
iotsitewise:ListAssetModelCompositeModels,
iotsitewise:ListAssetProperties,
iotsitewise:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
iotsitewise:AssociateAssets,
iotsitewise:DescribeAsset,
iotsitewise:DescribeAssetModel,
iotsitewise:DisassociateAssets,
iotsitewise:ListAssociatedAssets,
iotsitewise:ListTagsForResource,
iotsitewise:TagResource,
iotsitewise:UpdateAsset,
iotsitewise:UpdateAssetProperty,
iotsitewise:ListAssetModelProperties,
iotsitewise:ListAssetProperties,
iotsitewise:ListAssetModelCompositeModels,
iotsitewise:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
iotsitewise:DeleteAsset,
iotsitewise:DescribeAsset,
iotsitewise:DescribeAssetModel,
iotsitewise:DisassociateAssets,
iotsitewise:ListAssociatedAssets,
iotsitewise:ListAssetProperties,
iotsitewise:ListTagsForResource,
iotsitewise:ListAssetModelCompositeModels,
iotsitewise:ListAssetModelProperties,
iotsitewise:ListAssetProperties
```

</TabItem>
<TabItem value="list">

```json
iotsitewise:ListAssetModels,
iotsitewise:ListAssets
```

</TabItem>
</Tabs>