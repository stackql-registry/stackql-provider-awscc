---
title: locationf_sx_ontaps
hide_title: false
hide_table_of_contents: false
keywords:
  - locationf_sx_ontaps
  - datasync
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the locationf_sx_ontaps resource in the awscc datasync service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>locationf_sx_ontap</code> resource or lists <code>locationf_sx_ontaps</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>locationf_sx_ontaps</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource schema for AWS::DataSync::LocationFSxONTAP.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.datasync.locationf_sx_ontaps" /></td></tr>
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
    "name": "storage_virtual_machine_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) for the FSx ONTAP SVM."
  },
  {
    "name": "fsx_filesystem_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) for the FSx ONAP file system."
  },
  {
    "name": "security_group_arns",
    "type": "array",
    "description": "The ARNs of the security groups that are to use to configure the FSx ONTAP file system."
  },
  {
    "name": "protocol",
    "type": "object",
    "description": "Configuration settings for NFS or SMB protocol.",
    "children": [
      {
        "name": "n_fs",
        "type": "object",
        "description": "NFS protocol configuration for FSx ONTAP file system.",
        "children": [
          {
            "name": "mount_options",
            "type": "object",
            "description": "The NFS mount options that DataSync can use to mount your NFS share.",
            "children": [
              {
                "name": "version",
                "type": "string",
                "description": "The specific NFS version that you want DataSync to use to mount your NFS share."
              }
            ]
          }
        ]
      },
      {
        "name": "s_mb",
        "type": "object",
        "description": "SMB protocol configuration for FSx ONTAP file system.",
        "children": [
          {
            "name": "mount_options",
            "type": "object",
            "description": "The mount options used by DataSync to access the SMB server.",
            "children": [
              {
                "name": "version",
                "type": "string",
                "description": "The specific SMB version that you want DataSync to use to mount your SMB share."
              }
            ]
          },
          {
            "name": "domain",
            "type": "string",
            "description": "The name of the Windows domain that the SMB server belongs to."
          },
          {
            "name": "password",
            "type": "string",
            "description": "The password of the user who can mount the share and has the permissions to access files and folders in the SMB share."
          },
          {
            "name": "user",
            "type": "string",
            "description": "The user who can mount the share, has the permissions to access files and folders in the SMB share."
          }
        ]
      }
    ]
  },
  {
    "name": "subdirectory",
    "type": "string",
    "description": "A subdirectory in the location's path."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key for an AWS resource tag."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for an AWS resource tag."
      }
    ]
  },
  {
    "name": "location_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the Amazon FSx ONTAP file system location that is created."
  },
  {
    "name": "location_uri",
    "type": "string",
    "description": "The URL of the FSx ONTAP file system that was described."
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
    "name": "location_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the Amazon FSx ONTAP file system location that is created."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-datasync-locationfsxontap.html"><code>AWS::DataSync::LocationFSxONTAP</code></a>.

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
    <td><code>locationf_sx_ontaps</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="SecurityGroupArns, StorageVirtualMachineArn, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>locationf_sx_ontaps</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>locationf_sx_ontaps</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>locationf_sx_ontaps_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>locationf_sx_ontaps</code></td>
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

Gets all properties from an individual <code>locationf_sx_ontap</code>.
```sql
SELECT
  region,
  storage_virtual_machine_arn,
  fsx_filesystem_arn,
  security_group_arns,
  protocol,
  subdirectory,
  tags,
  location_arn,
  location_uri
FROM awscc.datasync.locationf_sx_ontaps
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ location_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>locationf_sx_ontaps</code> in a region.
```sql
SELECT
  region,
  location_arn
FROM awscc.datasync.locationf_sx_ontaps_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>locationf_sx_ontap</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.datasync.locationf_sx_ontaps (
  StorageVirtualMachineArn,
  SecurityGroupArns,
  region
)
SELECT
  '{{ storage_virtual_machine_arn }}',
  '{{ security_group_arns }}',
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
INSERT INTO awscc.datasync.locationf_sx_ontaps (
  StorageVirtualMachineArn,
  SecurityGroupArns,
  Protocol,
  Subdirectory,
  Tags,
  region
)
SELECT
  '{{ storage_virtual_machine_arn }}',
  '{{ security_group_arns }}',
  '{{ protocol }}',
  '{{ subdirectory }}',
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
  - name: locationf_sx_ontap
    props:
      - name: storage_virtual_machine_arn
        value: '{{ storage_virtual_machine_arn }}'
      - name: security_group_arns
        value:
          - '{{ security_group_arns[0] }}'
      - name: protocol
        value:
          n_fs:
            mount_options:
              version: '{{ version }}'
          s_mb:
            mount_options:
              version: '{{ version }}'
            domain: '{{ domain }}'
            password: '{{ password }}'
            user: '{{ user }}'
      - name: subdirectory
        value: '{{ subdirectory }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>locationf_sx_ontap</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.datasync.locationf_sx_ontaps
SET PatchDocument = string('{{ {
    "Protocol": protocol,
    "Subdirectory": subdirectory,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ location_arn }}'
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
DELETE FROM awscc.datasync.locationf_sx_ontaps
WHERE
  Identifier = '{{ location_arn }}' AND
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

To operate on the <code>locationf_sx_ontaps</code> resource, the following permissions are required:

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
datasync:CreateLocationFsxOntap,
datasync:DescribeLocationFsxOntap,
datasync:ListTagsForResource,
datasync:TagResource,
fsx:DescribeStorageVirtualMachines,
fsx:DescribeFileSystems,
ec2:DescribeNetworkInterfaces,
ec2:DescribeSubnets,
ec2:DescribeSecurityGroups
```

</TabItem>
<TabItem value="read">

```json
datasync:DescribeLocationFsxOntap,
datasync:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
datasync:UpdateLocationFsxOntap,
datasync:DescribeLocationFsxOntap,
datasync:ListTagsForResource,
datasync:TagResource,
datasync:UntagResource,
fsx:DescribeFileSystems,
fsx:DescribeStorageVirtualMachines,
ec2:DescribeNetworkInterfaces
```

</TabItem>
<TabItem value="delete">

```json
datasync:DeleteLocation
```

</TabItem>
<TabItem value="list">

```json
datasync:ListLocations
```

</TabItem>
</Tabs>