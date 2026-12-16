---
title: scaling_policies
hide_title: false
hide_table_of_contents: false
keywords:
  - scaling_policies
  - autoscaling
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the scaling_policies resource in the awscc autoscaling service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>scaling_policy</code> resource or lists <code>scaling_policies</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>scaling_policies</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The AWS::AutoScaling::ScalingPolicy resource specifies an Amazon EC2 Auto Scaling scaling policy so that the Auto Scaling group can scale the number of instances available for your application.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.autoscaling.scaling_policies" /></td></tr>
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
    "name": "metric_aggregation_type",
    "type": "string",
    "description": "The aggregation type for the CloudWatch metrics. The valid values are Minimum, Maximum, and Average. If the aggregation type is null, the value is treated as Average. Valid only if the policy type is StepScaling."
  },
  {
    "name": "policy_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "policy_type",
    "type": "string",
    "description": "One of the following policy types: TargetTrackingScaling, StepScaling, SimpleScaling (default), PredictiveScaling"
  },
  {
    "name": "predictive_scaling_configuration",
    "type": "object",
    "description": "A predictive scaling policy. Includes support for predefined metrics only.",
    "children": [
      {
        "name": "metric_specifications",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "customized_capacity_metric_specification",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "metric_data_queries",
                "type": "array",
                "description": ""
              }
            ]
          },
          {
            "name": "customized_load_metric_specification",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "metric_data_queries",
                "type": "array",
                "description": ""
              }
            ]
          },
          {
            "name": "customized_scaling_metric_specification",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "metric_data_queries",
                "type": "array",
                "description": ""
              }
            ]
          },
          {
            "name": "predefined_load_metric_specification",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "resource_label",
                "type": "string",
                "description": ""
              },
              {
                "name": "predefined_metric_type",
                "type": "string",
                "description": ""
              }
            ]
          },
          {
            "name": "target_value",
            "type": "number",
            "description": ""
          },
          {
            "name": "predefined_scaling_metric_specification",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "resource_label",
                "type": "string",
                "description": ""
              },
              {
                "name": "predefined_metric_type",
                "type": "string",
                "description": ""
              }
            ]
          },
          {
            "name": "predefined_metric_pair_specification",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "resource_label",
                "type": "string",
                "description": ""
              },
              {
                "name": "predefined_metric_type",
                "type": "string",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "max_capacity_breach_behavior",
        "type": "string",
        "description": ""
      },
      {
        "name": "max_capacity_buffer",
        "type": "integer",
        "description": ""
      },
      {
        "name": "scheduling_buffer_time",
        "type": "integer",
        "description": ""
      },
      {
        "name": "mode",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "scaling_adjustment",
    "type": "integer",
    "description": "The amount by which to scale, based on the specified adjustment type. A positive value adds to the current capacity while a negative number removes from the current capacity. For exact capacity, you must specify a positive value. Required if the policy type is SimpleScaling. (Not used with any other policy type.)"
  },
  {
    "name": "cooldown",
    "type": "string",
    "description": "The duration of the policy's cooldown period, in seconds. When a cooldown period is specified here, it overrides the default cooldown period defined for the Auto Scaling group."
  },
  {
    "name": "step_adjustments",
    "type": "array",
    "description": "A set of adjustments that enable you to scale based on the size of the alarm breach. Required if the policy type is StepScaling. (Not used with any other policy type.)",
    "children": [
      {
        "name": "metric_interval_upper_bound",
        "type": "number",
        "description": ""
      },
      {
        "name": "metric_interval_lower_bound",
        "type": "number",
        "description": ""
      },
      {
        "name": "scaling_adjustment",
        "type": "integer",
        "description": ""
      }
    ]
  },
  {
    "name": "auto_scaling_group_name",
    "type": "string",
    "description": "The name of the Auto Scaling group."
  },
  {
    "name": "min_adjustment_magnitude",
    "type": "integer",
    "description": "The minimum value to scale by when the adjustment type is PercentChangeInCapacity. For example, suppose that you create a step scaling policy to scale out an Auto Scaling group by 25 percent and you specify a MinAdjustmentMagnitude of 2. If the group has 4 instances and the scaling policy is performed, 25 percent of 4 is 1. However, because you specified a MinAdjustmentMagnitude of 2, Amazon EC2 Auto Scaling scales out the group by 2 instances."
  },
  {
    "name": "target_tracking_configuration",
    "type": "object",
    "description": "A target tracking scaling policy. Includes support for predefined or customized metrics.",
    "children": [
      {
        "name": "customized_metric_specification",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "metric_name",
            "type": "string",
            "description": ""
          },
          {
            "name": "dimensions",
            "type": "array",
            "description": "",
            "children": [
              {
                "name": "value",
                "type": "string",
                "description": ""
              },
              {
                "name": "name",
                "type": "string",
                "description": ""
              }
            ]
          },
          {
            "name": "metrics",
            "type": "array",
            "description": "",
            "children": [
              {
                "name": "label",
                "type": "string",
                "description": ""
              },
              {
                "name": "metric_stat",
                "type": "object",
                "description": ""
              },
              {
                "name": "id",
                "type": "string",
                "description": ""
              },
              {
                "name": "return_data",
                "type": "boolean",
                "description": ""
              },
              {
                "name": "expression",
                "type": "string",
                "description": ""
              },
              {
                "name": "period",
                "type": "integer",
                "description": ""
              }
            ]
          },
          {
            "name": "statistic",
            "type": "string",
            "description": ""
          },
          {
            "name": "unit",
            "type": "string",
            "description": ""
          },
          {
            "name": "namespace",
            "type": "string",
            "description": ""
          },
          {
            "name": "period",
            "type": "integer",
            "description": ""
          }
        ]
      },
      {
        "name": "target_value",
        "type": "number",
        "description": ""
      },
      {
        "name": "disable_scale_in",
        "type": "boolean",
        "description": ""
      },
      {
        "name": "predefined_metric_specification",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "resource_label",
            "type": "string",
            "description": ""
          },
          {
            "name": "predefined_metric_type",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "estimated_instance_warmup",
    "type": "integer",
    "description": "The estimated time, in seconds, until a newly launched instance can contribute to the CloudWatch metrics. If not provided, the default is to use the value from the default cooldown period for the Auto Scaling group. Valid only if the policy type is TargetTrackingScaling or StepScaling."
  },
  {
    "name": "adjustment_type",
    "type": "string",
    "description": "Specifies how the scaling adjustment is interpreted. The valid values are ChangeInCapacity, ExactCapacity, and PercentChangeInCapacity."
  },
  {
    "name": "arn",
    "type": "string",
    "description": "The ARN of the AutoScaling scaling policy"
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
    "description": "The ARN of the AutoScaling scaling policy"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-autoscaling-scalingpolicy.html"><code>AWS::AutoScaling::ScalingPolicy</code></a>.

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
    <td><code>scaling_policies</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="AutoScalingGroupName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>scaling_policies</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>scaling_policies</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>scaling_policies_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>scaling_policies</code></td>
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

Gets all properties from an individual <code>scaling_policy</code>.
```sql
SELECT
  region,
  metric_aggregation_type,
  policy_name,
  policy_type,
  predictive_scaling_configuration,
  scaling_adjustment,
  cooldown,
  step_adjustments,
  auto_scaling_group_name,
  min_adjustment_magnitude,
  target_tracking_configuration,
  estimated_instance_warmup,
  adjustment_type,
  arn
FROM awscc.autoscaling.scaling_policies
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>scaling_policies</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.autoscaling.scaling_policies_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>scaling_policy</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.autoscaling.scaling_policies (
  AutoScalingGroupName,
  region
)
SELECT
  '{{ auto_scaling_group_name }}',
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
INSERT INTO awscc.autoscaling.scaling_policies (
  MetricAggregationType,
  PolicyType,
  PredictiveScalingConfiguration,
  ScalingAdjustment,
  Cooldown,
  StepAdjustments,
  AutoScalingGroupName,
  MinAdjustmentMagnitude,
  TargetTrackingConfiguration,
  EstimatedInstanceWarmup,
  AdjustmentType,
  region
)
SELECT
  '{{ metric_aggregation_type }}',
  '{{ policy_type }}',
  '{{ predictive_scaling_configuration }}',
  '{{ scaling_adjustment }}',
  '{{ cooldown }}',
  '{{ step_adjustments }}',
  '{{ auto_scaling_group_name }}',
  '{{ min_adjustment_magnitude }}',
  '{{ target_tracking_configuration }}',
  '{{ estimated_instance_warmup }}',
  '{{ adjustment_type }}',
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
  - name: scaling_policy
    props:
      - name: metric_aggregation_type
        value: '{{ metric_aggregation_type }}'
      - name: policy_type
        value: '{{ policy_type }}'
      - name: predictive_scaling_configuration
        value:
          metric_specifications:
            - customized_capacity_metric_specification:
                metric_data_queries:
                  - label: '{{ label }}'
                    metric_stat:
                      metric:
                        metric_name: '{{ metric_name }}'
                        dimensions:
                          - value: '{{ value }}'
                            name: '{{ name }}'
                        namespace: '{{ namespace }}'
                      stat: '{{ stat }}'
                      unit: '{{ unit }}'
                    id: '{{ id }}'
                    return_data: '{{ return_data }}'
                    expression: '{{ expression }}'
              customized_load_metric_specification:
                metric_data_queries:
                  - null
              customized_scaling_metric_specification:
                metric_data_queries:
                  - null
              predefined_load_metric_specification:
                resource_label: '{{ resource_label }}'
                predefined_metric_type: '{{ predefined_metric_type }}'
              target_value: null
              predefined_scaling_metric_specification:
                resource_label: '{{ resource_label }}'
                predefined_metric_type: '{{ predefined_metric_type }}'
              predefined_metric_pair_specification:
                resource_label: '{{ resource_label }}'
                predefined_metric_type: '{{ predefined_metric_type }}'
          max_capacity_breach_behavior: '{{ max_capacity_breach_behavior }}'
          max_capacity_buffer: '{{ max_capacity_buffer }}'
          scheduling_buffer_time: '{{ scheduling_buffer_time }}'
          mode: '{{ mode }}'
      - name: scaling_adjustment
        value: '{{ scaling_adjustment }}'
      - name: cooldown
        value: '{{ cooldown }}'
      - name: step_adjustments
        value:
          - metric_interval_upper_bound: null
            metric_interval_lower_bound: null
            scaling_adjustment: '{{ scaling_adjustment }}'
      - name: auto_scaling_group_name
        value: '{{ auto_scaling_group_name }}'
      - name: min_adjustment_magnitude
        value: '{{ min_adjustment_magnitude }}'
      - name: target_tracking_configuration
        value:
          customized_metric_specification:
            metric_name: '{{ metric_name }}'
            dimensions:
              - null
            metrics:
              - label: '{{ label }}'
                metric_stat:
                  metric: null
                  stat: '{{ stat }}'
                  unit: '{{ unit }}'
                  period: '{{ period }}'
                id: '{{ id }}'
                return_data: '{{ return_data }}'
                expression: '{{ expression }}'
                period: '{{ period }}'
            statistic: '{{ statistic }}'
            unit: '{{ unit }}'
            namespace: '{{ namespace }}'
            period: '{{ period }}'
          target_value: null
          disable_scale_in: '{{ disable_scale_in }}'
          predefined_metric_specification:
            resource_label: '{{ resource_label }}'
            predefined_metric_type: '{{ predefined_metric_type }}'
      - name: estimated_instance_warmup
        value: '{{ estimated_instance_warmup }}'
      - name: adjustment_type
        value: '{{ adjustment_type }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>scaling_policy</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.autoscaling.scaling_policies
SET PatchDocument = string('{{ {
    "MetricAggregationType": metric_aggregation_type,
    "PolicyType": policy_type,
    "PredictiveScalingConfiguration": predictive_scaling_configuration,
    "ScalingAdjustment": scaling_adjustment,
    "Cooldown": cooldown,
    "StepAdjustments": step_adjustments,
    "MinAdjustmentMagnitude": min_adjustment_magnitude,
    "TargetTrackingConfiguration": target_tracking_configuration,
    "EstimatedInstanceWarmup": estimated_instance_warmup,
    "AdjustmentType": adjustment_type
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
DELETE FROM awscc.autoscaling.scaling_policies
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

To operate on the <code>scaling_policies</code> resource, the following permissions are required:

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
autoscaling:DescribePolicies,
autoscaling:PutScalingPolicy,
cloudwatch:GetMetricData
```

</TabItem>
<TabItem value="read">

```json
autoscaling:DescribePolicies
```

</TabItem>
<TabItem value="update">

```json
autoscaling:DescribePolicies,
autoscaling:PutScalingPolicy,
cloudwatch:GetMetricData
```

</TabItem>
<TabItem value="delete">

```json
autoscaling:DeletePolicy,
autoscaling:DescribePolicies
```

</TabItem>
<TabItem value="list">

```json
autoscaling:DescribePolicies
```

</TabItem>
</Tabs>