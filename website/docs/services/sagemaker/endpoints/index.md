---
title: endpoints
hide_title: false
hide_table_of_contents: false
keywords:
  - endpoints
  - sagemaker
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the endpoints resource in the awscc sagemaker service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>endpoint</code> resource or lists <code>endpoints</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>endpoints</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::SageMaker::Endpoint</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.sagemaker.endpoints" /></td></tr>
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
    "name": "deployment_config",
    "type": "object",
    "description": "Specifies deployment configuration for updating the SageMaker endpoint. Includes rollback and update policies.",
    "children": [
      {
        "name": "auto_rollback_configuration",
        "type": "object",
        "description": "Configuration for automatic rollback if an error occurs during deployment.",
        "children": [
          {
            "name": "alarms",
            "type": "array",
            "description": "List of CloudWatch alarms to monitor during the deployment. If any alarm goes off, the deployment is rolled back.",
            "children": [
              {
                "name": "alarm_name",
                "type": "string",
                "description": "The name of the CloudWatch alarm."
              }
            ]
          }
        ]
      },
      {
        "name": "blue_green_update_policy",
        "type": "object",
        "description": "Configuration for blue-green update deployment policies.",
        "children": [
          {
            "name": "maximum_execution_timeout_in_seconds",
            "type": "integer",
            "description": "The maximum time allowed for the blue/green update, in seconds."
          },
          {
            "name": "termination_wait_in_seconds",
            "type": "integer",
            "description": "The wait time before terminating the old endpoint during a blue/green deployment."
          },
          {
            "name": "traffic_routing_configuration",
            "type": "object",
            "description": "The traffic routing configuration for the blue/green deployment.",
            "children": [
              {
                "name": "canary_size",
                "type": "object",
                "description": "Specifies the size of the canary traffic in a canary deployment."
              },
              {
                "name": "type",
                "type": "string",
                "description": "Specifies the type of traffic routing (e.g., 'AllAtOnce', 'Canary', 'Linear')."
              },
              {
                "name": "wait_interval_in_seconds",
                "type": "integer",
                "description": "Specifies the wait interval between traffic shifts, in seconds."
              }
            ]
          }
        ]
      },
      {
        "name": "rolling_update_policy",
        "type": "object",
        "description": "Configuration for rolling update deployment policies.",
        "children": [
          {
            "name": "maximum_batch_size",
            "type": "object",
            "description": "Specifies the maximum batch size for each rolling update.",
            "children": [
              {
                "name": "type",
                "type": "string",
                "description": "Specifies whether the <code>Value</code> is an instance count or a capacity unit."
              },
              {
                "name": "value",
                "type": "integer",
                "description": "The value representing either the number of instances or the number of capacity units."
              }
            ]
          },
          {
            "name": "maximum_execution_timeout_in_seconds",
            "type": "integer",
            "description": "The maximum time allowed for the rolling update, in seconds."
          },
          {
            "name": "wait_interval_in_seconds",
            "type": "integer",
            "description": "The time to wait between steps during the rolling update, in seconds."
          }
        ]
      }
    ]
  },
  {
    "name": "endpoint_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the endpoint."
  },
  {
    "name": "endpoint_config_name",
    "type": "string",
    "description": "The name of the endpoint configuration for the SageMaker endpoint. This is a required property."
  },
  {
    "name": "endpoint_name",
    "type": "string",
    "description": "The name of the SageMaker endpoint. This name must be unique within an AWS Region."
  },
  {
    "name": "exclude_retained_variant_properties",
    "type": "array",
    "description": "Specifies a list of variant properties that you want to exclude when updating an endpoint.",
    "children": [
      {
        "name": "variant_property_type",
        "type": "string",
        "description": "The type of variant property (e.g., 'DesiredInstanceCount', 'DesiredWeight', 'DataCaptureConfig')."
      }
    ]
  },
  {
    "name": "retain_all_variant_properties",
    "type": "boolean",
    "description": "When set to true, retains all variant properties for an endpoint when it is updated."
  },
  {
    "name": "retain_deployment_config",
    "type": "boolean",
    "description": "When set to true, retains the deployment configuration during endpoint updates."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key of the tag."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value of the tag."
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
    "name": "endpoint_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the endpoint."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-sagemaker-endpoint.html"><code>AWS::SageMaker::Endpoint</code></a>.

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
    <td><code>endpoints</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="EndpointConfigName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>endpoints</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>endpoints</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>endpoints_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>endpoints</code></td>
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

Gets all properties from an individual <code>endpoint</code>.
```sql
SELECT
  region,
  deployment_config,
  endpoint_arn,
  endpoint_config_name,
  endpoint_name,
  exclude_retained_variant_properties,
  retain_all_variant_properties,
  retain_deployment_config,
  tags
FROM awscc.sagemaker.endpoints
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ endpoint_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>endpoints</code> in a region.
```sql
SELECT
  region,
  endpoint_arn
FROM awscc.sagemaker.endpoints_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>endpoint</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.sagemaker.endpoints (
  EndpointConfigName,
  region
)
SELECT
  '{{ endpoint_config_name }}',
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
INSERT INTO awscc.sagemaker.endpoints (
  DeploymentConfig,
  EndpointConfigName,
  ExcludeRetainedVariantProperties,
  RetainAllVariantProperties,
  RetainDeploymentConfig,
  Tags,
  region
)
SELECT
  '{{ deployment_config }}',
  '{{ endpoint_config_name }}',
  '{{ exclude_retained_variant_properties }}',
  '{{ retain_all_variant_properties }}',
  '{{ retain_deployment_config }}',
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
  - name: endpoint
    props:
      - name: deployment_config
        value:
          auto_rollback_configuration:
            alarms:
              - alarm_name: '{{ alarm_name }}'
          blue_green_update_policy:
            maximum_execution_timeout_in_seconds: '{{ maximum_execution_timeout_in_seconds }}'
            termination_wait_in_seconds: '{{ termination_wait_in_seconds }}'
            traffic_routing_configuration:
              canary_size:
                type: '{{ type }}'
                value: '{{ value }}'
              linear_step_size: null
              type: '{{ type }}'
              wait_interval_in_seconds: '{{ wait_interval_in_seconds }}'
          rolling_update_policy:
            maximum_batch_size: null
            maximum_execution_timeout_in_seconds: '{{ maximum_execution_timeout_in_seconds }}'
            rollback_maximum_batch_size: null
            wait_interval_in_seconds: '{{ wait_interval_in_seconds }}'
      - name: endpoint_config_name
        value: '{{ endpoint_config_name }}'
      - name: exclude_retained_variant_properties
        value:
          - variant_property_type: '{{ variant_property_type }}'
      - name: retain_all_variant_properties
        value: '{{ retain_all_variant_properties }}'
      - name: retain_deployment_config
        value: '{{ retain_deployment_config }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>endpoint</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.sagemaker.endpoints
SET PatchDocument = string('{{ {
    "DeploymentConfig": deployment_config,
    "EndpointConfigName": endpoint_config_name,
    "ExcludeRetainedVariantProperties": exclude_retained_variant_properties,
    "RetainAllVariantProperties": retain_all_variant_properties,
    "RetainDeploymentConfig": retain_deployment_config,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ endpoint_arn }}'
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
DELETE FROM awscc.sagemaker.endpoints
WHERE
  Identifier = '{{ endpoint_arn }}' AND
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

To operate on the <code>endpoints</code> resource, the following permissions are required:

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
sagemaker:CreateEndpoint,
sagemaker:DescribeEndpoint,
sagemaker:AddTags
```

</TabItem>
<TabItem value="read">

```json
sagemaker:DescribeEndpoint,
sagemaker:ListTags
```

</TabItem>
<TabItem value="update">

```json
sagemaker:UpdateEndpoint,
sagemaker:DescribeEndpoint,
sagemaker:AddTags,
sagemaker:DeleteTags
```

</TabItem>
<TabItem value="delete">

```json
sagemaker:DeleteEndpoint,
sagemaker:DescribeEndpoint
```

</TabItem>
<TabItem value="list">

```json
sagemaker:ListEndpoints
```

</TabItem>
</Tabs>