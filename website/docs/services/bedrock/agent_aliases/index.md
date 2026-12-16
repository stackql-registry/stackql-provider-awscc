---
title: agent_aliases
hide_title: false
hide_table_of_contents: false
keywords:
  - agent_aliases
  - bedrock
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the agent_aliases resource in the awscc bedrock service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>agent_alias</code> resource or lists <code>agent_aliases</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>agent_aliases</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::Bedrock::AgentAlias Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.bedrock.agent_aliases" /></td></tr>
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
    "name": "agent_alias_arn",
    "type": "string",
    "description": "Arn representation of the Agent Alias."
  },
  {
    "name": "agent_alias_history_events",
    "type": "array",
    "description": "The list of history events for an alias for an Agent.",
    "children": [
      {
        "name": "routing_configuration",
        "type": "array",
        "description": "Routing configuration for an Agent alias.",
        "children": [
          {
            "name": "agent_version",
            "type": "string",
            "description": "Agent Version."
          }
        ]
      },
      {
        "name": "end_date",
        "type": "string",
        "description": "Time Stamp."
      },
      {
        "name": "start_date",
        "type": "string",
        "description": "Time Stamp."
      }
    ]
  },
  {
    "name": "agent_alias_id",
    "type": "string",
    "description": "Id for an Agent Alias generated at the server side."
  },
  {
    "name": "agent_alias_name",
    "type": "string",
    "description": "Name for a resource."
  },
  {
    "name": "agent_alias_status",
    "type": "string",
    "description": "The statuses an Agent Alias can be in."
  },
  {
    "name": "agent_id",
    "type": "string",
    "description": "Identifier for a resource."
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "Time Stamp."
  },
  {
    "name": "description",
    "type": "string",
    "description": "Description of the Resource."
  },
  {
    "name": "routing_configuration",
    "type": "array",
    "description": "Routing configuration for an Agent alias.",
    "children": [
      {
        "name": "agent_version",
        "type": "string",
        "description": "Agent Version."
      }
    ]
  },
  {
    "name": "tags",
    "type": "object",
    "description": "A map of tag keys and values"
  },
  {
    "name": "updated_at",
    "type": "string",
    "description": "Time Stamp."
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
    "name": "agent_alias_id",
    "type": "string",
    "description": "Id for an Agent Alias generated at the server side."
  },
  {
    "name": "agent_id",
    "type": "string",
    "description": "Identifier for a resource."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-bedrock-agentalias.html"><code>AWS::Bedrock::AgentAlias</code></a>.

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
    <td><code>agent_aliases</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="AgentAliasName, AgentId, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>agent_aliases</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>agent_aliases</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>agent_aliases_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>agent_aliases</code></td>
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

Gets all properties from an individual <code>agent_alias</code>.
```sql
SELECT
  region,
  agent_alias_arn,
  agent_alias_history_events,
  agent_alias_id,
  agent_alias_name,
  agent_alias_status,
  agent_id,
  created_at,
  description,
  routing_configuration,
  tags,
  updated_at
FROM awscc.bedrock.agent_aliases
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ agent_id }}|{{ agent_alias_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>agent_aliases</code> in a region.
```sql
SELECT
  region,
  agent_id,
  agent_alias_id
FROM awscc.bedrock.agent_aliases_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>agent_alias</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.bedrock.agent_aliases (
  AgentAliasName,
  AgentId,
  region
)
SELECT
  '{{ agent_alias_name }}',
  '{{ agent_id }}',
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
INSERT INTO awscc.bedrock.agent_aliases (
  AgentAliasName,
  AgentId,
  Description,
  RoutingConfiguration,
  Tags,
  region
)
SELECT
  '{{ agent_alias_name }}',
  '{{ agent_id }}',
  '{{ description }}',
  '{{ routing_configuration }}',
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
  - name: agent_alias
    props:
      - name: agent_alias_name
        value: '{{ agent_alias_name }}'
      - name: agent_id
        value: '{{ agent_id }}'
      - name: description
        value: '{{ description }}'
      - name: routing_configuration
        value:
          - agent_version: '{{ agent_version }}'
      - name: tags
        value: {}`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>agent_alias</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.bedrock.agent_aliases
SET PatchDocument = string('{{ {
    "AgentAliasName": agent_alias_name,
    "Description": description,
    "RoutingConfiguration": routing_configuration,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ agent_id }}|{{ agent_alias_id }}'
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
DELETE FROM awscc.bedrock.agent_aliases
WHERE
  Identifier = '{{ agent_id }}|{{ agent_alias_id }}' AND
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

To operate on the <code>agent_aliases</code> resource, the following permissions are required:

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
bedrock:PrepareAgent,
bedrock:GetAgent,
bedrock:CreateAgentAlias,
bedrock:TagResource,
bedrock:GetAgentAlias,
bedrock:ListTagsForResource
```

</TabItem>
<TabItem value="read">

```json
bedrock:GetAgentAlias,
bedrock:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
bedrock:PrepareAgent,
bedrock:GetAgent,
bedrock:UpdateAgentAlias,
bedrock:TagResource,
bedrock:UntagResource,
bedrock:GetAgentAlias,
bedrock:ListTagsForResource
```

</TabItem>
<TabItem value="delete">

```json
bedrock:DeleteAgentAlias
```

</TabItem>
<TabItem value="list">

```json
bedrock:ListAgentAliases
```

</TabItem>
</Tabs>