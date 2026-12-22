---
title: lifecycle_policies
hide_title: false
hide_table_of_contents: false
keywords:
  - lifecycle_policies
  - imagebuilder
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the lifecycle_policies resource in the awscc imagebuilder service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>lifecycle_policy</code> resource or lists <code>lifecycle_policies</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>lifecycle_policies</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource schema for AWS::ImageBuilder::LifecyclePolicy</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.imagebuilder.lifecycle_policies" /></td></tr>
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
    "name": "arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the lifecycle policy."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of the lifecycle policy."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of the lifecycle policy."
  },
  {
    "name": "status",
    "type": "string",
    "description": "The status of the lifecycle policy."
  },
  {
    "name": "execution_role",
    "type": "string",
    "description": "The execution role of the lifecycle policy."
  },
  {
    "name": "resource_type",
    "type": "string",
    "description": "The resource type of the lifecycle policy."
  },
  {
    "name": "policy_details",
    "type": "array",
    "description": "The policy details of the lifecycle policy.",
    "children": [
      {
        "name": "action",
        "type": "object",
        "description": "The action of the policy detail.",
        "children": [
          {
            "name": "type",
            "type": "string",
            "description": "The action type of the policy detail."
          },
          {
            "name": "include_resources",
            "type": "object",
            "description": "The included resources of the policy detail.",
            "children": [
              {
                "name": "amis",
                "type": "boolean",
                "description": "Use to configure lifecycle actions on AMIs."
              },
              {
                "name": "containers",
                "type": "boolean",
                "description": "Use to configure lifecycle actions on containers."
              },
              {
                "name": "snapshots",
                "type": "boolean",
                "description": "Use to configure lifecycle actions on snapshots."
              }
            ]
          }
        ]
      },
      {
        "name": "filter",
        "type": "object",
        "description": "The filters to apply of the policy detail.",
        "children": [
          {
            "name": "type",
            "type": "string",
            "description": "The filter type."
          },
          {
            "name": "value",
            "type": "integer",
            "description": "The filter value."
          },
          {
            "name": "unit",
            "type": "string",
            "description": "The value's time unit."
          },
          {
            "name": "retain_at_least",
            "type": "integer",
            "description": "The minimum number of Image Builder resources to retain."
          }
        ]
      },
      {
        "name": "exclusion_rules",
        "type": "object",
        "description": "The exclusion rules to apply of the policy detail.",
        "children": [
          {
            "name": "tag_map",
            "type": "object",
            "description": "The Image Builder tags to filter on."
          },
          {
            "name": "amis",
            "type": "object",
            "description": "The AMI exclusion rules for the policy detail.",
            "children": [
              {
                "name": "is_public",
                "type": "boolean",
                "description": "Use to apply lifecycle policy actions on whether the AMI is public."
              },
              {
                "name": "regions",
                "type": "array",
                "description": "Use to apply lifecycle policy actions on AMIs distributed to a set of regions."
              },
              {
                "name": "shared_accounts",
                "type": "array",
                "description": "Use to apply lifecycle policy actions on AMIs shared with a set of regions."
              },
              {
                "name": "last_launched",
                "type": "object",
                "description": "Use to apply lifecycle policy actions on AMIs launched before a certain time."
              },
              {
                "name": "tag_map",
                "type": "object",
                "description": "The AMIs to select by tag."
              }
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "resource_selection",
    "type": "object",
    "description": "The resource selection of the lifecycle policy.",
    "children": [
      {
        "name": "recipes",
        "type": "array",
        "description": "The recipes to select.",
        "children": [
          {
            "name": "name",
            "type": "string",
            "description": "The recipe name."
          },
          {
            "name": "semantic_version",
            "type": "string",
            "description": "The recipe version."
          }
        ]
      },
      {
        "name": "tag_map",
        "type": "object",
        "description": "The Image Builder resources to select by tag."
      }
    ]
  },
  {
    "name": "tags",
    "type": "object",
    "description": "The tags associated with the lifecycle policy."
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
    "description": "The Amazon Resource Name (ARN) of the lifecycle policy."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-imagebuilder-lifecyclepolicy.html"><code>AWS::ImageBuilder::LifecyclePolicy</code></a>.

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
    <td><code>lifecycle_policies</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, ExecutionRole, ResourceType, PolicyDetails, ResourceSelection, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>lifecycle_policies</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>lifecycle_policies</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>lifecycle_policies_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>lifecycle_policies</code></td>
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

Gets all properties from an individual <code>lifecycle_policy</code>.
```sql
SELECT
  region,
  arn,
  name,
  description,
  status,
  execution_role,
  resource_type,
  policy_details,
  resource_selection,
  tags
FROM awscc.imagebuilder.lifecycle_policies
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>lifecycle_policies</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.imagebuilder.lifecycle_policies_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>lifecycle_policy</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.imagebuilder.lifecycle_policies (
  Name,
  ExecutionRole,
  ResourceType,
  PolicyDetails,
  ResourceSelection,
  region
)
SELECT
  '{{ name }}',
  '{{ execution_role }}',
  '{{ resource_type }}',
  '{{ policy_details }}',
  '{{ resource_selection }}',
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
INSERT INTO awscc.imagebuilder.lifecycle_policies (
  Name,
  Description,
  Status,
  ExecutionRole,
  ResourceType,
  PolicyDetails,
  ResourceSelection,
  Tags,
  region
)
SELECT
  '{{ name }}',
  '{{ description }}',
  '{{ status }}',
  '{{ execution_role }}',
  '{{ resource_type }}',
  '{{ policy_details }}',
  '{{ resource_selection }}',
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
  - name: lifecycle_policy
    props:
      - name: name
        value: '{{ name }}'
      - name: description
        value: '{{ description }}'
      - name: status
        value: '{{ status }}'
      - name: execution_role
        value: '{{ execution_role }}'
      - name: resource_type
        value: '{{ resource_type }}'
      - name: policy_details
        value:
          - action:
              type: '{{ type }}'
              include_resources:
                amis: '{{ amis }}'
                containers: '{{ containers }}'
                snapshots: '{{ snapshots }}'
            filter:
              type: '{{ type }}'
              value: '{{ value }}'
              unit: '{{ unit }}'
              retain_at_least: '{{ retain_at_least }}'
            exclusion_rules:
              tag_map: {}
              amis:
                is_public: '{{ is_public }}'
                regions:
                  - '{{ regions[0] }}'
                shared_accounts:
                  - '{{ shared_accounts[0] }}'
                last_launched:
                  value: '{{ value }}'
                  unit: null
                tag_map: {}
      - name: resource_selection
        value:
          recipes:
            - name: '{{ name }}'
              semantic_version: '{{ semantic_version }}'
          tag_map: {}
      - name: tags
        value: {}`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>lifecycle_policy</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.imagebuilder.lifecycle_policies
SET PatchDocument = string('{{ {
    "Description": description,
    "Status": status,
    "ExecutionRole": execution_role,
    "ResourceType": resource_type,
    "PolicyDetails": policy_details,
    "ResourceSelection": resource_selection,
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
DELETE FROM awscc.imagebuilder.lifecycle_policies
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

To operate on the <code>lifecycle_policies</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Update', value: 'update', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
iam:PassRole,
imagebuilder:CreateLifecyclePolicy,
imagebuilder:GetLifecyclePolicy,
imagebuilder:TagResource
```

</TabItem>
<TabItem value="update">

```json
iam:PassRole,
imagebuilder:GetLifecyclePolicy,
imagebuilder:UpdateLifecyclePolicy,
imagebuilder:TagResource,
imagebuilder:UntagResource
```

</TabItem>
<TabItem value="read">

```json
imagebuilder:GetLifecyclePolicy
```

</TabItem>
<TabItem value="delete">

```json
imagebuilder:GetLifecyclePolicy,
imagebuilder:DeleteLifecyclePolicy,
imagebuilder:UntagResource
```

</TabItem>
<TabItem value="list">

```json
imagebuilder:ListLifecyclePolicies
```

</TabItem>
</Tabs>