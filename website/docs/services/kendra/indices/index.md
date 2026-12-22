---
title: indices
hide_title: false
hide_table_of_contents: false
keywords:
  - indices
  - kendra
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the indices resource in the awscc kendra service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>index</code> resource or lists <code>indices</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>indices</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>A Kendra index</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.kendra.indices" /></td></tr>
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
    "name": "id",
    "type": "string",
    "description": "Unique ID of index"
  },
  {
    "name": "arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "description",
    "type": "string",
    "description": "A description for the index"
  },
  {
    "name": "server_side_encryption_configuration",
    "type": "object",
    "description": "Server side encryption configuration",
    "children": [
      {
        "name": "kms_key_id",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "tags",
    "type": "array",
    "description": "Tags for labeling the index",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "A string used to identify this tag"
      },
      {
        "name": "value",
        "type": "string",
        "description": "A string containing the value for the tag"
      }
    ]
  },
  {
    "name": "name",
    "type": "string",
    "description": "Name of index"
  },
  {
    "name": "role_arn",
    "type": "string",
    "description": "Role Arn"
  },
  {
    "name": "edition",
    "type": "string",
    "description": "Edition of index"
  },
  {
    "name": "document_metadata_configurations",
    "type": "array",
    "description": "Document metadata configurations",
    "children": [
      {
        "name": "name",
        "type": "string",
        "description": ""
      },
      {
        "name": "type",
        "type": "string",
        "description": ""
      },
      {
        "name": "relevance",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "freshness",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "importance",
            "type": "integer",
            "description": ""
          },
          {
            "name": "duration",
            "type": "string",
            "description": ""
          },
          {
            "name": "rank_order",
            "type": "string",
            "description": ""
          },
          {
            "name": "value_importance_items",
            "type": "array",
            "description": "",
            "children": [
              {
                "name": "key",
                "type": "string",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "search",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "facetable",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "searchable",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "displayable",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "sortable",
            "type": "boolean",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "capacity_units",
    "type": "object",
    "description": "Capacity units",
    "children": [
      {
        "name": "storage_capacity_units",
        "type": "integer",
        "description": ""
      },
      {
        "name": "query_capacity_units",
        "type": "integer",
        "description": ""
      }
    ]
  },
  {
    "name": "user_context_policy",
    "type": "string",
    "description": ""
  },
  {
    "name": "user_token_configurations",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "jwt_token_type_configuration",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "key_location",
            "type": "string",
            "description": ""
          },
          {
            "name": "url",
            "type": "string",
            "description": ""
          },
          {
            "name": "user_name_attribute_field",
            "type": "string",
            "description": ""
          },
          {
            "name": "group_attribute_field",
            "type": "string",
            "description": ""
          },
          {
            "name": "issuer",
            "type": "string",
            "description": ""
          },
          {
            "name": "claim_regex",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "json_token_type_configuration",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "user_name_attribute_field",
            "type": "string",
            "description": ""
          },
          {
            "name": "group_attribute_field",
            "type": "string",
            "description": ""
          }
        ]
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
    "description": "Unique ID of index"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-kendra-index.html"><code>AWS::Kendra::Index</code></a>.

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
    <td><code>indices</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, RoleArn, Edition, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>indices</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>indices</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>indices_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>indices</code></td>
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

Gets all properties from an individual <code>index</code>.
```sql
SELECT
  region,
  id,
  arn,
  description,
  server_side_encryption_configuration,
  tags,
  name,
  role_arn,
  edition,
  document_metadata_configurations,
  capacity_units,
  user_context_policy,
  user_token_configurations
FROM awscc.kendra.indices
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>indices</code> in a region.
```sql
SELECT
  region,
  id
FROM awscc.kendra.indices_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>index</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.kendra.indices (
  Name,
  RoleArn,
  Edition,
  region
)
SELECT
  '{{ name }}',
  '{{ role_arn }}',
  '{{ edition }}',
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
INSERT INTO awscc.kendra.indices (
  Description,
  ServerSideEncryptionConfiguration,
  Tags,
  Name,
  RoleArn,
  Edition,
  DocumentMetadataConfigurations,
  CapacityUnits,
  UserContextPolicy,
  UserTokenConfigurations,
  region
)
SELECT
  '{{ description }}',
  '{{ server_side_encryption_configuration }}',
  '{{ tags }}',
  '{{ name }}',
  '{{ role_arn }}',
  '{{ edition }}',
  '{{ document_metadata_configurations }}',
  '{{ capacity_units }}',
  '{{ user_context_policy }}',
  '{{ user_token_configurations }}',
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
  - name: index
    props:
      - name: description
        value: '{{ description }}'
      - name: server_side_encryption_configuration
        value:
          kms_key_id: '{{ kms_key_id }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: name
        value: '{{ name }}'
      - name: role_arn
        value: '{{ role_arn }}'
      - name: edition
        value: '{{ edition }}'
      - name: document_metadata_configurations
        value:
          - name: '{{ name }}'
            type: '{{ type }}'
            relevance:
              freshness: '{{ freshness }}'
              importance: '{{ importance }}'
              duration: '{{ duration }}'
              rank_order: '{{ rank_order }}'
              value_importance_items:
                - key: '{{ key }}'
                  value: null
            search:
              facetable: '{{ facetable }}'
              searchable: '{{ searchable }}'
              displayable: '{{ displayable }}'
              sortable: '{{ sortable }}'
      - name: capacity_units
        value:
          storage_capacity_units: '{{ storage_capacity_units }}'
          query_capacity_units: '{{ query_capacity_units }}'
      - name: user_context_policy
        value: '{{ user_context_policy }}'
      - name: user_token_configurations
        value:
          - jwt_token_type_configuration:
              key_location: '{{ key_location }}'
              url: '{{ url }}'
              secret_manager_arn: null
              user_name_attribute_field: '{{ user_name_attribute_field }}'
              group_attribute_field: '{{ group_attribute_field }}'
              issuer: '{{ issuer }}'
              claim_regex: '{{ claim_regex }}'
            json_token_type_configuration:
              user_name_attribute_field: null
              group_attribute_field: null`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>index</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.kendra.indices
SET PatchDocument = string('{{ {
    "Description": description,
    "Tags": tags,
    "Name": name,
    "RoleArn": role_arn,
    "DocumentMetadataConfigurations": document_metadata_configurations,
    "CapacityUnits": capacity_units,
    "UserContextPolicy": user_context_policy,
    "UserTokenConfigurations": user_token_configurations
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
DELETE FROM awscc.kendra.indices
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

To operate on the <code>indices</code> resource, the following permissions are required:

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
kendra:CreateIndex,
kendra:DescribeIndex,
kendra:UpdateIndex,
kendra:ListTagsForResource,
iam:PassRole,
kendra:TagResource,
kms:DescribeKey,
kms:CreateGrant
```

</TabItem>
<TabItem value="read">

```json
kendra:DescribeIndex,
kendra:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
kendra:DescribeIndex,
kendra:UpdateIndex,
kendra:ListTagsForResource,
kendra:TagResource,
kendra:UntagResource,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
kendra:DescribeIndex,
kendra:DeleteIndex,
kms:RetireGrant
```

</TabItem>
<TabItem value="list">

```json
kendra:ListIndices
```

</TabItem>
</Tabs>