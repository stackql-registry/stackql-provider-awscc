---
title: flow_versions
hide_title: false
hide_table_of_contents: false
keywords:
  - flow_versions
  - bedrock
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the flow_versions resource in the awscc bedrock service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>flow_version</code> resource or lists <code>flow_versions</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>flow_versions</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::Bedrock::FlowVersion Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.bedrock.flow_versions" /></td></tr>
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
    "name": "flow_arn",
    "type": "string",
    "description": "Arn representation of the Flow"
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "Time Stamp."
  },
  {
    "name": "definition",
    "type": "object",
    "description": "Flow definition",
    "children": [
      {
        "name": "nodes",
        "type": "array",
        "description": "List of nodes in a flow",
        "children": [
          {
            "name": "name",
            "type": "string",
            "description": "Name of a node in a flow"
          },
          {
            "name": "type",
            "type": "string",
            "description": "Flow node types"
          },
          {
            "name": "configuration",
            "type": "object",
            "description": "Node configuration in a flow"
          },
          {
            "name": "inputs",
            "type": "array",
            "description": "List of node inputs in a flow",
            "children": [
              {
                "name": "name",
                "type": "string",
                "description": "Name of a node input in a flow"
              },
              {
                "name": "type",
                "type": "string",
                "description": "Type of input/output for a node in a flow"
              },
              {
                "name": "expression",
                "type": "string",
                "description": "Expression for a node input in a flow"
              }
            ]
          },
          {
            "name": "outputs",
            "type": "array",
            "description": "List of node outputs in a flow",
            "children": [
              {
                "name": "name",
                "type": "string",
                "description": "Name of a node output in a flow"
              },
              {
                "name": "type",
                "type": "string",
                "description": "Type of input/output for a node in a flow"
              }
            ]
          }
        ]
      },
      {
        "name": "connections",
        "type": "array",
        "description": "List of connections",
        "children": [
          {
            "name": "type",
            "type": "string",
            "description": "Connection type"
          },
          {
            "name": "name",
            "type": "string",
            "description": "Name of a connection in a flow"
          },
          {
            "name": "source",
            "type": "string",
            "description": "Name of a node in a flow"
          },
          {
            "name": "target",
            "type": "string",
            "description": "Name of a node in a flow"
          },
          {
            "name": "configuration",
            "type": "object",
            "description": "Connection configuration"
          }
        ]
      }
    ]
  },
  {
    "name": "description",
    "type": "string",
    "description": "Description of the flow version"
  },
  {
    "name": "execution_role_arn",
    "type": "string",
    "description": "ARN of a IAM role"
  },
  {
    "name": "flow_id",
    "type": "string",
    "description": "Identifier for a Flow"
  },
  {
    "name": "name",
    "type": "string",
    "description": "Name for the flow"
  },
  {
    "name": "status",
    "type": "string",
    "description": "Schema Type for Flow APIs"
  },
  {
    "name": "version",
    "type": "string",
    "description": "Numerical Version."
  },
  {
    "name": "customer_encryption_key_arn",
    "type": "string",
    "description": "A KMS key ARN"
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
    "name": "flow_arn",
    "type": "string",
    "description": "Arn representation of the Flow"
  },
  {
    "name": "version",
    "type": "string",
    "description": "Numerical Version."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-bedrock-flowversion.html"><code>AWS::Bedrock::FlowVersion</code></a>.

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
    <td><code>flow_versions</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="FlowArn, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>flow_versions</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>flow_versions</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>flow_versions_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>flow_versions</code></td>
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

Gets all properties from an individual <code>flow_version</code>.
```sql
SELECT
  region,
  flow_arn,
  created_at,
  definition,
  description,
  execution_role_arn,
  flow_id,
  name,
  status,
  version,
  customer_encryption_key_arn
FROM awscc.bedrock.flow_versions
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ flow_arn }}|{{ version }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>flow_versions</code> in a region.
```sql
SELECT
  region,
  flow_arn,
  version
FROM awscc.bedrock.flow_versions_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>flow_version</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.bedrock.flow_versions (
  FlowArn,
  region
)
SELECT
  '{{ flow_arn }}',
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
INSERT INTO awscc.bedrock.flow_versions (
  FlowArn,
  Description,
  region
)
SELECT
  '{{ flow_arn }}',
  '{{ description }}',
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
  - name: flow_version
    props:
      - name: flow_arn
        value: '{{ flow_arn }}'
      - name: description
        value: '{{ description }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.bedrock.flow_versions
WHERE
  Identifier = '{{ flow_arn }}|{{ version }}' AND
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

To operate on the <code>flow_versions</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
      { label: 'Update', value: 'update', },
    ]
}>
<TabItem value="create">

```json
bedrock:CreateFlowVersion,
bedrock:GetFlowVersion,
kms:GenerateDataKey,
kms:Decrypt,
bedrock:CreateGuardrail,
bedrock:CreateGuardrailVersion,
bedrock:GetGuardrail
```

</TabItem>
<TabItem value="read">

```json
bedrock:GetFlowVersion,
kms:Decrypt,
bedrock:GetGuardrail
```

</TabItem>
<TabItem value="delete">

```json
bedrock:DeleteFlowVersion,
bedrock:GetFlowVersion,
bedrock:DeleteGuardrail,
bedrock:GetGuardrail
```

</TabItem>
<TabItem value="list">

```json
bedrock:ListFlowVersions,
bedrock:ListGuardrails
```

</TabItem>
<TabItem value="update">

```json
noservice:NoAction
```

</TabItem>
</Tabs>