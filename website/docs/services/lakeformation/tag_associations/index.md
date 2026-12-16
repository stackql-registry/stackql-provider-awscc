---
title: tag_associations
hide_title: false
hide_table_of_contents: false
keywords:
  - tag_associations
  - lakeformation
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the tag_associations resource in the awscc lakeformation service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>tag_association</code> resource or lists <code>tag_associations</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>tag_associations</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>A resource schema representing a Lake Formation Tag Association. While tag associations are not explicit Lake Formation resources, this CloudFormation resource can be used to associate tags with Lake Formation entities.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.lakeformation.tag_associations" /></td></tr>
</tbody>
</table>

## Fields
<SchemaTable fields={[
  {
    "name": "resource",
    "type": "object",
    "description": "Resource to tag with the Lake Formation Tags",
    "children": [
      {
        "name": "catalog",
        "type": "object",
        "description": ""
      },
      {
        "name": "database",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "catalog_id",
            "type": "string",
            "description": ""
          },
          {
            "name": "name",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "table",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "catalog_id",
            "type": "string",
            "description": ""
          },
          {
            "name": "database_name",
            "type": "string",
            "description": ""
          },
          {
            "name": "table_wildcard",
            "type": "object",
            "description": ""
          }
        ]
      },
      {
        "name": "table_with_columns",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "catalog_id",
            "type": "string",
            "description": ""
          },
          {
            "name": "database_name",
            "type": "string",
            "description": ""
          },
          {
            "name": "column_names",
            "type": "array",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "lf_tags",
    "type": "array",
    "description": "List of Lake Formation Tags to associate with the Lake Formation Resource",
    "children": [
      {
        "name": "catalog_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "tag_key",
        "type": "string",
        "description": ""
      },
      {
        "name": "tag_values",
        "type": "array",
        "description": ""
      }
    ]
  },
  {
    "name": "resource_identifier",
    "type": "string",
    "description": "Unique string identifying the resource. Used as primary identifier, which ideally should be a string"
  },
  {
    "name": "tags_identifier",
    "type": "string",
    "description": "Unique string identifying the resource's tags. Used as primary identifier, which ideally should be a string"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-lakeformation-tagassociation.html"><code>AWS::LakeFormation::TagAssociation</code></a>.

## Methods

<table>
<tbody>
  <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
  </tr>
  <tr>
    <td><CopyableCode code="create_resource" /></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Resource, LFTags, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
</tbody>
</table>

## `SELECT` examples

Gets all properties from an individual <code>tag_association</code>.
```sql
SELECT
  region,
  resource,
  lf_tags,
  resource_identifier,
  tags_identifier
FROM awscc.lakeformation.tag_associations
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ resource_identifier }}|{{ tags_identifier }}';
```

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>tag_association</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.lakeformation.tag_associations (
  Resource,
  LFTags,
  region
)
SELECT
  '{{ resource }}',
  '{{ lf_tags }}',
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
INSERT INTO awscc.lakeformation.tag_associations (
  Resource,
  LFTags,
  region
)
SELECT
  '{{ resource }}',
  '{{ lf_tags }}',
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
  - name: tag_association
    props:
      - name: resource
        value:
          catalog: {}
          database:
            catalog_id: '{{ catalog_id }}'
            name: '{{ name }}'
          table:
            catalog_id: null
            database_name: null
            name: null
            table_wildcard: {}
          table_with_columns:
            catalog_id: null
            database_name: null
            name: null
            column_names:
              - null
      - name: lf_tags
        value:
          - catalog_id: null
            tag_key: '{{ tag_key }}'
            tag_values:
              - '{{ tag_values[0] }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.lakeformation.tag_associations
WHERE
  Identifier = '{{ resource_identifier }}|{{ tags_identifier }}' AND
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

To operate on the <code>tag_associations</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
    ]
}>
<TabItem value="create">

```json
lakeformation:AddLFTagsToResource,
glue:GetDatabase,
glue:GetTable
```

</TabItem>
<TabItem value="read">

```json
lakeformation:GetResourceLFTags,
glue:GetDatabase,
glue:GetTable
```

</TabItem>
<TabItem value="delete">

```json
lakeformation:RemoveLFTagsFromResource,
glue:GetDatabase,
glue:GetTable
```

</TabItem>
</Tabs>