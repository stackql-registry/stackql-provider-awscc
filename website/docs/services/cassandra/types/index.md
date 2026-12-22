---
title: types
hide_title: false
hide_table_of_contents: false
keywords:
  - types
  - cassandra
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the types resource in the awscc cassandra service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>type</code> resource or lists <code>types</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>types</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource schema for AWS::Cassandra::Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.cassandra.types" /></td></tr>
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
    "name": "keyspace_name",
    "type": "string",
    "description": "Name of the Keyspace which contains the User-Defined Type."
  },
  {
    "name": "type_name",
    "type": "string",
    "description": "Name of the User-Defined Type."
  },
  {
    "name": "fields",
    "type": "array",
    "description": "Field definitions of the User-Defined Type",
    "children": [
      {
        "name": "field_name",
        "type": "string",
        "description": ""
      },
      {
        "name": "field_type",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "direct_referring_tables",
    "type": "array",
    "description": "List of Tables that directly reference the User-Defined Type in their columns."
  },
  {
    "name": "direct_parent_types",
    "type": "array",
    "description": "List of parent User-Defined Types that directly reference the User-Defined Type in their fields."
  },
  {
    "name": "max_nesting_depth",
    "type": "integer",
    "description": "Maximum nesting depth of the User-Defined Type across the field types."
  },
  {
    "name": "last_modified_timestamp",
    "type": "number",
    "description": "Timestamp of the last time the User-Defined Type's meta data was modified."
  },
  {
    "name": "keyspace_arn",
    "type": "string",
    "description": "ARN of the Keyspace which contains the User-Defined Type."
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
    "name": "keyspace_name",
    "type": "string",
    "description": "Name of the Keyspace which contains the User-Defined Type."
  },
  {
    "name": "type_name",
    "type": "string",
    "description": "Name of the User-Defined Type."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-cassandra-type.html"><code>AWS::Cassandra::Type</code></a>.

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
    <td><code>types</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="KeyspaceName, TypeName, Fields, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>types</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>types_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>types</code></td>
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

Gets all properties from an individual <code>type</code>.
```sql
SELECT
  region,
  keyspace_name,
  type_name,
  fields,
  direct_referring_tables,
  direct_parent_types,
  max_nesting_depth,
  last_modified_timestamp,
  keyspace_arn
FROM awscc.cassandra.types
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ keyspace_name }}|{{ type_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>types</code> in a region.
```sql
SELECT
  region,
  keyspace_name,
  type_name
FROM awscc.cassandra.types_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>type</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.cassandra.types (
  KeyspaceName,
  TypeName,
  Fields,
  region
)
SELECT
  '{{ keyspace_name }}',
  '{{ type_name }}',
  '{{ fields }}',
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
INSERT INTO awscc.cassandra.types (
  KeyspaceName,
  TypeName,
  Fields,
  region
)
SELECT
  '{{ keyspace_name }}',
  '{{ type_name }}',
  '{{ fields }}',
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
  - name: type
    props:
      - name: keyspace_name
        value: '{{ keyspace_name }}'
      - name: type_name
        value: '{{ type_name }}'
      - name: fields
        value:
          - field_name: '{{ field_name }}'
            field_type: '{{ field_type }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.cassandra.types
WHERE
  Identifier = '{{ keyspace_name }}|{{ type_name }}' AND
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

To operate on the <code>types</code> resource, the following permissions are required:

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
cassandra:Create,
cassandra:Select
```

</TabItem>
<TabItem value="read">

```json
cassandra:Select
```

</TabItem>
<TabItem value="delete">

```json
cassandra:Drop,
cassandra:Select
```

</TabItem>
<TabItem value="list">

```json
cassandra:Select
```

</TabItem>
</Tabs>