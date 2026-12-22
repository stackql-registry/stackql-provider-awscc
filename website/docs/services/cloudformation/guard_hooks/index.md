---
title: guard_hooks
hide_title: false
hide_table_of_contents: false
keywords:
  - guard_hooks
  - cloudformation
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the guard_hooks resource in the awscc cloudformation service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>guard_hook</code> resource or lists <code>guard_hooks</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>guard_hooks</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>This is a CloudFormation resource for activating the first-party AWS::Hooks::GuardHook.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.cloudformation.guard_hooks" /></td></tr>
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
    "name": "rule_location",
    "type": "object",
    "description": "S3 Source Location for the Guard files.",
    "children": [
      {
        "name": "uri",
        "type": "string",
        "description": "S3 uri of Guard files."
      },
      {
        "name": "version_id",
        "type": "string",
        "description": "S3 object version"
      }
    ]
  },
  {
    "name": "log_bucket",
    "type": "string",
    "description": "S3 Bucket where the guard validate report will be uploaded to"
  },
  {
    "name": "hook_status",
    "type": "string",
    "description": "Attribute to specify which stacks this hook applies to or should get invoked for"
  },
  {
    "name": "target_operations",
    "type": "array",
    "description": "Which operations should this Hook run against? Resource changes, stacks or change sets."
  },
  {
    "name": "failure_mode",
    "type": "string",
    "description": "Attribute to specify CloudFormation behavior on hook failure."
  },
  {
    "name": "target_filters",
    "type": "object",
    "description": "Attribute to specify which targets should invoke the hook"
  },
  {
    "name": "stack_filters",
    "type": "object",
    "description": "Filters to allow hooks to target specific stack attributes",
    "children": [
      {
        "name": "filtering_criteria",
        "type": "string",
        "description": "Attribute to specify the filtering behavior. ANY will make the Hook pass if one filter matches. ALL will make the Hook pass if all filters match"
      },
      {
        "name": "stack_names",
        "type": "object",
        "description": "List of stack names as filters",
        "children": [
          {
            "name": "include",
            "type": "array",
            "description": "List of stack names that the hook is going to target"
          },
          {
            "name": "exclude",
            "type": "array",
            "description": "List of stack names that the hook is going to be excluded from"
          }
        ]
      },
      {
        "name": "stack_roles",
        "type": "object",
        "description": "List of stack roles that are performing the stack operations.",
        "children": [
          {
            "name": "include",
            "type": "array",
            "description": "List of stack roles that the hook is going to target"
          },
          {
            "name": "exclude",
            "type": "array",
            "description": "List of stack roles that the hook is going to be excluded from"
          }
        ]
      }
    ]
  },
  {
    "name": "alias",
    "type": "string",
    "description": "The typename alias for the hook."
  },
  {
    "name": "hook_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the activated hook"
  },
  {
    "name": "execution_role",
    "type": "string",
    "description": "The execution role ARN assumed by hooks to read Guard rules from S3 and write Guard outputs to S3."
  },
  {
    "name": "options",
    "type": "object",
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
    "name": "hook_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the activated hook"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-cloudformation-guardhook.html"><code>AWS::CloudFormation::GuardHook</code></a>.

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
    <td><code>guard_hooks</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="RuleLocation, HookStatus, TargetOperations, FailureMode, Alias, ExecutionRole, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>guard_hooks</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>guard_hooks</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>guard_hooks_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>guard_hooks</code></td>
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

Gets all properties from an individual <code>guard_hook</code>.
```sql
SELECT
  region,
  rule_location,
  log_bucket,
  hook_status,
  target_operations,
  failure_mode,
  target_filters,
  stack_filters,
  alias,
  hook_arn,
  execution_role,
  options
FROM awscc.cloudformation.guard_hooks
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ hook_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>guard_hooks</code> in a region.
```sql
SELECT
  region,
  hook_arn
FROM awscc.cloudformation.guard_hooks_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>guard_hook</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.cloudformation.guard_hooks (
  RuleLocation,
  HookStatus,
  TargetOperations,
  FailureMode,
  Alias,
  ExecutionRole,
  region
)
SELECT
  '{{ rule_location }}',
  '{{ hook_status }}',
  '{{ target_operations }}',
  '{{ failure_mode }}',
  '{{ alias }}',
  '{{ execution_role }}',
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
INSERT INTO awscc.cloudformation.guard_hooks (
  RuleLocation,
  LogBucket,
  HookStatus,
  TargetOperations,
  FailureMode,
  TargetFilters,
  StackFilters,
  Alias,
  ExecutionRole,
  Options,
  region
)
SELECT
  '{{ rule_location }}',
  '{{ log_bucket }}',
  '{{ hook_status }}',
  '{{ target_operations }}',
  '{{ failure_mode }}',
  '{{ target_filters }}',
  '{{ stack_filters }}',
  '{{ alias }}',
  '{{ execution_role }}',
  '{{ options }}',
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
  - name: guard_hook
    props:
      - name: rule_location
        value:
          uri: '{{ uri }}'
          version_id: '{{ version_id }}'
      - name: log_bucket
        value: '{{ log_bucket }}'
      - name: hook_status
        value: '{{ hook_status }}'
      - name: target_operations
        value:
          - '{{ target_operations[0] }}'
      - name: failure_mode
        value: '{{ failure_mode }}'
      - name: target_filters
        value: {}
      - name: stack_filters
        value:
          filtering_criteria: '{{ filtering_criteria }}'
          stack_names:
            include:
              - '{{ include[0] }}'
            exclude:
              - null
          stack_roles:
            include:
              - '{{ include[0] }}'
            exclude:
              - null
      - name: alias
        value: '{{ alias }}'
      - name: execution_role
        value: '{{ execution_role }}'
      - name: options
        value: null`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>guard_hook</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.cloudformation.guard_hooks
SET PatchDocument = string('{{ {
    "RuleLocation": rule_location,
    "LogBucket": log_bucket,
    "HookStatus": hook_status,
    "TargetOperations": target_operations,
    "FailureMode": failure_mode,
    "TargetFilters": target_filters,
    "StackFilters": stack_filters,
    "Options": options
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ hook_arn }}'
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
DELETE FROM awscc.cloudformation.guard_hooks
WHERE
  Identifier = '{{ hook_arn }}' AND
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

To operate on the <code>guard_hooks</code> resource, the following permissions are required:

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
cloudformation:ActivateType,
cloudformation:DescribeType,
cloudformation:ListTypes,
cloudformation:SetTypeConfiguration,
cloudformation:BatchDescribeTypeConfigurations,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
cloudformation:DescribeType,
cloudformation:BatchDescribeTypeConfigurations
```

</TabItem>
<TabItem value="update">

```json
cloudformation:BatchDescribeTypeConfigurations,
cloudformation:DescribeType,
cloudformation:SetTypeConfiguration,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
cloudformation:BatchDescribeTypeConfigurations,
cloudformation:DescribeType,
cloudformation:DeactivateType,
cloudformation:SetTypeConfiguration
```

</TabItem>
<TabItem value="list">

```json
cloudformation:ListTypes,
cloudformation:DescribeType,
cloudformation:BatchDescribeTypeConfigurations
```

</TabItem>
</Tabs>