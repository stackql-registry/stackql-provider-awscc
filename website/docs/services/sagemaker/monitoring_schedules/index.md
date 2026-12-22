---
title: monitoring_schedules
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_schedules
  - sagemaker
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_schedules resource in the awscc sagemaker service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>monitoring_schedule</code> resource or lists <code>monitoring_schedules</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>monitoring_schedules</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::SageMaker::MonitoringSchedule</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.sagemaker.monitoring_schedules" /></td></tr>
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
    "name": "monitoring_schedule_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the monitoring schedule."
  },
  {
    "name": "monitoring_schedule_name",
    "type": "string",
    "description": "The name of the monitoring schedule."
  },
  {
    "name": "monitoring_schedule_config",
    "type": "object",
    "description": "The configuration object that specifies the monitoring schedule and defines the monitoring job.",
    "children": [
      {
        "name": "monitoring_job_definition",
        "type": "object",
        "description": "Defines the monitoring job.",
        "children": [
          {
            "name": "baseline_config",
            "type": "object",
            "description": "Baseline configuration used to validate that the data conforms to the specified constraints and statistics.",
            "children": [
              {
                "name": "constraints_resource",
                "type": "object",
                "description": "The baseline constraints resource for a monitoring job."
              },
              {
                "name": "statistics_resource",
                "type": "object",
                "description": "The baseline statistics resource for a monitoring job."
              }
            ]
          },
          {
            "name": "environment",
            "type": "object",
            "description": "Sets the environment variables in the Docker container"
          },
          {
            "name": "monitoring_app_specification",
            "type": "object",
            "description": "Container image configuration object for the monitoring job.",
            "children": [
              {
                "name": "container_arguments",
                "type": "array",
                "description": "An array of arguments for the container used to run the monitoring job."
              },
              {
                "name": "container_entrypoint",
                "type": "array",
                "description": "Specifies the entrypoint for a container used to run the monitoring job."
              },
              {
                "name": "image_uri",
                "type": "string",
                "description": "The container image to be run by the monitoring job."
              },
              {
                "name": "post_analytics_processor_source_uri",
                "type": "string",
                "description": "An Amazon S3 URI to a script that is called after analysis has been performed. Applicable only for the built-in (first party) containers."
              }
            ]
          },
          {
            "name": "monitoring_inputs",
            "type": "array",
            "description": "The array of inputs for the monitoring job.",
            "children": [
              {
                "name": "endpoint_input",
                "type": "object",
                "description": "The endpoint for a monitoring job."
              },
              {
                "name": "batch_transform_input",
                "type": "object",
                "description": "The batch transform input for a monitoring job."
              }
            ]
          },
          {
            "name": "monitoring_output_config",
            "type": "object",
            "description": "The output configuration for monitoring jobs.",
            "children": [
              {
                "name": "kms_key_id",
                "type": "string",
                "description": "The AWS Key Management Service (AWS KMS) key that Amazon SageMaker uses to encrypt the model artifacts at rest using Amazon S3 server-side encryption."
              },
              {
                "name": "monitoring_outputs",
                "type": "array",
                "description": "Monitoring outputs for monitoring jobs. This is where the output of the periodic monitoring jobs is uploaded."
              }
            ]
          },
          {
            "name": "monitoring_resources",
            "type": "object",
            "description": "Identifies the resources to deploy for a monitoring job.",
            "children": [
              {
                "name": "cluster_config",
                "type": "object",
                "description": "Configuration for the cluster used to run model monitoring jobs."
              }
            ]
          },
          {
            "name": "network_config",
            "type": "object",
            "description": "Networking options for a job, such as network traffic encryption between containers, whether to allow inbound and outbound network calls to and from containers, and the VPC subnets and security groups to use for VPC-enabled jobs.",
            "children": [
              {
                "name": "enable_inter_container_traffic_encryption",
                "type": "boolean",
                "description": "Whether to encrypt all communications between distributed processing jobs. Choose True to encrypt communications. Encryption provides greater security for distributed processing jobs, but the processing might take longer."
              },
              {
                "name": "enable_network_isolation",
                "type": "boolean",
                "description": "Whether to allow inbound and outbound network calls to and from the containers used for the processing job."
              },
              {
                "name": "vpc_config",
                "type": "object",
                "description": "Specifies a VPC that your training jobs and hosted models have access to. Control access to and from your training and model containers by configuring the VPC."
              }
            ]
          },
          {
            "name": "role_arn",
            "type": "string",
            "description": "The Amazon Resource Name (ARN) of an IAM role that Amazon SageMaker can assume to perform tasks on your behalf."
          },
          {
            "name": "stopping_condition",
            "type": "object",
            "description": "Specifies a time limit for how long the monitoring job is allowed to run.",
            "children": [
              {
                "name": "max_runtime_in_seconds",
                "type": "integer",
                "description": "The maximum runtime allowed in seconds."
              }
            ]
          }
        ]
      },
      {
        "name": "monitoring_job_definition_name",
        "type": "string",
        "description": "Name of the job definition"
      },
      {
        "name": "monitoring_type",
        "type": "string",
        "description": "The type of monitoring job."
      },
      {
        "name": "schedule_config",
        "type": "object",
        "description": "Configuration details about the monitoring schedule.",
        "children": [
          {
            "name": "schedule_expression",
            "type": "string",
            "description": "A cron expression or 'NOW' that describes details about the monitoring schedule."
          },
          {
            "name": "data_analysis_start_time",
            "type": "string",
            "description": "Data Analysis start time, e.g. -PT1H"
          }
        ]
      }
    ]
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key name of the tag. You can specify a value that is 1 to 127 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for the tag. You can specify a value that is 1 to 255 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      }
    ]
  },
  {
    "name": "creation_time",
    "type": "string",
    "description": "The time at which the schedule was created."
  },
  {
    "name": "endpoint_name",
    "type": "string",
    "description": "The name of the endpoint used to run the monitoring job."
  },
  {
    "name": "failure_reason",
    "type": "string",
    "description": "Contains the reason a monitoring job failed, if it failed."
  },
  {
    "name": "last_modified_time",
    "type": "string",
    "description": "A timestamp that indicates the last time the monitoring job was modified."
  },
  {
    "name": "last_monitoring_execution_summary",
    "type": "object",
    "description": "Describes metadata on the last execution to run, if there was one.",
    "children": [
      {
        "name": "creation_time",
        "type": "string",
        "description": "The time at which the monitoring job was created."
      },
      {
        "name": "failure_reason",
        "type": "string",
        "description": "Contains the reason a monitoring job failed, if it failed."
      },
      {
        "name": "last_modified_time",
        "type": "string",
        "description": "A timestamp that indicates the last time the monitoring job was modified."
      },
      {
        "name": "monitoring_execution_status",
        "type": "string",
        "description": "The status of the monitoring job."
      },
      {
        "name": "processing_job_arn",
        "type": "string",
        "description": "The Amazon Resource Name (ARN) of the monitoring job."
      },
      {
        "name": "scheduled_time",
        "type": "string",
        "description": "The time the monitoring job was scheduled."
      }
    ]
  },
  {
    "name": "monitoring_schedule_status",
    "type": "string",
    "description": "The status of a schedule job."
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
    "name": "monitoring_schedule_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the monitoring schedule."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-sagemaker-monitoringschedule.html"><code>AWS::SageMaker::MonitoringSchedule</code></a>.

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
    <td><code>monitoring_schedules</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="MonitoringScheduleConfig, MonitoringScheduleName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>monitoring_schedules</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>monitoring_schedules</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>monitoring_schedules_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>monitoring_schedules</code></td>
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

Gets all properties from an individual <code>monitoring_schedule</code>.
```sql
SELECT
  region,
  monitoring_schedule_arn,
  monitoring_schedule_name,
  monitoring_schedule_config,
  tags,
  creation_time,
  endpoint_name,
  failure_reason,
  last_modified_time,
  last_monitoring_execution_summary,
  monitoring_schedule_status
FROM awscc.sagemaker.monitoring_schedules
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ monitoring_schedule_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>monitoring_schedules</code> in a region.
```sql
SELECT
  region,
  monitoring_schedule_arn
FROM awscc.sagemaker.monitoring_schedules_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>monitoring_schedule</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.sagemaker.monitoring_schedules (
  MonitoringScheduleName,
  MonitoringScheduleConfig,
  region
)
SELECT
  '{{ monitoring_schedule_name }}',
  '{{ monitoring_schedule_config }}',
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
INSERT INTO awscc.sagemaker.monitoring_schedules (
  MonitoringScheduleName,
  MonitoringScheduleConfig,
  Tags,
  EndpointName,
  FailureReason,
  LastMonitoringExecutionSummary,
  MonitoringScheduleStatus,
  region
)
SELECT
  '{{ monitoring_schedule_name }}',
  '{{ monitoring_schedule_config }}',
  '{{ tags }}',
  '{{ endpoint_name }}',
  '{{ failure_reason }}',
  '{{ last_monitoring_execution_summary }}',
  '{{ monitoring_schedule_status }}',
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
  - name: monitoring_schedule
    props:
      - name: monitoring_schedule_name
        value: '{{ monitoring_schedule_name }}'
      - name: monitoring_schedule_config
        value:
          monitoring_job_definition:
            baseline_config:
              constraints_resource:
                s3_uri: '{{ s3_uri }}'
              statistics_resource:
                s3_uri: null
            environment: {}
            monitoring_app_specification:
              container_arguments:
                - '{{ container_arguments[0] }}'
              container_entrypoint:
                - '{{ container_entrypoint[0] }}'
              image_uri: '{{ image_uri }}'
              post_analytics_processor_source_uri: null
              record_preprocessor_source_uri: null
            monitoring_inputs:
              - endpoint_input:
                  endpoint_name: '{{ endpoint_name }}'
                  local_path: '{{ local_path }}'
                  s3_data_distribution_type: '{{ s3_data_distribution_type }}'
                  s3_input_mode: '{{ s3_input_mode }}'
                  exclude_features_attribute: '{{ exclude_features_attribute }}'
                batch_transform_input:
                  data_captured_destination_s3_uri: '{{ data_captured_destination_s3_uri }}'
                  dataset_format:
                    csv:
                      header: '{{ header }}'
                    json:
                      line: '{{ line }}'
                    parquet: '{{ parquet }}'
                  local_path: '{{ local_path }}'
                  s3_data_distribution_type: '{{ s3_data_distribution_type }}'
                  s3_input_mode: '{{ s3_input_mode }}'
                  exclude_features_attribute: '{{ exclude_features_attribute }}'
            monitoring_output_config:
              kms_key_id: '{{ kms_key_id }}'
              monitoring_outputs:
                - s3_output:
                    local_path: '{{ local_path }}'
                    s3_upload_mode: '{{ s3_upload_mode }}'
                    s3_uri: '{{ s3_uri }}'
            monitoring_resources:
              cluster_config:
                instance_count: '{{ instance_count }}'
                instance_type: '{{ instance_type }}'
                volume_kms_key_id: '{{ volume_kms_key_id }}'
                volume_size_in_gb: '{{ volume_size_in_gb }}'
            network_config:
              enable_inter_container_traffic_encryption: '{{ enable_inter_container_traffic_encryption }}'
              enable_network_isolation: '{{ enable_network_isolation }}'
              vpc_config:
                security_group_ids:
                  - '{{ security_group_ids[0] }}'
                subnets:
                  - '{{ subnets[0] }}'
            role_arn: '{{ role_arn }}'
            stopping_condition:
              max_runtime_in_seconds: '{{ max_runtime_in_seconds }}'
          monitoring_job_definition_name: '{{ monitoring_job_definition_name }}'
          monitoring_type: '{{ monitoring_type }}'
          schedule_config:
            schedule_expression: '{{ schedule_expression }}'
            data_analysis_start_time: '{{ data_analysis_start_time }}'
            data_analysis_end_time: null
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: endpoint_name
        value: null
      - name: failure_reason
        value: '{{ failure_reason }}'
      - name: last_monitoring_execution_summary
        value:
          creation_time: '{{ creation_time }}'
          endpoint_name: null
          failure_reason: '{{ failure_reason }}'
          last_modified_time: '{{ last_modified_time }}'
          monitoring_execution_status: '{{ monitoring_execution_status }}'
          monitoring_schedule_name: null
          processing_job_arn: '{{ processing_job_arn }}'
          scheduled_time: '{{ scheduled_time }}'
      - name: monitoring_schedule_status
        value: '{{ monitoring_schedule_status }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>monitoring_schedule</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.sagemaker.monitoring_schedules
SET PatchDocument = string('{{ {
    "MonitoringScheduleConfig": monitoring_schedule_config,
    "Tags": tags,
    "EndpointName": endpoint_name,
    "FailureReason": failure_reason,
    "LastMonitoringExecutionSummary": last_monitoring_execution_summary,
    "MonitoringScheduleStatus": monitoring_schedule_status
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ monitoring_schedule_arn }}'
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
DELETE FROM awscc.sagemaker.monitoring_schedules
WHERE
  Identifier = '{{ monitoring_schedule_arn }}' AND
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

To operate on the <code>monitoring_schedules</code> resource, the following permissions are required:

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
sagemaker:CreateMonitoringSchedule,
sagemaker:DescribeMonitoringSchedule,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
sagemaker:DeleteMonitoringSchedule,
sagemaker:DescribeMonitoringSchedule
```

</TabItem>
<TabItem value="list">

```json
sagemaker:ListMonitoringSchedule
```

</TabItem>
<TabItem value="read">

```json
sagemaker:DescribeMonitoringSchedule
```

</TabItem>
<TabItem value="update">

```json
sagemaker:UpdateMonitoringSchedule,
sagemaker:DescribeMonitoringSchedule
```

</TabItem>
</Tabs>