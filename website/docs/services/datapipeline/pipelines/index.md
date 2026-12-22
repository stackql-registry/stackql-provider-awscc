---
title: pipelines
hide_title: false
hide_table_of_contents: false
keywords:
  - pipelines
  - datapipeline
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the pipelines resource in the awscc datapipeline service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>pipeline</code> resource or lists <code>pipelines</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>pipelines</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>An example resource schema demonstrating some basic constructs and validation rules.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.datapipeline.pipelines" /></td></tr>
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
    "name": "activate",
    "type": "boolean",
    "description": "Indicates whether to validate and start the pipeline or stop an active pipeline. By default, the value is set to true."
  },
  {
    "name": "description",
    "type": "string",
    "description": "A description of the pipeline."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of the pipeline."
  },
  {
    "name": "parameter_objects",
    "type": "array",
    "description": "The parameter objects used with the pipeline.",
    "children": [
      {
        "name": "attributes",
        "type": "array",
        "description": "The attributes of the parameter object.",
        "children": [
          {
            "name": "key",
            "type": "string",
            "description": "The field identifier."
          },
          {
            "name": "string_value",
            "type": "string",
            "description": "The field value, expressed as a String."
          }
        ]
      },
      {
        "name": "id",
        "type": "string",
        "description": "The ID of the parameter object."
      }
    ]
  },
  {
    "name": "parameter_values",
    "type": "array",
    "description": "The parameter values used with the pipeline.",
    "children": [
      {
        "name": "id",
        "type": "string",
        "description": "The ID of the parameter value."
      },
      {
        "name": "string_value",
        "type": "string",
        "description": "The field value, expressed as a String."
      }
    ]
  },
  {
    "name": "pipeline_objects",
    "type": "array",
    "description": "The objects that define the pipeline. These objects overwrite the existing pipeline definition. Not all objects, fields, and values can be updated. For information about restrictions, see Editing Your Pipeline in the AWS Data Pipeline Developer Guide.",
    "children": [
      {
        "name": "fields",
        "type": "array",
        "description": "Key-value pairs that define the properties of the object.",
        "children": [
          {
            "name": "key",
            "type": "string",
            "description": "Specifies the name of a field for a particular object. To view valid values for a particular field, see Pipeline Object Reference in the AWS Data Pipeline Developer Guide."
          },
          {
            "name": "ref_value",
            "type": "string",
            "description": "A field value that you specify as an identifier of another object in the same pipeline definition."
          },
          {
            "name": "string_value",
            "type": "string",
            "description": "A field value that you specify as a string. To view valid values for a particular field, see Pipeline Object Reference in the AWS Data Pipeline Developer Guide."
          }
        ]
      },
      {
        "name": "id",
        "type": "string",
        "description": "The ID of the object."
      },
      {
        "name": "name",
        "type": "string",
        "description": "The name of the object."
      }
    ]
  },
  {
    "name": "pipeline_tags",
    "type": "array",
    "description": "A list of arbitrary tags (key-value pairs) to associate with the pipeline, which you can use to control permissions. For more information, see Controlling Access to Pipelines and Resources in the AWS Data Pipeline Developer Guide.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key name of a tag."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value to associate with the key name."
      }
    ]
  },
  {
    "name": "pipeline_id",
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
<TabItem value="list">

<SchemaTable fields={[
  {
    "name": "pipeline_id",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-datapipeline-pipeline.html"><code>AWS::DataPipeline::Pipeline</code></a>.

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
    <td><code>pipelines</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>pipelines</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>pipelines</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>pipelines_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>pipelines</code></td>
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

Gets all properties from an individual <code>pipeline</code>.
```sql
SELECT
  region,
  activate,
  description,
  name,
  parameter_objects,
  parameter_values,
  pipeline_objects,
  pipeline_tags,
  pipeline_id
FROM awscc.datapipeline.pipelines
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ pipeline_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>pipelines</code> in a region.
```sql
SELECT
  region,
  pipeline_id
FROM awscc.datapipeline.pipelines_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>pipeline</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.datapipeline.pipelines (
  Name,
  region
)
SELECT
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
INSERT INTO awscc.datapipeline.pipelines (
  Activate,
  Description,
  Name,
  ParameterObjects,
  ParameterValues,
  PipelineObjects,
  PipelineTags,
  region
)
SELECT
  '{{ activate }}',
  '{{ description }}',
  '{{ name }}',
  '{{ parameter_objects }}',
  '{{ parameter_values }}',
  '{{ pipeline_objects }}',
  '{{ pipeline_tags }}',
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
  - name: pipeline
    props:
      - name: activate
        value: '{{ activate }}'
      - name: description
        value: '{{ description }}'
      - name: name
        value: '{{ name }}'
      - name: parameter_objects
        value:
          - attributes:
              - key: '{{ key }}'
                string_value: '{{ string_value }}'
            id: '{{ id }}'
      - name: parameter_values
        value:
          - id: '{{ id }}'
            string_value: '{{ string_value }}'
      - name: pipeline_objects
        value:
          - fields:
              - key: '{{ key }}'
                ref_value: '{{ ref_value }}'
                string_value: '{{ string_value }}'
            id: '{{ id }}'
            name: '{{ name }}'
      - name: pipeline_tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>pipeline</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.datapipeline.pipelines
SET PatchDocument = string('{{ {
    "Activate": activate,
    "ParameterObjects": parameter_objects,
    "ParameterValues": parameter_values,
    "PipelineObjects": pipeline_objects,
    "PipelineTags": pipeline_tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ pipeline_id }}'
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
DELETE FROM awscc.datapipeline.pipelines
WHERE
  Identifier = '{{ pipeline_id }}' AND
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

To operate on the <code>pipelines</code> resource, the following permissions are required:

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
datapipeline:CreatePipeline,
datapipeline:PutPipelineDefinition,
datapipeline:GetPipelineDefinition,
datapipeline:DescribePipelines,
datapipeline:ValidatePipelineDefinition,
datapipeline:ActivatePipeline,
datapipeline:AddTags,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
datapipeline:GetPipelineDefinition,
datapipeline:DescribePipelines
```

</TabItem>
<TabItem value="update">

```json
datapipeline:PutPipelineDefinition,
datapipeline:AddTags,
datapipeline:RemoveTags,
datapipeline:DeactivatePipeline,
datapipeline:GetPipelineDefinition,
datapipeline:ActivatePipeline,
datapipeline:ValidatePipelineDefinition,
datapipeline:DescribePipelines,
datapipeline:AddTags,
datapipeline:RemoveTags,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
datapipeline:DeletePipeline,
datapipeline:DescribePipelines,
datapipeline:GetPipelineDefinition,
datapipeline:RemoveTags
```

</TabItem>
<TabItem value="list">

```json
datapipeline:ListPipelines
```

</TabItem>
</Tabs>