---
title: eips
hide_title: false
hide_table_of_contents: false
keywords:
  - eips
  - ec2
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the eips resource in the awscc ec2 service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>eip</code> resource or lists <code>eips</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>eips</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td><details><summary>Specifies an Elastic IP (EIP) address and can, optionally, associate it with an Amazon EC2 instance.</summary>You can allocate an Elastic IP address from an address pool owned by AWS or from an address pool created from a public IPv4 address range that you have brought to AWS for use with your AWS resources using bring your own IP addresses (BYOIP). For more information, see <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-byoip.html">Bring Your Own IP Addresses (BYOIP)</a> in the <i>Amazon EC2 User Guide</i>.<br />For more information, see <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html">Elastic IP Addresses</a> in the <i>Amazon EC2 User Guide</i>.</details></td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.ec2.eips" /></td></tr>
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
    "name": "public_ip",
    "type": "string",
    "description": ""
  },
  {
    "name": "allocation_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "domain",
    "type": "string",
    "description": "<details><summary>The network (<code>vpc</code>).</summary>If you define an Elastic IP address and associate it with a VPC that is defined in the same template, you must declare a dependency on the VPC-gateway attachment by using the <a href=\"https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-attribute-dependson.html\">DependsOn Attribute</a> on this resource.</details>"
  },
  {
    "name": "network_border_group",
    "type": "string",
    "description": "<details><summary>A unique set of Availability Zones, Local Zones, or Wavelength Zones from which AWS advertises IP addresses. Use this parameter to limit the IP address to this location. IP addresses cannot move between network border groups.</summary>Use <a href=\"https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeAvailabilityZones.html\">DescribeAvailabilityZones</a> to view the network border groups.</details>"
  },
  {
    "name": "transfer_address",
    "type": "string",
    "description": "The Elastic IP address you are accepting for transfer. You can only accept one transferred address. For more information on Elastic IP address transfers, see <a href=\"https://docs.aws.amazon.com/vpc/latest/userguide/vpc-eips.html#transfer-EIPs-intro\">Transfer Elastic IP addresses</a> in the <i>Amazon Virtual Private Cloud User Guide</i>."
  },
  {
    "name": "instance_id",
    "type": "string",
    "description": "<details><summary>The ID of the instance.</summary>Updates to the <code>InstanceId</code> property may require <i>some interruptions</i>. Updates on an EIP reassociates the address on its associated resource.</details>"
  },
  {
    "name": "public_ipv4_pool",
    "type": "string",
    "description": "<details><summary>The ID of an address pool that you own. Use this parameter to let Amazon EC2 select an address from the address pool.</summary>Updates to the <code>PublicIpv4Pool</code> property may require <i>some interruptions</i>. Updates on an EIP reassociates the address on its associated resource.</details>"
  },
  {
    "name": "ipam_pool_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "address",
    "type": "string",
    "description": ""
  },
  {
    "name": "tags",
    "type": "array",
    "description": "<details><summary>Any tags assigned to the Elastic IP address.</summary>Updates to the <code>Tags</code> property may require <i>some interruptions</i>. Updates on an EIP reassociates the address on its associated resource.</details>",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The tag key."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The tag value."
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
    "name": "public_ip",
    "type": "string",
    "description": ""
  },
  {
    "name": "allocation_id",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ec2-eip.html"><code>AWS::EC2::EIP</code></a>.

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
    <td><code>eips</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>eips</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>eips</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>eips_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>eips</code></td>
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

Gets all properties from an individual <code>eip</code>.
```sql
SELECT
  region,
  public_ip,
  allocation_id,
  domain,
  network_border_group,
  transfer_address,
  instance_id,
  public_ipv4_pool,
  ipam_pool_id,
  address,
  tags
FROM awscc.ec2.eips
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ public_ip }}|{{ allocation_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>eips</code> in a region.
```sql
SELECT
  region,
  public_ip,
  allocation_id
FROM awscc.ec2.eips_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>eip</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.ec2.eips (
  Domain,
  NetworkBorderGroup,
  TransferAddress,
  InstanceId,
  PublicIpv4Pool,
  IpamPoolId,
  Address,
  Tags,
  region
)
SELECT
  '{{ domain }}',
  '{{ network_border_group }}',
  '{{ transfer_address }}',
  '{{ instance_id }}',
  '{{ public_ipv4_pool }}',
  '{{ ipam_pool_id }}',
  '{{ address }}',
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
<TabItem value="all">

```sql
/*+ create */
INSERT INTO awscc.ec2.eips (
  Domain,
  NetworkBorderGroup,
  TransferAddress,
  InstanceId,
  PublicIpv4Pool,
  IpamPoolId,
  Address,
  Tags,
  region
)
SELECT
  '{{ domain }}',
  '{{ network_border_group }}',
  '{{ transfer_address }}',
  '{{ instance_id }}',
  '{{ public_ipv4_pool }}',
  '{{ ipam_pool_id }}',
  '{{ address }}',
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
  - name: eip
    props:
      - name: domain
        value: '{{ domain }}'
      - name: network_border_group
        value: '{{ network_border_group }}'
      - name: transfer_address
        value: '{{ transfer_address }}'
      - name: instance_id
        value: '{{ instance_id }}'
      - name: public_ipv4_pool
        value: '{{ public_ipv4_pool }}'
      - name: ipam_pool_id
        value: '{{ ipam_pool_id }}'
      - name: address
        value: '{{ address }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>eip</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.ec2.eips
SET PatchDocument = string('{{ {
    "Domain": domain,
    "InstanceId": instance_id,
    "PublicIpv4Pool": public_ipv4_pool,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ public_ip }}|{{ allocation_id }}'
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
DELETE FROM awscc.ec2.eips
WHERE
  Identifier = '{{ public_ip }}|{{ allocation_id }}' AND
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

To operate on the <code>eips</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'Update', value: 'update', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
ec2:AllocateAddress,
ec2:AcceptAddressTransfer,
ec2:DescribeAddresses,
ec2:AssociateAddress,
ec2:CreateTags
```

</TabItem>
<TabItem value="read">

```json
ec2:DescribeAddresses
```

</TabItem>
<TabItem value="delete">

```json
ec2:ReleaseAddress,
ec2:DescribeAddresses,
ec2:DisassociateAddress
```

</TabItem>
<TabItem value="update">

```json
ec2:DescribeAddresses,
ec2:DisassociateAddress,
ec2:DeleteTags,
ec2:CreateTags,
ec2:AssociateAddress
```

</TabItem>
<TabItem value="list">

```json
ec2:DescribeAddresses
```

</TabItem>
</Tabs>