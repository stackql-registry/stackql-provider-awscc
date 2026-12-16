---
title: branches
hide_title: false
hide_table_of_contents: false
keywords:
  - branches
  - amplify
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the branches resource in the awscc amplify service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>branch</code> resource or lists <code>branches</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>branches</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The AWS::Amplify::Branch resource creates a new branch within an app.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.amplify.branches" /></td></tr>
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
    "name": "app_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "basic_auth_config",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "enable_basic_auth",
        "type": "boolean",
        "description": ""
      },
      {
        "name": "username",
        "type": "string",
        "description": ""
      },
      {
        "name": "password",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "backend",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "stack_arn",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "branch_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "build_spec",
    "type": "string",
    "description": ""
  },
  {
    "name": "compute_role_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "description",
    "type": "string",
    "description": ""
  },
  {
    "name": "enable_auto_build",
    "type": "boolean",
    "description": ""
  },
  {
    "name": "enable_performance_mode",
    "type": "boolean",
    "description": ""
  },
  {
    "name": "enable_pull_request_preview",
    "type": "boolean",
    "description": ""
  },
  {
    "name": "enable_skew_protection",
    "type": "boolean",
    "description": ""
  },
  {
    "name": "environment_variables",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "name",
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
    "name": "framework",
    "type": "string",
    "description": ""
  },
  {
    "name": "pull_request_environment_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "stage",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-amplify-branch.html"><code>AWS::Amplify::Branch</code></a>.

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
    <td><code>branches</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="AppId, BranchName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>branches</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>branches</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>branches_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>branches</code></td>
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

Gets all properties from an individual <code>branch</code>.
```sql
SELECT
  region,
  app_id,
  arn,
  basic_auth_config,
  backend,
  branch_name,
  build_spec,
  compute_role_arn,
  description,
  enable_auto_build,
  enable_performance_mode,
  enable_pull_request_preview,
  enable_skew_protection,
  environment_variables,
  framework,
  pull_request_environment_name,
  stage,
  tags
FROM awscc.amplify.branches
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>branches</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.amplify.branches_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>branch</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.amplify.branches (
  AppId,
  BranchName,
  region
)
SELECT
  '{{ app_id }}',
  '{{ branch_name }}',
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
INSERT INTO awscc.amplify.branches (
  AppId,
  BasicAuthConfig,
  Backend,
  BranchName,
  BuildSpec,
  ComputeRoleArn,
  Description,
  EnableAutoBuild,
  EnablePerformanceMode,
  EnablePullRequestPreview,
  EnableSkewProtection,
  EnvironmentVariables,
  Framework,
  PullRequestEnvironmentName,
  Stage,
  Tags,
  region
)
SELECT
  '{{ app_id }}',
  '{{ basic_auth_config }}',
  '{{ backend }}',
  '{{ branch_name }}',
  '{{ build_spec }}',
  '{{ compute_role_arn }}',
  '{{ description }}',
  '{{ enable_auto_build }}',
  '{{ enable_performance_mode }}',
  '{{ enable_pull_request_preview }}',
  '{{ enable_skew_protection }}',
  '{{ environment_variables }}',
  '{{ framework }}',
  '{{ pull_request_environment_name }}',
  '{{ stage }}',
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
  - name: branch
    props:
      - name: app_id
        value: '{{ app_id }}'
      - name: basic_auth_config
        value:
          enable_basic_auth: '{{ enable_basic_auth }}'
          username: '{{ username }}'
          password: '{{ password }}'
      - name: backend
        value:
          stack_arn: '{{ stack_arn }}'
      - name: branch_name
        value: '{{ branch_name }}'
      - name: build_spec
        value: '{{ build_spec }}'
      - name: compute_role_arn
        value: '{{ compute_role_arn }}'
      - name: description
        value: '{{ description }}'
      - name: enable_auto_build
        value: '{{ enable_auto_build }}'
      - name: enable_performance_mode
        value: '{{ enable_performance_mode }}'
      - name: enable_pull_request_preview
        value: '{{ enable_pull_request_preview }}'
      - name: enable_skew_protection
        value: '{{ enable_skew_protection }}'
      - name: environment_variables
        value:
          - name: '{{ name }}'
            value: '{{ value }}'
      - name: framework
        value: '{{ framework }}'
      - name: pull_request_environment_name
        value: '{{ pull_request_environment_name }}'
      - name: stage
        value: '{{ stage }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>branch</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.amplify.branches
SET PatchDocument = string('{{ {
    "BasicAuthConfig": basic_auth_config,
    "Backend": backend,
    "BuildSpec": build_spec,
    "ComputeRoleArn": compute_role_arn,
    "Description": description,
    "EnableAutoBuild": enable_auto_build,
    "EnablePerformanceMode": enable_performance_mode,
    "EnablePullRequestPreview": enable_pull_request_preview,
    "EnableSkewProtection": enable_skew_protection,
    "EnvironmentVariables": environment_variables,
    "Framework": framework,
    "PullRequestEnvironmentName": pull_request_environment_name,
    "Stage": stage,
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
DELETE FROM awscc.amplify.branches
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

To operate on the <code>branches</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
      { label: 'Read', value: 'read', },
      { label: 'Update', value: 'update', },
    ]
}>
<TabItem value="create">

```json
amplify:GetBranch,
amplify:CreateBranch,
amplify:TagResource,
codecommit:GetRepository,
codecommit:PutRepositoryTriggers,
codecommit:GetRepositoryTriggers,
s3:GetObject,
s3:GetObjectAcl,
s3:PutObject,
s3:PutObjectAcl,
sns:CreateTopic,
sns:Subscribe,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
amplify:GetBranch,
amplify:DeleteBranch,
codecommit:GetRepository,
codecommit:GetRepositoryTriggers,
sns:Unsubscribe,
iam:PassRole
```

</TabItem>
<TabItem value="list">

```json
amplify:GetBranch,
amplify:ListBranches,
amplify:ListTagsForResource,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
amplify:GetBranch,
amplify:ListTagsForResource,
codecommit:GetRepository,
codecommit:GetRepositoryTriggers,
s3:GetObject,
s3:GetObjectAcl,
iam:PassRole
```

</TabItem>
<TabItem value="update">

```json
amplify:GetBranch,
amplify:UpdateBranch,
amplify:ListTagsForResource,
amplify:TagResource,
amplify:UntagResource,
codecommit:GetRepository,
codecommit:PutRepositoryTriggers,
codecommit:GetRepositoryTriggers,
s3:GetObject,
s3:GetObjectAcl,
s3:PutObject,
s3:PutObjectAcl,
sns:CreateTopic,
sns:Subscribe,
sns:Unsubscribe,
iam:PassRole
```

</TabItem>
</Tabs>