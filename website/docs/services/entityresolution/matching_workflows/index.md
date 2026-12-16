---
title: matching_workflows
hide_title: false
hide_table_of_contents: false
keywords:
  - matching_workflows
  - entityresolution
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the matching_workflows resource in the awscc entityresolution service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>matching_workflow</code> resource or lists <code>matching_workflows</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>matching_workflows</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>MatchingWorkflow defined in AWS Entity Resolution service</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.entityresolution.matching_workflows" /></td></tr>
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
    "name": "workflow_name",
    "type": "string",
    "description": "The name of the MatchingWorkflow"
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of the MatchingWorkflow"
  },
  {
    "name": "input_source_config",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "input_source_arn",
        "type": "string",
        "description": "An Glue table ARN for the input source table"
      },
      {
        "name": "schema_arn",
        "type": "string",
        "description": "The SchemaMapping arn associated with the Schema"
      },
      {
        "name": "apply_normalization",
        "type": "boolean",
        "description": ""
      }
    ]
  },
  {
    "name": "output_source_config",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "output_s3_path",
        "type": "string",
        "description": "The S3 path to which Entity Resolution will write the output table"
      },
      {
        "name": "output",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "name",
            "type": "string",
            "description": ""
          },
          {
            "name": "hashed",
            "type": "boolean",
            "description": ""
          }
        ]
      },
      {
        "name": "kms_arn",
        "type": "string",
        "description": ""
      },
      {
        "name": "apply_normalization",
        "type": "boolean",
        "description": ""
      }
    ]
  },
  {
    "name": "resolution_techniques",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "resolution_type",
        "type": "string",
        "description": ""
      },
      {
        "name": "rule_based_properties",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "rules",
            "type": "array",
            "description": "",
            "children": [
              {
                "name": "rule_name",
                "type": "string",
                "description": ""
              },
              {
                "name": "matching_keys",
                "type": "array",
                "description": ""
              }
            ]
          },
          {
            "name": "attribute_matching_model",
            "type": "string",
            "description": ""
          },
          {
            "name": "match_purpose",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "rule_condition_properties",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "rules",
            "type": "array",
            "description": "",
            "children": [
              {
                "name": "rule_name",
                "type": "string",
                "description": ""
              },
              {
                "name": "condition",
                "type": "string",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "provider_properties",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "provider_service_arn",
            "type": "string",
            "description": "Arn of the Provider service being used."
          },
          {
            "name": "provider_configuration",
            "type": "object",
            "description": "Additional Provider configuration that would be required for the provider service. The Configuration must be in JSON string format"
          },
          {
            "name": "intermediate_source_configuration",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "intermediate_s3_path",
                "type": "string",
                "description": "The s3 path that would be used to stage the intermediate data being generated during workflow execution."
              }
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "role_arn",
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
    "name": "workflow_arn",
    "type": "string",
    "description": "The default MatchingWorkflow arn"
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "The time of this MatchingWorkflow got created"
  },
  {
    "name": "updated_at",
    "type": "string",
    "description": "The time of this MatchingWorkflow got last updated at"
  },
  {
    "name": "incremental_run_config",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "incremental_run_type",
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
    "name": "workflow_name",
    "type": "string",
    "description": "The name of the MatchingWorkflow"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-entityresolution-matchingworkflow.html"><code>AWS::EntityResolution::MatchingWorkflow</code></a>.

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
    <td><code>matching_workflows</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="WorkflowName, InputSourceConfig, OutputSourceConfig, ResolutionTechniques, RoleArn, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>matching_workflows</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>matching_workflows</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>matching_workflows_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>matching_workflows</code></td>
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

Gets all properties from an individual <code>matching_workflow</code>.
```sql
SELECT
  region,
  workflow_name,
  description,
  input_source_config,
  output_source_config,
  resolution_techniques,
  role_arn,
  tags,
  workflow_arn,
  created_at,
  updated_at,
  incremental_run_config
FROM awscc.entityresolution.matching_workflows
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ workflow_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>matching_workflows</code> in a region.
```sql
SELECT
  region,
  workflow_name
FROM awscc.entityresolution.matching_workflows_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>matching_workflow</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.entityresolution.matching_workflows (
  WorkflowName,
  InputSourceConfig,
  OutputSourceConfig,
  ResolutionTechniques,
  RoleArn,
  region
)
SELECT
  '{{ workflow_name }}',
  '{{ input_source_config }}',
  '{{ output_source_config }}',
  '{{ resolution_techniques }}',
  '{{ role_arn }}',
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
INSERT INTO awscc.entityresolution.matching_workflows (
  WorkflowName,
  Description,
  InputSourceConfig,
  OutputSourceConfig,
  ResolutionTechniques,
  RoleArn,
  Tags,
  IncrementalRunConfig,
  region
)
SELECT
  '{{ workflow_name }}',
  '{{ description }}',
  '{{ input_source_config }}',
  '{{ output_source_config }}',
  '{{ resolution_techniques }}',
  '{{ role_arn }}',
  '{{ tags }}',
  '{{ incremental_run_config }}',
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
  - name: matching_workflow
    props:
      - name: workflow_name
        value: '{{ workflow_name }}'
      - name: description
        value: '{{ description }}'
      - name: input_source_config
        value:
          - input_source_arn: '{{ input_source_arn }}'
            schema_arn: '{{ schema_arn }}'
            apply_normalization: '{{ apply_normalization }}'
      - name: output_source_config
        value:
          - output_s3_path: '{{ output_s3_path }}'
            output:
              - name: '{{ name }}'
                hashed: '{{ hashed }}'
            kms_arn: '{{ kms_arn }}'
            apply_normalization: '{{ apply_normalization }}'
      - name: resolution_techniques
        value:
          resolution_type: '{{ resolution_type }}'
          rule_based_properties:
            rules:
              - rule_name: '{{ rule_name }}'
                matching_keys:
                  - null
            attribute_matching_model: '{{ attribute_matching_model }}'
            match_purpose: '{{ match_purpose }}'
          rule_condition_properties:
            rules:
              - rule_name: null
                condition: '{{ condition }}'
          provider_properties:
            provider_service_arn: '{{ provider_service_arn }}'
            provider_configuration: {}
            intermediate_source_configuration:
              intermediate_s3_path: '{{ intermediate_s3_path }}'
      - name: role_arn
        value: '{{ role_arn }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: incremental_run_config
        value:
          incremental_run_type: '{{ incremental_run_type }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>matching_workflow</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.entityresolution.matching_workflows
SET PatchDocument = string('{{ {
    "Description": description,
    "InputSourceConfig": input_source_config,
    "OutputSourceConfig": output_source_config,
    "ResolutionTechniques": resolution_techniques,
    "RoleArn": role_arn,
    "Tags": tags,
    "IncrementalRunConfig": incremental_run_config
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ workflow_name }}'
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
DELETE FROM awscc.entityresolution.matching_workflows
WHERE
  Identifier = '{{ workflow_name }}' AND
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

To operate on the <code>matching_workflows</code> resource, the following permissions are required:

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
entityresolution:CreateMatchingWorkflow,
entityresolution:GetMatchingWorkflow,
entityresolution:TagResource,
kms:CreateGrant,
kms:DescribeKey,
iam:PassRole,
events:PutRule,
events:DeleteRule,
events:PutTargets,
events:ListTargetsByRule
```

</TabItem>
<TabItem value="read">

```json
entityresolution:GetMatchingWorkflow,
entityresolution:ListTagsForResource
```

</TabItem>
<TabItem value="delete">

```json
entityresolution:DeleteMatchingWorkflow,
entityresolution:GetMatchingWorkflow,
entityresolution:UntagResource,
events:PutRule,
events:DeleteRule,
events:PutTargets,
events:RemoveTargets,
events:ListTargetsByRule
```

</TabItem>
<TabItem value="list">

```json
entityresolution:ListMatchingWorkflows
```

</TabItem>
<TabItem value="update">

```json
entityresolution:GetMatchingWorkflow,
entityresolution:UpdateMatchingWorkflow,
entityresolution:ListTagsForResource,
entityresolution:TagResource,
entityresolution:UntagResource,
iam:PassRole,
kms:CreateGrant,
kms:DescribeKey,
events:PutRule,
events:DeleteRule,
events:PutTargets,
events:RemoveTargets,
events:ListTargetsByRule
```

</TabItem>
</Tabs>