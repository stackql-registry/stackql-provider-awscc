---
title: devices
hide_title: false
hide_table_of_contents: false
keywords:
  - devices
  - networkmanager
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the devices resource in the awscc networkmanager service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>device</code> resource or lists <code>devices</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>devices</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The AWS::NetworkManager::Device type describes a device.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.networkmanager.devices" /></td></tr>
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
    "name": "device_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the device."
  },
  {
    "name": "device_id",
    "type": "string",
    "description": "The ID of the device."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of the device."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "The tags for the device.",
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
    "name": "global_network_id",
    "type": "string",
    "description": "The ID of the global network."
  },
  {
    "name": "aws_location",
    "type": "object",
    "description": "The Amazon Web Services location of the device, if applicable.",
    "children": [
      {
        "name": "zone",
        "type": "string",
        "description": "The Zone that the device is located in. Specify the ID of an Availability Zone, Local Zone, Wavelength Zone, or an Outpost."
      },
      {
        "name": "subnet_arn",
        "type": "string",
        "description": "The Amazon Resource Name (ARN) of the subnet that the device is located in."
      }
    ]
  },
  {
    "name": "location",
    "type": "object",
    "description": "The site location.",
    "children": [
      {
        "name": "address",
        "type": "string",
        "description": "The physical address."
      },
      {
        "name": "latitude",
        "type": "string",
        "description": "The latitude."
      },
      {
        "name": "longitude",
        "type": "string",
        "description": "The longitude."
      }
    ]
  },
  {
    "name": "model",
    "type": "string",
    "description": "The device model"
  },
  {
    "name": "serial_number",
    "type": "string",
    "description": "The device serial number."
  },
  {
    "name": "site_id",
    "type": "string",
    "description": "The site ID."
  },
  {
    "name": "type",
    "type": "string",
    "description": "The device type."
  },
  {
    "name": "vendor",
    "type": "string",
    "description": "The device vendor."
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "The date and time that the device was created."
  },
  {
    "name": "state",
    "type": "string",
    "description": "The state of the device."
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
    "name": "device_id",
    "type": "string",
    "description": "The ID of the device."
  },
  {
    "name": "global_network_id",
    "type": "string",
    "description": "The ID of the global network."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-networkmanager-device.html"><code>AWS::NetworkManager::Device</code></a>.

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
    <td><code>devices</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="GlobalNetworkId, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>devices</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>devices</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>devices_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>devices</code></td>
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

Gets all properties from an individual <code>device</code>.
```sql
SELECT
  region,
  device_arn,
  device_id,
  description,
  tags,
  global_network_id,
  aws_location,
  location,
  model,
  serial_number,
  site_id,
  type,
  vendor,
  created_at,
  state
FROM awscc.networkmanager.devices
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ global_network_id }}|{{ device_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>devices</code> in a region.
```sql
SELECT
  region,
  global_network_id,
  device_id
FROM awscc.networkmanager.devices_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>device</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.networkmanager.devices (
  GlobalNetworkId,
  region
)
SELECT
  '{{ global_network_id }}',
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
INSERT INTO awscc.networkmanager.devices (
  Description,
  Tags,
  GlobalNetworkId,
  AWSLocation,
  Location,
  Model,
  SerialNumber,
  SiteId,
  Type,
  Vendor,
  region
)
SELECT
  '{{ description }}',
  '{{ tags }}',
  '{{ global_network_id }}',
  '{{ aws_location }}',
  '{{ location }}',
  '{{ model }}',
  '{{ serial_number }}',
  '{{ site_id }}',
  '{{ type }}',
  '{{ vendor }}',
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
  - name: device
    props:
      - name: description
        value: '{{ description }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: global_network_id
        value: '{{ global_network_id }}'
      - name: aws_location
        value:
          zone: '{{ zone }}'
          subnet_arn: '{{ subnet_arn }}'
      - name: location
        value:
          address: '{{ address }}'
          latitude: '{{ latitude }}'
          longitude: '{{ longitude }}'
      - name: model
        value: '{{ model }}'
      - name: serial_number
        value: '{{ serial_number }}'
      - name: site_id
        value: '{{ site_id }}'
      - name: type
        value: '{{ type }}'
      - name: vendor
        value: '{{ vendor }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>device</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.networkmanager.devices
SET PatchDocument = string('{{ {
    "Description": description,
    "Tags": tags,
    "AWSLocation": aws_location,
    "Location": location,
    "Model": model,
    "SerialNumber": serial_number,
    "SiteId": site_id,
    "Type": type,
    "Vendor": vendor
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ global_network_id }}|{{ device_id }}'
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
DELETE FROM awscc.networkmanager.devices
WHERE
  Identifier = '{{ global_network_id }}|{{ device_id }}' AND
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

To operate on the <code>devices</code> resource, the following permissions are required:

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
networkmanager:CreateDevice,
networkmanager:GetDevices,
networkmanager:TagResource
```

</TabItem>
<TabItem value="read">

```json
networkmanager:GetDevices
```

</TabItem>
<TabItem value="update">

```json
networkmanager:UpdateDevice,
networkmanager:ListTagsForResource,
networkmanager:GetDevices,
networkmanager:TagResource,
networkmanager:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
networkmanager:GetDevices,
networkmanager:DeleteDevice
```

</TabItem>
<TabItem value="list">

```json
networkmanager:GetDevices
```

</TabItem>
</Tabs>