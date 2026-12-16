---
title: instances
hide_title: false
hide_table_of_contents: false
keywords:
  - instances
  - lightsail
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the instances resource in the awscc lightsail service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>instance</code> resource or lists <code>instances</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>instances</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Lightsail::Instance</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.lightsail.instances" /></td></tr>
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
    "name": "support_code",
    "type": "string",
    "description": "Support code to help identify any issues"
  },
  {
    "name": "resource_type",
    "type": "string",
    "description": "Resource type of Lightsail instance."
  },
  {
    "name": "is_static_ip",
    "type": "boolean",
    "description": "Is the IP Address of the Instance is the static IP"
  },
  {
    "name": "private_ip_address",
    "type": "string",
    "description": "Private IP Address of the Instance"
  },
  {
    "name": "public_ip_address",
    "type": "string",
    "description": "Public IP Address of the Instance"
  },
  {
    "name": "ipv6_addresses",
    "type": "array",
    "description": "IPv6 addresses of the instance"
  },
  {
    "name": "location",
    "type": "object",
    "description": "Location of a resource.",
    "children": [
      {
        "name": "availability_zone",
        "type": "string",
        "description": "The Availability Zone in which to create your instance. Use the following format: us-east-2a (case sensitive). Be sure to add the include Availability Zones parameter to your request."
      },
      {
        "name": "region_name",
        "type": "string",
        "description": "The Region Name in which to create your instance."
      }
    ]
  },
  {
    "name": "hardware",
    "type": "object",
    "description": "Hardware of the Instance.",
    "children": [
      {
        "name": "cpu_count",
        "type": "integer",
        "description": "CPU count of the Instance."
      },
      {
        "name": "ram_size_in_gb",
        "type": "integer",
        "description": "RAM Size of the Instance."
      },
      {
        "name": "disks",
        "type": "array",
        "description": "Disks attached to the Instance.",
        "children": [
          {
            "name": "disk_name",
            "type": "string",
            "description": "The names to use for your new Lightsail disk."
          },
          {
            "name": "size_in_gb",
            "type": "string",
            "description": "Size of the disk attached to the Instance."
          },
          {
            "name": "is_system_disk",
            "type": "boolean",
            "description": "Is the Attached disk is the system disk of the Instance."
          },
          {
            "name": "i_op_s",
            "type": "integer",
            "description": "IOPS of disk."
          },
          {
            "name": "path",
            "type": "string",
            "description": "Path of the disk attached to the instance."
          },
          {
            "name": "attached_to",
            "type": "string",
            "description": "Instance attached to the disk."
          },
          {
            "name": "attachment_state",
            "type": "string",
            "description": "Attachment state of the disk."
          }
        ]
      }
    ]
  },
  {
    "name": "state",
    "type": "object",
    "description": "Current State of the Instance.",
    "children": [
      {
        "name": "code",
        "type": "integer",
        "description": "Status code of the Instance."
      },
      {
        "name": "name",
        "type": "string",
        "description": "Status code of the Instance."
      }
    ]
  },
  {
    "name": "networking",
    "type": "object",
    "description": "Networking of the Instance.",
    "children": [
      {
        "name": "ports",
        "type": "array",
        "description": "Ports to the Instance.",
        "children": [
          {
            "name": "from_port",
            "type": "integer",
            "description": "From Port of the Instance."
          },
          {
            "name": "to_port",
            "type": "integer",
            "description": "To Port of the Instance."
          },
          {
            "name": "protocol",
            "type": "string",
            "description": "Port Protocol of the Instance."
          },
          {
            "name": "access_from",
            "type": "string",
            "description": "Access From Protocol of the Instance."
          },
          {
            "name": "access_type",
            "type": "string",
            "description": "Access Type Protocol of the Instance."
          },
          {
            "name": "common_name",
            "type": "string",
            "description": "CommonName for Protocol of the Instance."
          },
          {
            "name": "access_direction",
            "type": "string",
            "description": "Access Direction for Protocol of the Instance(inbound/outbound)."
          },
          {
            "name": "ipv6_cidrs",
            "type": "array",
            "description": "IPv6 Cidrs"
          },
          {
            "name": "cidr_list_aliases",
            "type": "array",
            "description": "cidr List Aliases"
          },
          {
            "name": "cidrs",
            "type": "array",
            "description": "cidrs"
          }
        ]
      },
      {
        "name": "monthly_transfer",
        "type": "object",
        "description": "Monthly Transfer of the Instance.",
        "children": [
          {
            "name": "gb_per_month_allocated",
            "type": "string",
            "description": "GbPerMonthAllocated of the Instance."
          }
        ]
      }
    ]
  },
  {
    "name": "user_name",
    "type": "string",
    "description": "Username of the  Lightsail instance."
  },
  {
    "name": "ssh_key_name",
    "type": "string",
    "description": "SSH Key Name of the  Lightsail instance."
  },
  {
    "name": "instance_name",
    "type": "string",
    "description": "The names to use for your new Lightsail instance."
  },
  {
    "name": "availability_zone",
    "type": "string",
    "description": "The Availability Zone in which to create your instance. Use the following format: us-east-2a (case sensitive). Be sure to add the include Availability Zones parameter to your request."
  },
  {
    "name": "bundle_id",
    "type": "string",
    "description": "The bundle of specification information for your virtual private server (or instance ), including the pricing plan (e.g., micro_1_0 )."
  },
  {
    "name": "blueprint_id",
    "type": "string",
    "description": "The ID for a virtual private server image (e.g., app_wordpress_4_4 or app_lamp_7_0 ). Use the get blueprints operation to return a list of available images (or blueprints )."
  },
  {
    "name": "add_ons",
    "type": "array",
    "description": "An array of objects representing the add-ons to enable for the new instance.",
    "children": [
      {
        "name": "add_on_type",
        "type": "string",
        "description": "The add-on type"
      },
      {
        "name": "status",
        "type": "string",
        "description": "Status of the Addon"
      },
      {
        "name": "auto_snapshot_add_on_request",
        "type": "object",
        "description": "An object that represents additional parameters when enabling or modifying the automatic snapshot add-on",
        "children": [
          {
            "name": "snapshot_time_of_day",
            "type": "string",
            "description": "The daily time when an automatic snapshot will be created."
          }
        ]
      }
    ]
  },
  {
    "name": "user_data",
    "type": "string",
    "description": "A launch script you can create that configures a server with additional user data. For example, you might want to run apt-get -y update."
  },
  {
    "name": "key_pair_name",
    "type": "string",
    "description": "The name of your key pair."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource.",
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
    "name": "instance_arn",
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
<TabItem value="list">

<SchemaTable fields={[
  {
    "name": "instance_name",
    "type": "string",
    "description": "The names to use for your new Lightsail instance."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-lightsail-instance.html"><code>AWS::Lightsail::Instance</code></a>.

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
    <td><code>instances</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="InstanceName, BlueprintId, BundleId, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>instances</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>instances</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>instances_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>instances</code></td>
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

Gets all properties from an individual <code>instance</code>.
```sql
SELECT
  region,
  support_code,
  resource_type,
  is_static_ip,
  private_ip_address,
  public_ip_address,
  ipv6_addresses,
  location,
  hardware,
  state,
  networking,
  user_name,
  ssh_key_name,
  instance_name,
  availability_zone,
  bundle_id,
  blueprint_id,
  add_ons,
  user_data,
  key_pair_name,
  tags,
  instance_arn
FROM awscc.lightsail.instances
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ instance_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>instances</code> in a region.
```sql
SELECT
  region,
  instance_name
FROM awscc.lightsail.instances_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>instance</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.lightsail.instances (
  InstanceName,
  BundleId,
  BlueprintId,
  region
)
SELECT
  '{{ instance_name }}',
  '{{ bundle_id }}',
  '{{ blueprint_id }}',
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
INSERT INTO awscc.lightsail.instances (
  Location,
  Hardware,
  State,
  Networking,
  InstanceName,
  AvailabilityZone,
  BundleId,
  BlueprintId,
  AddOns,
  UserData,
  KeyPairName,
  Tags,
  region
)
SELECT
  '{{ location }}',
  '{{ hardware }}',
  '{{ state }}',
  '{{ networking }}',
  '{{ instance_name }}',
  '{{ availability_zone }}',
  '{{ bundle_id }}',
  '{{ blueprint_id }}',
  '{{ add_ons }}',
  '{{ user_data }}',
  '{{ key_pair_name }}',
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
  - name: instance
    props:
      - name: location
        value:
          availability_zone: '{{ availability_zone }}'
          region_name: '{{ region_name }}'
      - name: hardware
        value:
          cpu_count: '{{ cpu_count }}'
          ram_size_in_gb: '{{ ram_size_in_gb }}'
          disks:
            - disk_name: '{{ disk_name }}'
              size_in_gb: '{{ size_in_gb }}'
              is_system_disk: '{{ is_system_disk }}'
              i_op_s: '{{ i_op_s }}'
              path: '{{ path }}'
              attached_to: '{{ attached_to }}'
              attachment_state: '{{ attachment_state }}'
      - name: state
        value:
          code: '{{ code }}'
          name: '{{ name }}'
      - name: networking
        value:
          ports:
            - from_port: '{{ from_port }}'
              to_port: '{{ to_port }}'
              protocol: '{{ protocol }}'
              access_from: '{{ access_from }}'
              access_type: '{{ access_type }}'
              common_name: '{{ common_name }}'
              access_direction: '{{ access_direction }}'
              ipv6_cidrs:
                - '{{ ipv6_cidrs[0] }}'
              cidr_list_aliases:
                - '{{ cidr_list_aliases[0] }}'
              cidrs:
                - '{{ cidrs[0] }}'
          monthly_transfer:
            gb_per_month_allocated: '{{ gb_per_month_allocated }}'
      - name: instance_name
        value: '{{ instance_name }}'
      - name: availability_zone
        value: '{{ availability_zone }}'
      - name: bundle_id
        value: '{{ bundle_id }}'
      - name: blueprint_id
        value: '{{ blueprint_id }}'
      - name: add_ons
        value:
          - add_on_type: '{{ add_on_type }}'
            status: '{{ status }}'
            auto_snapshot_add_on_request:
              snapshot_time_of_day: '{{ snapshot_time_of_day }}'
      - name: user_data
        value: '{{ user_data }}'
      - name: key_pair_name
        value: '{{ key_pair_name }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>instance</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.lightsail.instances
SET PatchDocument = string('{{ {
    "AddOns": add_ons,
    "UserData": user_data,
    "KeyPairName": key_pair_name,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ instance_name }}'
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
DELETE FROM awscc.lightsail.instances
WHERE
  Identifier = '{{ instance_name }}' AND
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

To operate on the <code>instances</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
      { label: 'Update', value: 'update', },
    ]
}>
<TabItem value="create">

```json
lightsail:CreateInstances,
lightsail:GetInstances,
lightsail:EnableAddOn,
lightsail:GetInstance,
lightsail:DisableAddOn,
lightsail:PutInstancePublicPorts,
lightsail:AttachDisk,
lightsail:DetachDisk,
lightsail:StartInstance,
lightsail:StopInstance,
lightsail:GetDisk,
lightsail:GetRegions,
lightsail:TagResource,
lightsail:UntagResource
```

</TabItem>
<TabItem value="read">

```json
lightsail:GetInstances,
lightsail:GetInstance
```

</TabItem>
<TabItem value="delete">

```json
lightsail:GetInstances,
lightsail:GetInstance,
lightsail:DeleteInstance
```

</TabItem>
<TabItem value="list">

```json
lightsail:GetInstances
```

</TabItem>
<TabItem value="update">

```json
lightsail:GetInstances,
lightsail:GetInstance,
lightsail:DeleteInstance,
lightsail:EnableAddOn,
lightsail:DisableAddOn,
lightsail:PutInstancePublicPorts,
lightsail:AttachDisk,
lightsail:DetachDisk,
lightsail:StartInstance,
lightsail:StopInstance,
lightsail:GetDisk,
lightsail:TagResource,
lightsail:UntagResource
```

</TabItem>
</Tabs>