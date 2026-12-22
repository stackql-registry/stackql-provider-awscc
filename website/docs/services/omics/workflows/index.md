---
title: workflows
hide_title: false
hide_table_of_contents: false
keywords:
  - workflows
  - omics
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the workflows resource in the awscc omics service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>workflow</code> resource or lists <code>workflows</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>workflows</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::Omics::Workflow Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.omics.workflows" /></td></tr>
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
    "description": ""
  },
  {
    "name": "creation_time",
    "type": "string",
    "description": ""
  },
  {
    "name": "definition_uri",
    "type": "string",
    "description": ""
  },
  {
    "name": "description",
    "type": "string",
    "description": ""
  },
  {
    "name": "engine",
    "type": "string",
    "description": ""
  },
  {
    "name": "id",
    "type": "string",
    "description": ""
  },
  {
    "name": "main",
    "type": "string",
    "description": ""
  },
  {
    "name": "name",
    "type": "string",
    "description": ""
  },
  {
    "name": "parameter_template",
    "type": "object",
    "description": ""
  },
  {
    "name": "status",
    "type": "string",
    "description": ""
  },
  {
    "name": "accelerators",
    "type": "string",
    "description": ""
  },
  {
    "name": "storage_capacity",
    "type": "number",
    "description": ""
  },
  {
    "name": "tags",
    "type": "object",
    "description": "A map of resource tags"
  },
  {
    "name": "type",
    "type": "string",
    "description": ""
  },
  {
    "name": "storage_type",
    "type": "string",
    "description": ""
  },
  {
    "name": "uuid",
    "type": "string",
    "description": ""
  },
  {
    "name": "workflow_bucket_owner_id",
    "type": "string",
    "description": "Optional workflow bucket owner ID to verify the workflow bucket"
  },
  {
    "name": "definition_repository",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "connection_arn",
        "type": "string",
        "description": ""
      },
      {
        "name": "full_repository_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "source_reference",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "type",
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
        "name": "exclude_file_patterns",
        "type": "array",
        "description": ""
      }
    ]
  },
  {
    "name": "parameter_template_path",
    "type": "string",
    "description": "Path to the primary workflow parameter template JSON file inside the repository"
  },
  {
    "name": "readme_path",
    "type": "string",
    "description": "The path to the workflow README markdown file within the repository. This file provides documentation and usage information for the workflow. If not specified, the README.md file from the root directory of the repository will be used."
  },
  {
    "name": "readme_uri",
    "type": "string",
    "description": "The S3 URI of the README file for the workflow. This file provides documentation and usage information for the workflow. The S3 URI must begin with s3://USER-OWNED-BUCKET/. The requester must have access to the S3 bucket and object. The max README content length is 500 KiB."
  },
  {
    "name": "readme_markdown",
    "type": "string",
    "description": "The markdown content for the workflow's README file. This provides documentation and usage information for users of the workflow."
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
    "name": "id",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-omics-workflow.html"><code>AWS::Omics::Workflow</code></a>.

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
    <td><code>workflows</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>workflows</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>workflows</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>workflows_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>workflows</code></td>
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

Gets all properties from an individual <code>workflow</code>.
```sql
SELECT
  region,
  arn,
  creation_time,
  definition_uri,
  description,
  engine,
  id,
  main,
  name,
  parameter_template,
  status,
  accelerators,
  storage_capacity,
  tags,
  type,
  storage_type,
  uuid,
  workflow_bucket_owner_id,
  definition_repository,
  parameter_template_path,
  readme_path,
  readme_uri,
  readme_markdown
FROM awscc.omics.workflows
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>workflows</code> in a region.
```sql
SELECT
  region,
  id
FROM awscc.omics.workflows_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>workflow</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.omics.workflows (
  DefinitionUri,
  Description,
  Engine,
  Main,
  Name,
  ParameterTemplate,
  Accelerators,
  StorageCapacity,
  Tags,
  StorageType,
  WorkflowBucketOwnerId,
  DefinitionRepository,
  ParameterTemplatePath,
  readmePath,
  readmeUri,
  readmeMarkdown,
  region
)
SELECT
  '{{ definition_uri }}',
  '{{ description }}',
  '{{ engine }}',
  '{{ main }}',
  '{{ name }}',
  '{{ parameter_template }}',
  '{{ accelerators }}',
  '{{ storage_capacity }}',
  '{{ tags }}',
  '{{ storage_type }}',
  '{{ workflow_bucket_owner_id }}',
  '{{ definition_repository }}',
  '{{ parameter_template_path }}',
  '{{ readme_path }}',
  '{{ readme_uri }}',
  '{{ readme_markdown }}',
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
INSERT INTO awscc.omics.workflows (
  DefinitionUri,
  Description,
  Engine,
  Main,
  Name,
  ParameterTemplate,
  Accelerators,
  StorageCapacity,
  Tags,
  StorageType,
  WorkflowBucketOwnerId,
  DefinitionRepository,
  ParameterTemplatePath,
  readmePath,
  readmeUri,
  readmeMarkdown,
  region
)
SELECT
  '{{ definition_uri }}',
  '{{ description }}',
  '{{ engine }}',
  '{{ main }}',
  '{{ name }}',
  '{{ parameter_template }}',
  '{{ accelerators }}',
  '{{ storage_capacity }}',
  '{{ tags }}',
  '{{ storage_type }}',
  '{{ workflow_bucket_owner_id }}',
  '{{ definition_repository }}',
  '{{ parameter_template_path }}',
  '{{ readme_path }}',
  '{{ readme_uri }}',
  '{{ readme_markdown }}',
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
  - name: workflow
    props:
      - name: definition_uri
        value: '{{ definition_uri }}'
      - name: description
        value: '{{ description }}'
      - name: engine
        value: '{{ engine }}'
      - name: main
        value: '{{ main }}'
      - name: name
        value: '{{ name }}'
      - name: parameter_template
        value: {}
      - name: accelerators
        value: '{{ accelerators }}'
      - name: storage_capacity
        value: null
      - name: tags
        value: {}
      - name: storage_type
        value: '{{ storage_type }}'
      - name: workflow_bucket_owner_id
        value: '{{ workflow_bucket_owner_id }}'
      - name: definition_repository
        value:
          connection_arn: '{{ connection_arn }}'
          full_repository_id: '{{ full_repository_id }}'
          source_reference:
            type: '{{ type }}'
            value: '{{ value }}'
          exclude_file_patterns:
            - '{{ exclude_file_patterns[0] }}'
      - name: parameter_template_path
        value: '{{ parameter_template_path }}'
      - name: readme_path
        value: '{{ readme_path }}'
      - name: readme_uri
        value: '{{ readme_uri }}'
      - name: readme_markdown
        value: '{{ readme_markdown }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>workflow</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.omics.workflows
SET PatchDocument = string('{{ {
    "Description": description,
    "Name": name,
    "Tags": tags,
    "StorageType": storage_type,
    "readmeMarkdown": readme_markdown
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ id }}'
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
DELETE FROM awscc.omics.workflows
WHERE
  Identifier = '{{ id }}' AND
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

To operate on the <code>workflows</code> resource, the following permissions are required:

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
omics:CreateWorkflow,
omics:GetWorkflow,
omics:TagResource,
s3:PutObject,
s3:GetObject,
s3:GetObjectAttributes,
s3:HeadObject,
s3:GetEncryptionConfiguration,
kms:Decrypt,
kms:GenerateDataKey,
kms:GenerateDataKeyPair,
kms:GenerateDataKeyPairWithoutPlaintext,
kms:GenerateDataKeyWithoutPlaintext,
codeconnections:UseConnection,
codeconnections:GetConnection,
codeconnections:GetHost
```

</TabItem>
<TabItem value="read">

```json
omics:GetWorkflow
```

</TabItem>
<TabItem value="update">

```json
omics:UpdateWorkflow,
omics:GetWorkflow,
omics:TagResource,
omics:ListTagsForResource,
omics:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
omics:DeleteWorkflow,
omics:GetWorkflow
```

</TabItem>
<TabItem value="list">

```json
omics:ListWorkflows
```

</TabItem>
</Tabs>