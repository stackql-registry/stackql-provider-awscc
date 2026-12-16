---
title: profiles
hide_title: false
hide_table_of_contents: false
keywords:
  - profiles
  - rolesanywhere
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the profiles resource in the awscc rolesanywhere service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>profile</code> resource or lists <code>profiles</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>profiles</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::RolesAnywhere::Profile Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.rolesanywhere.profiles" /></td></tr>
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
    "name": "duration_seconds",
    "type": "number",
    "description": ""
  },
  {
    "name": "enabled",
    "type": "boolean",
    "description": ""
  },
  {
    "name": "managed_policy_arns",
    "type": "array",
    "description": ""
  },
  {
    "name": "name",
    "type": "string",
    "description": ""
  },
  {
    "name": "profile_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "profile_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "require_instance_properties",
    "type": "boolean",
    "description": ""
  },
  {
    "name": "role_arns",
    "type": "array",
    "description": ""
  },
  {
    "name": "session_policy",
    "type": "string",
    "description": ""
  },
  {
    "name": "tags",
    "type": "array",
    "description": "",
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
    "name": "attribute_mappings",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "mapping_rules",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "specifier",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "certificate_field",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "accept_role_session_name",
    "type": "boolean",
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
    "name": "profile_id",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-rolesanywhere-profile.html"><code>AWS::RolesAnywhere::Profile</code></a>.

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
    <td><code>profiles</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, RoleArns, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>profiles</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>profiles</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>profiles_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>profiles</code></td>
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

Gets all properties from an individual <code>profile</code>.
```sql
SELECT
  region,
  duration_seconds,
  enabled,
  managed_policy_arns,
  name,
  profile_arn,
  profile_id,
  require_instance_properties,
  role_arns,
  session_policy,
  tags,
  attribute_mappings,
  accept_role_session_name
FROM awscc.rolesanywhere.profiles
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ profile_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>profiles</code> in a region.
```sql
SELECT
  region,
  profile_id
FROM awscc.rolesanywhere.profiles_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>profile</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.rolesanywhere.profiles (
  Name,
  RoleArns,
  region
)
SELECT
  '{{ name }}',
  '{{ role_arns }}',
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
INSERT INTO awscc.rolesanywhere.profiles (
  DurationSeconds,
  Enabled,
  ManagedPolicyArns,
  Name,
  RequireInstanceProperties,
  RoleArns,
  SessionPolicy,
  Tags,
  AttributeMappings,
  AcceptRoleSessionName,
  region
)
SELECT
  '{{ duration_seconds }}',
  '{{ enabled }}',
  '{{ managed_policy_arns }}',
  '{{ name }}',
  '{{ require_instance_properties }}',
  '{{ role_arns }}',
  '{{ session_policy }}',
  '{{ tags }}',
  '{{ attribute_mappings }}',
  '{{ accept_role_session_name }}',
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
  - name: profile
    props:
      - name: duration_seconds
        value: null
      - name: enabled
        value: '{{ enabled }}'
      - name: managed_policy_arns
        value:
          - '{{ managed_policy_arns[0] }}'
      - name: name
        value: '{{ name }}'
      - name: require_instance_properties
        value: '{{ require_instance_properties }}'
      - name: role_arns
        value:
          - '{{ role_arns[0] }}'
      - name: session_policy
        value: '{{ session_policy }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: attribute_mappings
        value:
          - mapping_rules:
              - specifier: '{{ specifier }}'
            certificate_field: '{{ certificate_field }}'
      - name: accept_role_session_name
        value: '{{ accept_role_session_name }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>profile</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.rolesanywhere.profiles
SET PatchDocument = string('{{ {
    "DurationSeconds": duration_seconds,
    "Enabled": enabled,
    "ManagedPolicyArns": managed_policy_arns,
    "Name": name,
    "RoleArns": role_arns,
    "SessionPolicy": session_policy,
    "Tags": tags,
    "AttributeMappings": attribute_mappings,
    "AcceptRoleSessionName": accept_role_session_name
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ profile_id }}'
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
DELETE FROM awscc.rolesanywhere.profiles
WHERE
  Identifier = '{{ profile_id }}' AND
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

To operate on the <code>profiles</code> resource, the following permissions are required:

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
iam:GetRole,
iam:GetPolicy,
iam:PassRole,
rolesanywhere:CreateProfile,
rolesanywhere:TagResource,
rolesanywhere:PutAttributeMapping,
rolesanywhere:DeleteAttributeMapping
```

</TabItem>
<TabItem value="read">

```json
rolesanywhere:GetProfile,
rolesanywhere:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
iam:GetRole,
iam:GetPolicy,
iam:PassRole,
rolesanywhere:GetProfile,
rolesanywhere:UpdateProfile,
rolesanywhere:EnableProfile,
rolesanywhere:DisableProfile,
rolesanywhere:TagResource,
rolesanywhere:UntagResource,
rolesanywhere:ListTagsForResource,
rolesanywhere:PutAttributeMapping,
rolesanywhere:DeleteAttributeMapping
```

</TabItem>
<TabItem value="delete">

```json
rolesanywhere:DeleteProfile
```

</TabItem>
<TabItem value="list">

```json
rolesanywhere:ListProfiles,
rolesanywhere:ListTagsForResource
```

</TabItem>
</Tabs>