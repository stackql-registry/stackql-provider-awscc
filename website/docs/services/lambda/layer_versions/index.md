---
title: layer_versions
hide_title: false
hide_table_of_contents: false
keywords:
  - layer_versions
  - lambda
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the layer_versions resource in the awscc lambda service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>layer_version</code> resource or lists <code>layer_versions</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>layer_versions</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Lambda::LayerVersion</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.lambda.layer_versions" /></td></tr>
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
    "name": "compatible_runtimes",
    "type": "array",
    "description": "A list of compatible function runtimes. Used for filtering with ListLayers and ListLayerVersions."
  },
  {
    "name": "license_info",
    "type": "string",
    "description": "The layer's software license."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of the version."
  },
  {
    "name": "layer_name",
    "type": "string",
    "description": "The name or Amazon Resource Name (ARN) of the layer."
  },
  {
    "name": "content",
    "type": "object",
    "description": "The function layer archive.",
    "children": [
      {
        "name": "s3_object_version",
        "type": "string",
        "description": "For versioned objects, the version of the layer archive object to use."
      },
      {
        "name": "s3_bucket",
        "type": "string",
        "description": "The Amazon S3 bucket of the layer archive."
      },
      {
        "name": "s3_key",
        "type": "string",
        "description": "The Amazon S3 key of the layer archive."
      }
    ]
  },
  {
    "name": "layer_version_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "compatible_architectures",
    "type": "array",
    "description": "A list of compatible instruction set architectures."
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
    "name": "layer_version_arn",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-lambda-layerversion.html"><code>AWS::Lambda::LayerVersion</code></a>.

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
    <td><code>layer_versions</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Content, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>layer_versions</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>layer_versions_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>layer_versions</code></td>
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

Gets all properties from an individual <code>layer_version</code>.
```sql
SELECT
  region,
  compatible_runtimes,
  license_info,
  description,
  layer_name,
  content,
  layer_version_arn,
  compatible_architectures
FROM awscc.lambda.layer_versions
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ layer_version_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>layer_versions</code> in a region.
```sql
SELECT
  region,
  layer_version_arn
FROM awscc.lambda.layer_versions_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>layer_version</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.lambda.layer_versions (
  Content,
  region
)
SELECT
  '{{ content }}',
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
INSERT INTO awscc.lambda.layer_versions (
  CompatibleRuntimes,
  LicenseInfo,
  Description,
  LayerName,
  Content,
  CompatibleArchitectures,
  region
)
SELECT
  '{{ compatible_runtimes }}',
  '{{ license_info }}',
  '{{ description }}',
  '{{ layer_name }}',
  '{{ content }}',
  '{{ compatible_architectures }}',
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
  - name: layer_version
    props:
      - name: compatible_runtimes
        value:
          - '{{ compatible_runtimes[0] }}'
      - name: license_info
        value: '{{ license_info }}'
      - name: description
        value: '{{ description }}'
      - name: layer_name
        value: '{{ layer_name }}'
      - name: content
        value:
          s3_object_version: '{{ s3_object_version }}'
          s3_bucket: '{{ s3_bucket }}'
          s3_key: '{{ s3_key }}'
      - name: compatible_architectures
        value:
          - '{{ compatible_architectures[0] }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.lambda.layer_versions
WHERE
  Identifier = '{{ layer_version_arn }}' AND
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

To operate on the <code>layer_versions</code> resource, the following permissions are required:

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
lambda:PublishLayerVersion,
s3:GetObject,
s3:GetObjectVersion
```

</TabItem>
<TabItem value="read">

```json
lambda:GetLayerVersion
```

</TabItem>
<TabItem value="delete">

```json
lambda:GetLayerVersion,
lambda:DeleteLayerVersion
```

</TabItem>
<TabItem value="list">

```json
lambda:ListLayerVersions
```

</TabItem>
</Tabs>