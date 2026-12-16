---
title: exports
hide_title: false
hide_table_of_contents: false
keywords:
  - exports
  - bcmdataexports
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the exports resource in the awscc bcmdataexports service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>export</code> resource or lists <code>exports</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>exports</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::BCMDataExports::Export Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.bcmdataexports.exports" /></td></tr>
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
    "name": "export",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "export_arn",
        "type": "string",
        "description": ""
      },
      {
        "name": "name",
        "type": "string",
        "description": ""
      },
      {
        "name": "description",
        "type": "string",
        "description": ""
      },
      {
        "name": "data_query",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "query_statement",
            "type": "string",
            "description": ""
          },
          {
            "name": "table_configurations",
            "type": "object",
            "description": ""
          }
        ]
      },
      {
        "name": "destination_configurations",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "s3_destination",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "s3_bucket",
                "type": "string",
                "description": ""
              },
              {
                "name": "s3_prefix",
                "type": "string",
                "description": ""
              },
              {
                "name": "s3_region",
                "type": "string",
                "description": ""
              },
              {
                "name": "s3_output_configurations",
                "type": "object",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "refresh_cadence",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "frequency",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "export_arn",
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
    "name": "export",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "export_arn",
        "type": "string",
        "description": ""
      },
      {
        "name": "name",
        "type": "string",
        "description": ""
      },
      {
        "name": "description",
        "type": "string",
        "description": ""
      },
      {
        "name": "data_query",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "query_statement",
            "type": "string",
            "description": ""
          },
          {
            "name": "table_configurations",
            "type": "object",
            "description": ""
          }
        ]
      },
      {
        "name": "destination_configurations",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "s3_destination",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "s3_bucket",
                "type": "string",
                "description": ""
              },
              {
                "name": "s3_prefix",
                "type": "string",
                "description": ""
              },
              {
                "name": "s3_region",
                "type": "string",
                "description": ""
              },
              {
                "name": "s3_output_configurations",
                "type": "object",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "refresh_cadence",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "frequency",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "export_arn",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-bcmdataexports-export.html"><code>AWS::BCMDataExports::Export</code></a>.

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
    <td><code>exports</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Export, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>exports</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>exports</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>exports_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>exports</code></td>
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

Gets all properties from an individual <code>export</code>.
```sql
SELECT
  region,
  export,
  export_arn,
  tags
FROM awscc.bcmdataexports.exports
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ export_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>exports</code> in a region.
```sql
SELECT
  region,
  export_arn
FROM awscc.bcmdataexports.exports_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>export</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.bcmdataexports.exports (
  Export,
  region
)
SELECT
  '{{ export }}',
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
INSERT INTO awscc.bcmdataexports.exports (
  Export,
  Tags,
  region
)
SELECT
  '{{ export }}',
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
  - name: export
    props:
      - name: export
        value:
          export_arn: '{{ export_arn }}'
          name: '{{ name }}'
          description: '{{ description }}'
          data_query:
            query_statement: '{{ query_statement }}'
            table_configurations: {}
          destination_configurations:
            s3_destination:
              s3_bucket: '{{ s3_bucket }}'
              s3_prefix: '{{ s3_prefix }}'
              s3_region: '{{ s3_region }}'
              s3_output_configurations:
                output_type: '{{ output_type }}'
                format: '{{ format }}'
                compression: '{{ compression }}'
                overwrite: '{{ overwrite }}'
          refresh_cadence:
            frequency: '{{ frequency }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>export</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.bcmdataexports.exports
SET PatchDocument = string('{{ {
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ export_arn }}'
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
DELETE FROM awscc.bcmdataexports.exports
WHERE
  Identifier = '{{ export_arn }}' AND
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

To operate on the <code>exports</code> resource, the following permissions are required:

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
bcm-data-exports:CreateExport,
bcm-data-exports:GetExport,
bcm-data-exports:ListTagsForResource,
bcm-data-exports:TagResource,
cur:PutReportDefinition
```

</TabItem>
<TabItem value="read">

```json
bcm-data-exports:GetExport,
bcm-data-exports:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
bcm-data-exports:UpdateExport,
bcm-data-exports:TagResource,
bcm-data-exports:UntagResource,
bcm-data-exports:GetExport,
bcm-data-exports:ListTagsForResource
```

</TabItem>
<TabItem value="delete">

```json
bcm-data-exports:DeleteExport
```

</TabItem>
<TabItem value="list">

```json
bcm-data-exports:ListExports
```

</TabItem>
</Tabs>