---
title: intelligent_prompt_routers
hide_title: false
hide_table_of_contents: false
keywords:
  - intelligent_prompt_routers
  - bedrock
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the intelligent_prompt_routers resource in the awscc bedrock service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>intelligent_prompt_router</code> resource or lists <code>intelligent_prompt_routers</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>intelligent_prompt_routers</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::Bedrock::IntelligentPromptRouter Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.bedrock.intelligent_prompt_routers" /></td></tr>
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
    "name": "created_at",
    "type": "string",
    "description": "Time Stamp"
  },
  {
    "name": "description",
    "type": "string",
    "description": "Description of the Prompt Router."
  },
  {
    "name": "fallback_model",
    "type": "object",
    "description": "Model configuration",
    "children": [
      {
        "name": "model_arn",
        "type": "string",
        "description": "Arn of underlying model which are added in the Prompt Router."
      }
    ]
  },
  {
    "name": "models",
    "type": "array",
    "description": "List of model configuration"
  },
  {
    "name": "prompt_router_arn",
    "type": "string",
    "description": "Arn of the Prompt Router."
  },
  {
    "name": "prompt_router_name",
    "type": "string",
    "description": "Name of the Prompt Router."
  },
  {
    "name": "routing_criteria",
    "type": "object",
    "description": "Represents the criteria used for routing requests.",
    "children": [
      {
        "name": "response_quality_difference",
        "type": "number",
        "description": ""
      }
    ]
  },
  {
    "name": "status",
    "type": "string",
    "description": "Status of a PromptRouter"
  },
  {
    "name": "tags",
    "type": "array",
    "description": "List of Tags",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "Tag Key"
      },
      {
        "name": "value",
        "type": "string",
        "description": "Tag Value"
      }
    ]
  },
  {
    "name": "type",
    "type": "string",
    "description": "Type of a Prompt Router"
  },
  {
    "name": "updated_at",
    "type": "string",
    "description": "Time Stamp"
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
    "name": "prompt_router_arn",
    "type": "string",
    "description": "Arn of the Prompt Router."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-bedrock-intelligentpromptrouter.html"><code>AWS::Bedrock::IntelligentPromptRouter</code></a>.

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
    <td><code>intelligent_prompt_routers</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="FallbackModel, Models, PromptRouterName, RoutingCriteria, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>intelligent_prompt_routers</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>intelligent_prompt_routers</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>intelligent_prompt_routers_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>intelligent_prompt_routers</code></td>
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

Gets all properties from an individual <code>intelligent_prompt_router</code>.
```sql
SELECT
  region,
  created_at,
  description,
  fallback_model,
  models,
  prompt_router_arn,
  prompt_router_name,
  routing_criteria,
  status,
  tags,
  type,
  updated_at
FROM awscc.bedrock.intelligent_prompt_routers
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ prompt_router_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>intelligent_prompt_routers</code> in a region.
```sql
SELECT
  region,
  prompt_router_arn
FROM awscc.bedrock.intelligent_prompt_routers_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>intelligent_prompt_router</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.bedrock.intelligent_prompt_routers (
  FallbackModel,
  Models,
  PromptRouterName,
  RoutingCriteria,
  region
)
SELECT
  '{{ fallback_model }}',
  '{{ models }}',
  '{{ prompt_router_name }}',
  '{{ routing_criteria }}',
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
INSERT INTO awscc.bedrock.intelligent_prompt_routers (
  Description,
  FallbackModel,
  Models,
  PromptRouterName,
  RoutingCriteria,
  Tags,
  region
)
SELECT
  '{{ description }}',
  '{{ fallback_model }}',
  '{{ models }}',
  '{{ prompt_router_name }}',
  '{{ routing_criteria }}',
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
  - name: intelligent_prompt_router
    props:
      - name: description
        value: '{{ description }}'
      - name: fallback_model
        value:
          model_arn: '{{ model_arn }}'
      - name: models
        value:
          - null
      - name: prompt_router_name
        value: '{{ prompt_router_name }}'
      - name: routing_criteria
        value:
          response_quality_difference: null
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>intelligent_prompt_router</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.bedrock.intelligent_prompt_routers
SET PatchDocument = string('{{ {
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ prompt_router_arn }}'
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
DELETE FROM awscc.bedrock.intelligent_prompt_routers
WHERE
  Identifier = '{{ prompt_router_arn }}' AND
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

To operate on the <code>intelligent_prompt_routers</code> resource, the following permissions are required:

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
bedrock:CreatePromptRouter,
bedrock:GetPromptRouter,
bedrock:TagResource,
bedrock:ListTagsForResource
```

</TabItem>
<TabItem value="read">

```json
bedrock:GetPromptRouter,
bedrock:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
bedrock:GetPromptRouter,
bedrock:ListTagsForResource,
bedrock:TagResource,
bedrock:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
bedrock:DeletePromptRouter,
bedrock:GetPromptRouter
```

</TabItem>
<TabItem value="list">

```json
bedrock:ListPromptRouters
```

</TabItem>
</Tabs>