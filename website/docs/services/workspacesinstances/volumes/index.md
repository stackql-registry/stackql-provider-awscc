---
title: volumes
hide_title: false
hide_table_of_contents: false
keywords:
  - volumes
  - workspacesinstances
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the volumes resource in the awscc workspacesinstances service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>volume</code> resource or lists <code>volumes</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>volumes</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::WorkspacesInstances::Volume - Manages WorkSpaces Volume resources</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.workspacesinstances.volumes" /></td></tr>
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
    "name": "volume_id",
    "type": "string",
    "description": "Unique identifier for the volume"
  },
  {
    "name": "availability_zone",
    "type": "string",
    "description": "The Availability Zone in which to create the volume"
  },
  {
    "name": "encrypted",
    "type": "boolean",
    "description": "Indicates whether the volume should be encrypted"
  },
  {
    "name": "iops",
    "type": "integer",
    "description": "The number of I/O operations per second (IOPS)"
  },
  {
    "name": "kms_key_id",
    "type": "string",
    "description": "The identifier of the AWS Key Management Service (AWS KMS) customer master key (CMK) to use for Amazon EBS encryption"
  },
  {
    "name": "size_in_gb",
    "type": "integer",
    "description": "The size of the volume, in GiBs"
  },
  {
    "name": "snapshot_id",
    "type": "string",
    "description": "The snapshot from which to create the volume"
  },
  {
    "name": "throughput",
    "type": "integer",
    "description": "The throughput to provision for a volume, with a maximum of 1,000 MiB/s"
  },
  {
    "name": "volume_type",
    "type": "string",
    "description": "The volume type"
  },
  {
    "name": "tag_specifications",
    "type": "array",
    "description": "The tags passed to EBS volume",
    "children": [
      {
        "name": "resource_type",
        "type": "string",
        "description": ""
      },
      {
        "name": "tags",
        "type": "array",
        "description": "The tags to apply to the resource",
        "children": [
          {
            "name": "key",
            "type": "string",
            "description": "The key name of the tag"
          },
          {
            "name": "value",
            "type": "string",
            "description": "The value for the tag"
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
    "name": "volume_id",
    "type": "string",
    "description": "Unique identifier for the volume"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-workspacesinstances-volume.html"><code>AWS::WorkspacesInstances::Volume</code></a>.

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
    <td><code>volumes</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="AvailabilityZone, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>volumes</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>volumes_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>volumes</code></td>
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

Gets all properties from an individual <code>volume</code>.
```sql
SELECT
  region,
  volume_id,
  availability_zone,
  encrypted,
  iops,
  kms_key_id,
  size_in_gb,
  snapshot_id,
  throughput,
  volume_type,
  tag_specifications
FROM awscc.workspacesinstances.volumes
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ volume_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>volumes</code> in a region.
```sql
SELECT
  region,
  volume_id
FROM awscc.workspacesinstances.volumes_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>volume</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.workspacesinstances.volumes (
  AvailabilityZone,
  region
)
SELECT
  '{{ availability_zone }}',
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
INSERT INTO awscc.workspacesinstances.volumes (
  AvailabilityZone,
  Encrypted,
  Iops,
  KmsKeyId,
  SizeInGB,
  SnapshotId,
  Throughput,
  VolumeType,
  TagSpecifications,
  region
)
SELECT
  '{{ availability_zone }}',
  '{{ encrypted }}',
  '{{ iops }}',
  '{{ kms_key_id }}',
  '{{ size_in_gb }}',
  '{{ snapshot_id }}',
  '{{ throughput }}',
  '{{ volume_type }}',
  '{{ tag_specifications }}',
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
  - name: volume
    props:
      - name: availability_zone
        value: '{{ availability_zone }}'
      - name: encrypted
        value: '{{ encrypted }}'
      - name: iops
        value: '{{ iops }}'
      - name: kms_key_id
        value: '{{ kms_key_id }}'
      - name: size_in_gb
        value: '{{ size_in_gb }}'
      - name: snapshot_id
        value: '{{ snapshot_id }}'
      - name: throughput
        value: '{{ throughput }}'
      - name: volume_type
        value: '{{ volume_type }}'
      - name: tag_specifications
        value:
          - resource_type: '{{ resource_type }}'
            tags:
              - key: '{{ key }}'
                value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.workspacesinstances.volumes
WHERE
  Identifier = '{{ volume_id }}' AND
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

To operate on the <code>volumes</code> resource, the following permissions are required:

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
workspaces-instances:CreateVolume,
ec2:CreateVolume,
ec2:CreateTags
```

</TabItem>
<TabItem value="read">

```json
ec2:DescribeVolumes
```

</TabItem>
<TabItem value="delete">

```json
workspaces-instances:DeleteVolume,
ec2:DescribeVolumes,
ec2:DeleteVolume
```

</TabItem>
<TabItem value="list">

```json
ec2:DescribeVolumes
```

</TabItem>
</Tabs>