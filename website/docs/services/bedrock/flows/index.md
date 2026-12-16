---
title: flows
hide_title: false
hide_table_of_contents: false
keywords:
  - flows
  - bedrock
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the flows resource in the awscc bedrock service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>flow</code> resource or lists <code>flows</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>flows</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::Bedrock::Flow Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.bedrock.flows" /></td></tr>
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
              },
              {
                "name": "category",
                "type": "string",
                "description": "Optional tag to classify input type, currently exclusive to LoopNode"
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
    "name": "definition_string",
    "type": "string",
    "description": "A JSON string containing a Definition with the same schema as the Definition property of this resource"
  },
  {
    "name": "definition_s3_location",
    "type": "object",
    "description": "A bucket, key and optional version pointing to an S3 object containing a UTF-8 encoded JSON string Definition with the same schema as the Definition property of this resource",
    "children": [
      {
        "name": "bucket",
        "type": "string",
        "description": "A bucket in S3"
      },
      {
        "name": "key",
        "type": "string",
        "description": "A object key in S3"
      },
      {
        "name": "version",
        "type": "string",
        "description": "The version of the the S3 object to use"
      }
    ]
  },
  {
    "name": "definition_substitutions",
    "type": "object",
    "description": "When supplied with DefinitionString or DefinitionS3Location, substrings in the definition matching $&#123;keyname&#125; will be replaced with the associated value from this map"
  },
  {
    "name": "description",
    "type": "string",
    "description": "Description of the flow"
  },
  {
    "name": "execution_role_arn",
    "type": "string",
    "description": "ARN of a IAM role"
  },
  {
    "name": "id",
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
    "name": "updated_at",
    "type": "string",
    "description": "Time Stamp."
  },
  {
    "name": "customer_encryption_key_arn",
    "type": "string",
    "description": "A KMS key ARN"
  },
  {
    "name": "validations",
    "type": "array",
    "description": "List of flow validations",
    "children": [
      {
        "name": "message",
        "type": "string",
        "description": "validation message"
      }
    ]
  },
  {
    "name": "version",
    "type": "string",
    "description": "Draft Version."
  },
  {
    "name": "tags",
    "type": "object",
    "description": "A map of tag keys and values"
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
    "description": "Arn representation of the Flow"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-bedrock-flow.html"><code>AWS::Bedrock::Flow</code></a>.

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
    <td><code>flows</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="ExecutionRoleArn, Name, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>flows</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>flows</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>flows_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>flows</code></td>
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

Gets all properties from an individual <code>flow</code>.
```sql
SELECT
  region,
  arn,
  created_at,
  definition,
  definition_string,
  definition_s3_location,
  definition_substitutions,
  description,
  execution_role_arn,
  id,
  name,
  status,
  updated_at,
  customer_encryption_key_arn,
  validations,
  version,
  tags,
  test_alias_tags
FROM awscc.bedrock.flows
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>flows</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.bedrock.flows_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>flow</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.bedrock.flows (
  ExecutionRoleArn,
  Name,
  region
)
SELECT
  '{{ execution_role_arn }}',
  '{{ name }}',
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
INSERT INTO awscc.bedrock.flows (
  Definition,
  DefinitionString,
  DefinitionS3Location,
  DefinitionSubstitutions,
  Description,
  ExecutionRoleArn,
  Name,
  CustomerEncryptionKeyArn,
  Tags,
  TestAliasTags,
  region
)
SELECT
  '{{ definition }}',
  '{{ definition_string }}',
  '{{ definition_s3_location }}',
  '{{ definition_substitutions }}',
  '{{ description }}',
  '{{ execution_role_arn }}',
  '{{ name }}',
  '{{ customer_encryption_key_arn }}',
  '{{ tags }}',
  '{{ test_alias_tags }}',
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
  - name: flow
    props:
      - name: definition
        value:
          nodes:
            - name: '{{ name }}'
              type: '{{ type }}'
              configuration: null
              inputs:
                - name: '{{ name }}'
                  type: '{{ type }}'
                  expression: '{{ expression }}'
                  category: '{{ category }}'
              outputs:
                - name: '{{ name }}'
                  type: null
          connections:
            - type: '{{ type }}'
              name: '{{ name }}'
              source: '{{ source }}'
              target: '{{ target }}'
              configuration: null
      - name: definition_string
        value: '{{ definition_string }}'
      - name: definition_s3_location
        value:
          bucket: '{{ bucket }}'
          key: '{{ key }}'
          version: '{{ version }}'
      - name: definition_substitutions
        value: {}
      - name: description
        value: '{{ description }}'
      - name: execution_role_arn
        value: '{{ execution_role_arn }}'
      - name: name
        value: '{{ name }}'
      - name: customer_encryption_key_arn
        value: '{{ customer_encryption_key_arn }}'
      - name: tags
        value: {}
      - name: test_alias_tags
        value: null`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>flow</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.bedrock.flows
SET PatchDocument = string('{{ {
    "Definition": definition,
    "DefinitionString": definition_string,
    "DefinitionS3Location": definition_s3_location,
    "DefinitionSubstitutions": definition_substitutions,
    "Description": description,
    "ExecutionRoleArn": execution_role_arn,
    "Name": name,
    "CustomerEncryptionKeyArn": customer_encryption_key_arn,
    "Tags": tags,
    "TestAliasTags": test_alias_tags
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
DELETE FROM awscc.bedrock.flows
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

To operate on the <code>flows</code> resource, the following permissions are required:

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
bedrock:CreateFlow,
bedrock:GetFlow,
bedrock:PrepareFlow,
iam:PassRole,
s3:GetObject,
s3:GetObjectVersion,
bedrock:TagResource,
bedrock:ListTagsForResource,
kms:GenerateDataKey,
kms:Decrypt,
bedrock:CreateGuardrail,
bedrock:CreateGuardrailVersion,
bedrock:GetGuardrail
```

</TabItem>
<TabItem value="read">

```json
bedrock:GetFlow,
bedrock:ListTagsForResource,
kms:Decrypt,
bedrock:GetGuardrail
```

</TabItem>
<TabItem value="update">

```json
bedrock:UpdateFlow,
bedrock:GetFlow,
bedrock:PrepareFlow,
iam:PassRole,
s3:GetObject,
s3:GetObjectVersion,
bedrock:TagResource,
bedrock:UntagResource,
bedrock:ListTagsForResource,
kms:GenerateDataKey,
kms:Decrypt,
bedrock:UpdateGuardrail,
bedrock:GetGuardrail
```

</TabItem>
<TabItem value="delete">

```json
bedrock:DeleteFlow,
bedrock:GetFlow,
bedrock:DeleteGuardrail,
bedrock:GetGuardrail
```

</TabItem>
<TabItem value="list">

```json
bedrock:ListFlows,
bedrock:ListGuardrails
```

</TabItem>
</Tabs>