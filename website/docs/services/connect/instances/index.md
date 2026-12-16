---
title: instances
hide_title: false
hide_table_of_contents: false
keywords:
  - instances
  - connect
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the instances resource in the awscc connect service using SQL"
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
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Connect::Instance</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.connect.instances" /></td></tr>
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
    "name": "id",
    "type": "string",
    "description": "An instanceId is automatically generated on creation and assigned as the unique identifier."
  },
  {
    "name": "arn",
    "type": "string",
    "description": "An instanceArn is automatically generated on creation based on instanceId."
  },
  {
    "name": "identity_management_type",
    "type": "string",
    "description": "Specifies the type of directory integration for new instance."
  },
  {
    "name": "instance_alias",
    "type": "string",
    "description": "Alias of the new directory created as part of new instance creation."
  },
  {
    "name": "created_time",
    "type": "string",
    "description": "Timestamp of instance creation logged as part of instance creation."
  },
  {
    "name": "service_role",
    "type": "string",
    "description": "Service linked role created as part of instance creation."
  },
  {
    "name": "instance_status",
    "type": "string",
    "description": "Specifies the creation status of new instance."
  },
  {
    "name": "directory_id",
    "type": "string",
    "description": "Existing directoryId user wants to map to the new Connect instance."
  },
  {
    "name": "attributes",
    "type": "object",
    "description": "The attributes for the instance.",
    "children": [
      {
        "name": "inbound_calls",
        "type": "boolean",
        "description": "Mandatory element which enables inbound calls on new instance."
      },
      {
        "name": "outbound_calls",
        "type": "boolean",
        "description": "Mandatory element which enables outbound calls on new instance."
      },
      {
        "name": "contactflow_logs",
        "type": "boolean",
        "description": "Boolean flag which enables CONTACTFLOW_LOGS on an instance."
      },
      {
        "name": "contact_lens",
        "type": "boolean",
        "description": "Boolean flag which enables CONTACT_LENS on an instance."
      },
      {
        "name": "auto_resolve_best_voices",
        "type": "boolean",
        "description": "Boolean flag which enables AUTO_RESOLVE_BEST_VOICES on an instance."
      },
      {
        "name": "use_custom_tt_svoices",
        "type": "boolean",
        "description": "Boolean flag which enables USE_CUSTOM_TTS_VOICES on an instance."
      },
      {
        "name": "early_media",
        "type": "boolean",
        "description": "Boolean flag which enables EARLY_MEDIA on an instance."
      },
      {
        "name": "multi_party_conference",
        "type": "boolean",
        "description": "Boolean flag which enables MULTI_PARTY_CONFERENCE on an instance."
      },
      {
        "name": "high_volume_out_bound",
        "type": "boolean",
        "description": "Boolean flag which enables HIGH_VOLUME_OUTBOUND on an instance."
      },
      {
        "name": "enhanced_contact_monitoring",
        "type": "boolean",
        "description": "Boolean flag which enables ENHANCED_CONTACT_MONITORING on an instance."
      },
      {
        "name": "enhanced_chat_monitoring",
        "type": "boolean",
        "description": "Boolean flag which enables ENHANCED_CHAT_MONITORING on an instance."
      },
      {
        "name": "multi_party_chat_conference",
        "type": "boolean",
        "description": "Boolean flag which enables MULTI_PARTY_CHAT_CONFERENCE on an instance."
      }
    ]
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
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
<TabItem value="list">

<SchemaTable fields={[
  {
    "name": "arn",
    "type": "string",
    "description": "An instanceArn is automatically generated on creation based on instanceId."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-connect-instance.html"><code>AWS::Connect::Instance</code></a>.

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
    <td><CopyableCode code="IdentityManagementType, Attributes, region" /></td>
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
  id,
  arn,
  identity_management_type,
  instance_alias,
  created_time,
  service_role,
  instance_status,
  directory_id,
  attributes,
  tags
FROM awscc.connect.instances
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>instances</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.connect.instances_list_only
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
INSERT INTO awscc.connect.instances (
  IdentityManagementType,
  Attributes,
  region
)
SELECT
  '{{ identity_management_type }}',
  '{{ attributes }}',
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
INSERT INTO awscc.connect.instances (
  IdentityManagementType,
  InstanceAlias,
  DirectoryId,
  Attributes,
  Tags,
  region
)
SELECT
  '{{ identity_management_type }}',
  '{{ instance_alias }}',
  '{{ directory_id }}',
  '{{ attributes }}',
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
      - name: identity_management_type
        value: '{{ identity_management_type }}'
      - name: instance_alias
        value: '{{ instance_alias }}'
      - name: directory_id
        value: '{{ directory_id }}'
      - name: attributes
        value:
          inbound_calls: '{{ inbound_calls }}'
          outbound_calls: '{{ outbound_calls }}'
          contactflow_logs: '{{ contactflow_logs }}'
          contact_lens: '{{ contact_lens }}'
          auto_resolve_best_voices: '{{ auto_resolve_best_voices }}'
          use_custom_tt_svoices: '{{ use_custom_tt_svoices }}'
          early_media: '{{ early_media }}'
          multi_party_conference: '{{ multi_party_conference }}'
          high_volume_out_bound: '{{ high_volume_out_bound }}'
          enhanced_contact_monitoring: '{{ enhanced_contact_monitoring }}'
          enhanced_chat_monitoring: '{{ enhanced_chat_monitoring }}'
          multi_party_chat_conference: '{{ multi_party_chat_conference }}'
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
UPDATE awscc.connect.instances
SET PatchDocument = string('{{ {
    "Attributes": attributes,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}'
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
DELETE FROM awscc.connect.instances
WHERE
  Identifier = '{{ arn }}' AND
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
      { label: 'Update', value: 'update', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
connect:CreateInstance,
connect:DescribeInstance,
connect:UpdateInstanceAttribute,
connect:TagResource,
ds:CheckAlias,
ds:CreateAlias,
ds:AuthorizeApplication,
ds:UnauthorizeApplication,
ds:CreateIdentityPoolDirectory,
ds:CreateDirectory,
ds:DescribeDirectories,
iam:CreateServiceLinkedRole,
iam:PutRolePolicy,
logs:CreateLogGroup
```

</TabItem>
<TabItem value="read">

```json
connect:DescribeInstance,
connect:ListInstanceAttributes,
ds:DescribeDirectories
```

</TabItem>
<TabItem value="update">

```json
connect:ListInstanceAttributes,
connect:UpdateInstanceAttribute,
ds:DescribeDirectories,
iam:CreateServiceLinkedRole,
iam:DeleteRolePolicy,
logs:CreateLogGroup,
iam:PutRolePolicy,
connect:TagResource,
connect:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
connect:DeleteInstance,
connect:DescribeInstance,
connect:UntagResource,
ds:DeleteDirectory,
ds:UnauthorizeApplication,
ds:DescribeDirectories
```

</TabItem>
<TabItem value="list">

```json
connect:ListInstances,
connect:ListInstanceAttributes,
ds:DescribeDirectories
```

</TabItem>
</Tabs>