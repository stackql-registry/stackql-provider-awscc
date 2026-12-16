---
title: routes
hide_title: false
hide_table_of_contents: false
keywords:
  - routes
  - ec2
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the routes resource in the awscc ec2 service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>route</code> resource or lists <code>routes</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>routes</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td><details><summary>Specifies a route in a route table. For more information, see <a href="https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html#route-table-routes">Routes</a> in the <i>Amazon VPC User Guide</i>.</summary>You must specify either a destination CIDR block or prefix list ID. You must also specify exactly one of the resources as the target.<br />If you create a route that references a transit gateway in the same template where you create the transit gateway, you must declare a dependency on the transit gateway attachment. The route table cannot use the transit gateway until it has successfully attached to the VPC. Add a <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-attribute-dependson.html">DependsOn Attribute</a> in the <code>AWS::EC2::Route</code> resource to explicitly declare a dependency on the <code>AWS::EC2::TransitGatewayAttachment</code> resource.</details></td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.ec2.routes" /></td></tr>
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
    "name": "carrier_gateway_id",
    "type": "string",
    "description": "<details><summary>The ID of the carrier gateway.</summary>You can only use this option when the VPC contains a subnet which is associated with a Wavelength Zone.</details>"
  },
  {
    "name": "cidr_block",
    "type": "string",
    "description": ""
  },
  {
    "name": "core_network_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the core network."
  },
  {
    "name": "destination_cidr_block",
    "type": "string",
    "description": "The IPv4 CIDR address block used for the destination match. Routing decisions are based on the most specific match. We modify the specified CIDR block to its canonical form; for example, if you specify <code>100.68.0.18/18</code>, we modify it to <code>100.68.0.0/18</code>."
  },
  {
    "name": "destination_ipv6_cidr_block",
    "type": "string",
    "description": "The IPv6 CIDR block used for the destination match. Routing decisions are based on the most specific match."
  },
  {
    "name": "destination_prefix_list_id",
    "type": "string",
    "description": "The ID of a prefix list used for the destination match."
  },
  {
    "name": "egress_only_internet_gateway_id",
    "type": "string",
    "description": "[IPv6 traffic only] The ID of an egress-only internet gateway."
  },
  {
    "name": "gateway_id",
    "type": "string",
    "description": "The ID of an internet gateway or virtual private gateway attached to your VPC."
  },
  {
    "name": "instance_id",
    "type": "string",
    "description": "The ID of a NAT instance in your VPC. The operation fails if you specify an instance ID unless exactly one network interface is attached."
  },
  {
    "name": "local_gateway_id",
    "type": "string",
    "description": "The ID of the local gateway."
  },
  {
    "name": "nat_gateway_id",
    "type": "string",
    "description": "[IPv4 traffic only] The ID of a NAT gateway."
  },
  {
    "name": "network_interface_id",
    "type": "string",
    "description": "The ID of a network interface."
  },
  {
    "name": "route_table_id",
    "type": "string",
    "description": "The ID of the route table for the route."
  },
  {
    "name": "transit_gateway_id",
    "type": "string",
    "description": "The ID of a transit gateway."
  },
  {
    "name": "vpc_endpoint_id",
    "type": "string",
    "description": "The ID of a VPC endpoint. Supported for Gateway Load Balancer endpoints only."
  },
  {
    "name": "vpc_peering_connection_id",
    "type": "string",
    "description": "The ID of a VPC peering connection."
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
    "name": "cidr_block",
    "type": "string",
    "description": ""
  },
  {
    "name": "route_table_id",
    "type": "string",
    "description": "The ID of the route table for the route."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ec2-route.html"><code>AWS::EC2::Route</code></a>.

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
    <td><code>routes</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="RouteTableId, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>routes</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>routes</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>routes_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>routes</code></td>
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

Gets all properties from an individual <code>route</code>.
```sql
SELECT
  region,
  carrier_gateway_id,
  cidr_block,
  core_network_arn,
  destination_cidr_block,
  destination_ipv6_cidr_block,
  destination_prefix_list_id,
  egress_only_internet_gateway_id,
  gateway_id,
  instance_id,
  local_gateway_id,
  nat_gateway_id,
  network_interface_id,
  route_table_id,
  transit_gateway_id,
  vpc_endpoint_id,
  vpc_peering_connection_id
FROM awscc.ec2.routes
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ route_table_id }}|{{ cidr_block }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>routes</code> in a region.
```sql
SELECT
  region,
  route_table_id,
  cidr_block
FROM awscc.ec2.routes_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>route</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.ec2.routes (
  RouteTableId,
  region
)
SELECT
  '{{ route_table_id }}',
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
INSERT INTO awscc.ec2.routes (
  CarrierGatewayId,
  CoreNetworkArn,
  DestinationCidrBlock,
  DestinationIpv6CidrBlock,
  DestinationPrefixListId,
  EgressOnlyInternetGatewayId,
  GatewayId,
  InstanceId,
  LocalGatewayId,
  NatGatewayId,
  NetworkInterfaceId,
  RouteTableId,
  TransitGatewayId,
  VpcEndpointId,
  VpcPeeringConnectionId,
  region
)
SELECT
  '{{ carrier_gateway_id }}',
  '{{ core_network_arn }}',
  '{{ destination_cidr_block }}',
  '{{ destination_ipv6_cidr_block }}',
  '{{ destination_prefix_list_id }}',
  '{{ egress_only_internet_gateway_id }}',
  '{{ gateway_id }}',
  '{{ instance_id }}',
  '{{ local_gateway_id }}',
  '{{ nat_gateway_id }}',
  '{{ network_interface_id }}',
  '{{ route_table_id }}',
  '{{ transit_gateway_id }}',
  '{{ vpc_endpoint_id }}',
  '{{ vpc_peering_connection_id }}',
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
  - name: route
    props:
      - name: carrier_gateway_id
        value: '{{ carrier_gateway_id }}'
      - name: core_network_arn
        value: '{{ core_network_arn }}'
      - name: destination_cidr_block
        value: '{{ destination_cidr_block }}'
      - name: destination_ipv6_cidr_block
        value: '{{ destination_ipv6_cidr_block }}'
      - name: destination_prefix_list_id
        value: '{{ destination_prefix_list_id }}'
      - name: egress_only_internet_gateway_id
        value: '{{ egress_only_internet_gateway_id }}'
      - name: gateway_id
        value: '{{ gateway_id }}'
      - name: instance_id
        value: '{{ instance_id }}'
      - name: local_gateway_id
        value: '{{ local_gateway_id }}'
      - name: nat_gateway_id
        value: '{{ nat_gateway_id }}'
      - name: network_interface_id
        value: '{{ network_interface_id }}'
      - name: route_table_id
        value: '{{ route_table_id }}'
      - name: transit_gateway_id
        value: '{{ transit_gateway_id }}'
      - name: vpc_endpoint_id
        value: '{{ vpc_endpoint_id }}'
      - name: vpc_peering_connection_id
        value: '{{ vpc_peering_connection_id }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>route</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.ec2.routes
SET PatchDocument = string('{{ {
    "CarrierGatewayId": carrier_gateway_id,
    "CoreNetworkArn": core_network_arn,
    "EgressOnlyInternetGatewayId": egress_only_internet_gateway_id,
    "GatewayId": gateway_id,
    "InstanceId": instance_id,
    "LocalGatewayId": local_gateway_id,
    "NatGatewayId": nat_gateway_id,
    "NetworkInterfaceId": network_interface_id,
    "TransitGatewayId": transit_gateway_id,
    "VpcEndpointId": vpc_endpoint_id,
    "VpcPeeringConnectionId": vpc_peering_connection_id
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ route_table_id }}|{{ cidr_block }}'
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
DELETE FROM awscc.ec2.routes
WHERE
  Identifier = '{{ route_table_id }}|{{ cidr_block }}' AND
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

To operate on the <code>routes</code> resource, the following permissions are required:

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
ec2:CreateRoute,
ec2:DescribeRouteTables,
ec2:DescribeNetworkInterfaces
```

</TabItem>
<TabItem value="read">

```json
ec2:DescribeRouteTables
```

</TabItem>
<TabItem value="update">

```json
ec2:ReplaceRoute,
ec2:DescribeRouteTables,
ec2:DescribeNetworkInterfaces
```

</TabItem>
<TabItem value="delete">

```json
ec2:DeleteRoute,
ec2:DescribeRouteTables
```

</TabItem>
<TabItem value="list">

```json
ec2:DescribeRouteTables
```

</TabItem>
</Tabs>