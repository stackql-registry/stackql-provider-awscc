---
title: ipam_pools
hide_title: false
hide_table_of_contents: false
keywords:
  - ipam_pools
  - ec2
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ipam_pools resource in the awscc ec2 service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>ipam_pool</code> resource or lists <code>ipam_pools</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>ipam_pools</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Schema of AWS::EC2::IPAMPool Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.ec2.ipam_pools" /></td></tr>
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
    "name": "ipam_pool_id",
    "type": "string",
    "description": "Id of the IPAM Pool."
  },
  {
    "name": "address_family",
    "type": "string",
    "description": "The address family of the address space in this pool. Either IPv4 or IPv6."
  },
  {
    "name": "allocation_min_netmask_length",
    "type": "integer",
    "description": "The minimum allowed netmask length for allocations made from this pool."
  },
  {
    "name": "allocation_default_netmask_length",
    "type": "integer",
    "description": "The default netmask length for allocations made from this pool. This value is used when the netmask length of an allocation isn't specified."
  },
  {
    "name": "allocation_max_netmask_length",
    "type": "integer",
    "description": "The maximum allowed netmask length for allocations made from this pool."
  },
  {
    "name": "allocation_resource_tags",
    "type": "array",
    "description": "When specified, an allocation will not be allowed unless a resource has a matching set of tags.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key name of the tag. You can specify a value that is 1 to 128 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for the tag. You can specify a value that is 0 to 256 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      }
    ]
  },
  {
    "name": "arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the IPAM Pool."
  },
  {
    "name": "auto_import",
    "type": "boolean",
    "description": "Determines what to do if IPAM discovers resources that haven't been assigned an allocation. If set to true, an allocation will be made automatically."
  },
  {
    "name": "aws_service",
    "type": "string",
    "description": "Limits which service in Amazon Web Services that the pool can be used in."
  },
  {
    "name": "description",
    "type": "string",
    "description": ""
  },
  {
    "name": "ipam_scope_id",
    "type": "string",
    "description": "The Id of the scope this pool is a part of."
  },
  {
    "name": "ipam_scope_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the scope this pool is a part of."
  },
  {
    "name": "ipam_scope_type",
    "type": "string",
    "description": "Determines whether this scope contains publicly routable space or space for a private network"
  },
  {
    "name": "ipam_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the IPAM this pool is a part of."
  },
  {
    "name": "locale",
    "type": "string",
    "description": "The region of this pool. If not set, this will default to \"None\" which will disable non-custom allocations. If the locale has been specified for the source pool, this value must match."
  },
  {
    "name": "pool_depth",
    "type": "integer",
    "description": "The depth of this pool in the source pool hierarchy."
  },
  {
    "name": "provisioned_cidrs",
    "type": "array",
    "description": "A list of cidrs representing the address space available for allocation in this pool.",
    "children": [
      {
        "name": "cidr",
        "type": "string",
        "description": "Represents a single IPv4 or IPv6 CIDR"
      }
    ]
  },
  {
    "name": "public_ip_source",
    "type": "string",
    "description": "The IP address source for pools in the public scope. Only used for provisioning IP address CIDRs to pools in the public scope. Default is <code>byoip</code>."
  },
  {
    "name": "publicly_advertisable",
    "type": "boolean",
    "description": "Determines whether or not address space from this pool is publicly advertised. Must be set if and only if the pool is IPv6."
  },
  {
    "name": "source_ipam_pool_id",
    "type": "string",
    "description": "The Id of this pool's source. If set, all space provisioned in this pool must be free space provisioned in the parent pool."
  },
  {
    "name": "source_resource",
    "type": "object",
    "description": "The resource associated with this pool's space. Depending on the ResourceType, setting a SourceResource changes which space can be provisioned in this pool and which types of resources can receive allocations",
    "children": [
      {
        "name": "resource_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "resource_type",
        "type": "string",
        "description": ""
      },
      {
        "name": "resource_region",
        "type": "string",
        "description": ""
      },
      {
        "name": "resource_owner",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "state",
    "type": "string",
    "description": "The state of this pool. This can be one of the following values: \"create-in-progress\", \"create-complete\", \"modify-in-progress\", \"modify-complete\", \"delete-in-progress\", or \"delete-complete\""
  },
  {
    "name": "state_message",
    "type": "string",
    "description": "An explanation of how the pool arrived at it current state."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource."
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
    "name": "ipam_pool_id",
    "type": "string",
    "description": "Id of the IPAM Pool."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ec2-ipampool.html"><code>AWS::EC2::IPAMPool</code></a>.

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
    <td><code>ipam_pools</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="IpamScopeId, AddressFamily, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>ipam_pools</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>ipam_pools</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>ipam_pools_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>ipam_pools</code></td>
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

Gets all properties from an individual <code>ipam_pool</code>.
```sql
SELECT
  region,
  ipam_pool_id,
  address_family,
  allocation_min_netmask_length,
  allocation_default_netmask_length,
  allocation_max_netmask_length,
  allocation_resource_tags,
  arn,
  auto_import,
  aws_service,
  description,
  ipam_scope_id,
  ipam_scope_arn,
  ipam_scope_type,
  ipam_arn,
  locale,
  pool_depth,
  provisioned_cidrs,
  public_ip_source,
  publicly_advertisable,
  source_ipam_pool_id,
  source_resource,
  state,
  state_message,
  tags
FROM awscc.ec2.ipam_pools
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ ipam_pool_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>ipam_pools</code> in a region.
```sql
SELECT
  region,
  ipam_pool_id
FROM awscc.ec2.ipam_pools_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>ipam_pool</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.ec2.ipam_pools (
  AddressFamily,
  IpamScopeId,
  region
)
SELECT
  '{{ address_family }}',
  '{{ ipam_scope_id }}',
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
INSERT INTO awscc.ec2.ipam_pools (
  AddressFamily,
  AllocationMinNetmaskLength,
  AllocationDefaultNetmaskLength,
  AllocationMaxNetmaskLength,
  AllocationResourceTags,
  AutoImport,
  AwsService,
  Description,
  IpamScopeId,
  Locale,
  ProvisionedCidrs,
  PublicIpSource,
  PubliclyAdvertisable,
  SourceIpamPoolId,
  SourceResource,
  Tags,
  region
)
SELECT
  '{{ address_family }}',
  '{{ allocation_min_netmask_length }}',
  '{{ allocation_default_netmask_length }}',
  '{{ allocation_max_netmask_length }}',
  '{{ allocation_resource_tags }}',
  '{{ auto_import }}',
  '{{ aws_service }}',
  '{{ description }}',
  '{{ ipam_scope_id }}',
  '{{ locale }}',
  '{{ provisioned_cidrs }}',
  '{{ public_ip_source }}',
  '{{ publicly_advertisable }}',
  '{{ source_ipam_pool_id }}',
  '{{ source_resource }}',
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
  - name: ipam_pool
    props:
      - name: address_family
        value: '{{ address_family }}'
      - name: allocation_min_netmask_length
        value: '{{ allocation_min_netmask_length }}'
      - name: allocation_default_netmask_length
        value: '{{ allocation_default_netmask_length }}'
      - name: allocation_max_netmask_length
        value: '{{ allocation_max_netmask_length }}'
      - name: allocation_resource_tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: auto_import
        value: '{{ auto_import }}'
      - name: aws_service
        value: '{{ aws_service }}'
      - name: description
        value: '{{ description }}'
      - name: ipam_scope_id
        value: '{{ ipam_scope_id }}'
      - name: locale
        value: '{{ locale }}'
      - name: provisioned_cidrs
        value:
          - cidr: '{{ cidr }}'
      - name: public_ip_source
        value: '{{ public_ip_source }}'
      - name: publicly_advertisable
        value: '{{ publicly_advertisable }}'
      - name: source_ipam_pool_id
        value: '{{ source_ipam_pool_id }}'
      - name: source_resource
        value:
          resource_id: '{{ resource_id }}'
          resource_type: '{{ resource_type }}'
          resource_region: '{{ resource_region }}'
          resource_owner: '{{ resource_owner }}'
      - name: tags
        value:
          - null`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>ipam_pool</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.ec2.ipam_pools
SET PatchDocument = string('{{ {
    "AllocationMinNetmaskLength": allocation_min_netmask_length,
    "AllocationDefaultNetmaskLength": allocation_default_netmask_length,
    "AllocationMaxNetmaskLength": allocation_max_netmask_length,
    "AllocationResourceTags": allocation_resource_tags,
    "AutoImport": auto_import,
    "Description": description,
    "ProvisionedCidrs": provisioned_cidrs,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ ipam_pool_id }}'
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
DELETE FROM awscc.ec2.ipam_pools
WHERE
  Identifier = '{{ ipam_pool_id }}' AND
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

To operate on the <code>ipam_pools</code> resource, the following permissions are required:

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
ec2:CreateIpamPool,
ec2:DescribeIpamPools,
ec2:ProvisionIpamPoolCidr,
ec2:GetIpamPoolCidrs,
ec2:CreateTags
```

</TabItem>
<TabItem value="read">

```json
ec2:DescribeIpamPools,
ec2:GetIpamPoolCidrs
```

</TabItem>
<TabItem value="update">

```json
ec2:ModifyIpamPool,
ec2:DescribeIpamPools,
ec2:GetIpamPoolCidrs,
ec2:ProvisionIpamPoolCidr,
ec2:DeprovisionIpamPoolCidr,
ec2:CreateTags,
ec2:DeleteTags
```

</TabItem>
<TabItem value="delete">

```json
ec2:DeleteIpamPool,
ec2:DescribeIpamPools,
ec2:GetIpamPoolCidrs,
ec2:DeprovisionIpamPoolCidr,
ec2:DeleteTags
```

</TabItem>
<TabItem value="list">

```json
ec2:DescribeIpamPools
```

</TabItem>
</Tabs>