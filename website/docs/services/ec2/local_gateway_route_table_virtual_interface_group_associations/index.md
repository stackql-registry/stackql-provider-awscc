---
title: local_gateway_route_table_virtual_interface_group_associations
hide_title: false
hide_table_of_contents: false
keywords:
  - local_gateway_route_table_virtual_interface_group_associations
  - ec2
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the local_gateway_route_table_virtual_interface_group_associations resource in the awscc ec2 service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>local_gateway_route_table_virtual_interface_group_association</code> resource or lists <code>local_gateway_route_table_virtual_interface_group_associations</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>local_gateway_route_table_virtual_interface_group_associations</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for Local Gateway Route Table Virtual Interface Group Association which describes a local gateway route table virtual interface group association for a local gateway.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.ec2.local_gateway_route_table_virtual_interface_group_associations" /></td></tr>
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
    "name": "local_gateway_route_table_virtual_interface_group_association_id",
    "type": "string",
    "description": "The ID of the local gateway route table virtual interface group association."
  },
  {
    "name": "local_gateway_id",
    "type": "string",
    "description": "The ID of the local gateway."
  },
  {
    "name": "local_gateway_route_table_id",
    "type": "string",
    "description": "The ID of the local gateway route table."
  },
  {
    "name": "local_gateway_route_table_arn",
    "type": "string",
    "description": "The ARN of the local gateway route table."
  },
  {
    "name": "local_gateway_virtual_interface_group_id",
    "type": "string",
    "description": "The ID of the local gateway route table virtual interface group."
  },
  {
    "name": "owner_id",
    "type": "string",
    "description": "The owner of the local gateway route table virtual interface group association."
  },
  {
    "name": "state",
    "type": "string",
    "description": "The state of the local gateway route table virtual interface group association."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "The tags for the local gateway route table virtual interface group association.",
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
    "name": "local_gateway_route_table_virtual_interface_group_association_id",
    "type": "string",
    "description": "The ID of the local gateway route table virtual interface group association."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ec2-localgatewayroutetablevirtualinterfacegroupassociation.html"><code>AWS::EC2::LocalGatewayRouteTableVirtualInterfaceGroupAssociation</code></a>.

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
    <td><code>local_gateway_route_table_virtual_interface_group_associations</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="LocalGatewayRouteTableId, LocalGatewayVirtualInterfaceGroupId, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>local_gateway_route_table_virtual_interface_group_associations</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>local_gateway_route_table_virtual_interface_group_associations</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>local_gateway_route_table_virtual_interface_group_associations_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>local_gateway_route_table_virtual_interface_group_associations</code></td>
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

Gets all properties from an individual <code>local_gateway_route_table_virtual_interface_group_association</code>.
```sql
SELECT
  region,
  local_gateway_route_table_virtual_interface_group_association_id,
  local_gateway_id,
  local_gateway_route_table_id,
  local_gateway_route_table_arn,
  local_gateway_virtual_interface_group_id,
  owner_id,
  state,
  tags
FROM awscc.ec2.local_gateway_route_table_virtual_interface_group_associations
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ local_gateway_route_table_virtual_interface_group_association_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>local_gateway_route_table_virtual_interface_group_associations</code> in a region.
```sql
SELECT
  region,
  local_gateway_route_table_virtual_interface_group_association_id
FROM awscc.ec2.local_gateway_route_table_virtual_interface_group_associations_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>local_gateway_route_table_virtual_interface_group_association</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.ec2.local_gateway_route_table_virtual_interface_group_associations (
  LocalGatewayRouteTableId,
  LocalGatewayVirtualInterfaceGroupId,
  region
)
SELECT
  '{{ local_gateway_route_table_id }}',
  '{{ local_gateway_virtual_interface_group_id }}',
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
INSERT INTO awscc.ec2.local_gateway_route_table_virtual_interface_group_associations (
  LocalGatewayRouteTableId,
  LocalGatewayVirtualInterfaceGroupId,
  Tags,
  region
)
SELECT
  '{{ local_gateway_route_table_id }}',
  '{{ local_gateway_virtual_interface_group_id }}',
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
  - name: local_gateway_route_table_virtual_interface_group_association
    props:
      - name: local_gateway_route_table_id
        value: '{{ local_gateway_route_table_id }}'
      - name: local_gateway_virtual_interface_group_id
        value: '{{ local_gateway_virtual_interface_group_id }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>local_gateway_route_table_virtual_interface_group_association</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.ec2.local_gateway_route_table_virtual_interface_group_associations
SET PatchDocument = string('{{ {
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ local_gateway_route_table_virtual_interface_group_association_id }}'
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
DELETE FROM awscc.ec2.local_gateway_route_table_virtual_interface_group_associations
WHERE
  Identifier = '{{ local_gateway_route_table_virtual_interface_group_association_id }}' AND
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

To operate on the <code>local_gateway_route_table_virtual_interface_group_associations</code> resource, the following permissions are required:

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
ec2:CreateLocalGatewayRouteTableVirtualInterfaceGroupAssociation,
ec2:DescribeLocalGatewayRouteTableVirtualInterfaceGroupAssociations,
ec2:CreateTags
```

</TabItem>
<TabItem value="read">

```json
ec2:DescribeLocalGatewayRouteTableVirtualInterfaceGroupAssociations,
ec2:DescribeTags
```

</TabItem>
<TabItem value="update">

```json
ec2:DescribeLocalGatewayRouteTableVirtualInterfaceGroupAssociations,
ec2:CreateTags,
ec2:DeleteTags,
ec2:DescribeTags
```

</TabItem>
<TabItem value="delete">

```json
ec2:DeleteLocalGatewayRouteTableVirtualInterfaceGroupAssociation,
ec2:DescribeLocalGatewayRouteTableVirtualInterfaceGroupAssociations,
ec2:DeleteTags
```

</TabItem>
<TabItem value="list">

```json
ec2:DescribeLocalGatewayRouteTableVirtualInterfaceGroupAssociations
```

</TabItem>
</Tabs>