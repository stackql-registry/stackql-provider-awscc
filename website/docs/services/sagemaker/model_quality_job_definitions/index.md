---
title: model_quality_job_definitions
hide_title: false
hide_table_of_contents: false
keywords:
  - model_quality_job_definitions
  - sagemaker
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the model_quality_job_definitions resource in the awscc sagemaker service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>model_quality_job_definition</code> resource or lists <code>model_quality_job_definitions</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>model_quality_job_definitions</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::SageMaker::ModelQualityJobDefinition</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.sagemaker.model_quality_job_definitions" /></td></tr>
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
    "name": "job_definition_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of job definition."
  },
  {
    "name": "job_definition_name",
    "type": "string",
    "description": "The name of the job definition."
  },
  {
    "name": "model_quality_baseline_config",
    "type": "object",
    "description": "Baseline configuration used to validate that the data conforms to the specified constraints and statistics.",
    "children": [
      {
        "name": "baselining_job_name",
        "type": "string",
        "description": "The name of a processing job"
      },
      {
        "name": "constraints_resource",
        "type": "object",
        "description": "The baseline constraints resource for a monitoring job.",
        "children": [
          {
            "name": "s3_uri",
            "type": "string",
            "description": "The Amazon S3 URI for baseline constraint file in Amazon S3 that the current monitoring job should validated against."
          }
        ]
      }
    ]
  },
  {
    "name": "model_quality_app_specification",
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
      },
      {
        "name": "environment",
        "type": "object",
        "description": "Sets the environment variables in the Docker container"
      },
      {
        "name": "problem_type",
        "type": "string",
        "description": "The status of the monitoring job."
      }
    ]
  },
  {
    "name": "model_quality_job_input",
    "type": "object",
    "description": "The inputs for a monitoring job.",
    "children": [
      {
        "name": "endpoint_input",
        "type": "object",
        "description": "The endpoint for a monitoring job.",
        "children": [
          {
            "name": "endpoint_name",
            "type": "string",
            "description": "The name of the endpoint used to run the monitoring job."
          },
          {
            "name": "local_path",
            "type": "string",
            "description": "Path to the filesystem where the endpoint data is available to the container."
          },
          {
            "name": "s3_data_distribution_type",
            "type": "string",
            "description": "Whether input data distributed in Amazon S3 is fully replicated or sharded by an S3 key. Defauts to FullyReplicated"
          },
          {
            "name": "s3_input_mode",
            "type": "string",
            "description": "Whether the Pipe or File is used as the input mode for transfering data for the monitoring job. Pipe mode is recommended for large datasets. File mode is useful for small files that fit in memory. Defaults to File."
          },
          {
            "name": "start_time_offset",
            "type": "string",
            "description": "Monitoring start time offset, e.g. -PT1H"
          },
          {
            "name": "inference_attribute",
            "type": "string",
            "description": "Index or JSONpath to locate predicted label(s)"
          },
          {
            "name": "probability_attribute",
            "type": "string",
            "description": "Index or JSONpath to locate probabilities"
          },
          {
            "name": "probability_threshold_attribute",
            "type": "number",
            "description": ""
          }
        ]
      },
      {
        "name": "batch_transform_input",
        "type": "object",
        "description": "The batch transform input for a monitoring job.",
        "children": [
          {
            "name": "data_captured_destination_s3_uri",
            "type": "string",
            "description": "A URI that identifies the Amazon S3 storage location where Batch Transform Job captures data."
          },
          {
            "name": "dataset_format",
            "type": "object",
            "description": "The dataset format of the data to monitor",
            "children": [
              {
                "name": "csv",
                "type": "object",
                "description": "The CSV format"
              },
              {
                "name": "json",
                "type": "object",
                "description": "The Json format"
              },
              {
                "name": "parquet",
                "type": "boolean",
                "description": "A flag indicating if the dataset format is Parquet"
              }
            ]
          },
          {
            "name": "local_path",
            "type": "string",
            "description": "Path to the filesystem where the endpoint data is available to the container."
          },
          {
            "name": "s3_data_distribution_type",
            "type": "string",
            "description": "Whether input data distributed in Amazon S3 is fully replicated or sharded by an S3 key. Defauts to FullyReplicated"
          },
          {
            "name": "s3_input_mode",
            "type": "string",
            "description": "Whether the Pipe or File is used as the input mode for transfering data for the monitoring job. Pipe mode is recommended for large datasets. File mode is useful for small files that fit in memory. Defaults to File."
          },
          {
            "name": "start_time_offset",
            "type": "string",
            "description": "Monitoring start time offset, e.g. -PT1H"
          },
          {
            "name": "inference_attribute",
            "type": "string",
            "description": "Index or JSONpath to locate predicted label(s)"
          },
          {
            "name": "probability_attribute",
            "type": "string",
            "description": "Index or JSONpath to locate probabilities"
          },
          {
            "name": "probability_threshold_attribute",
            "type": "number",
            "description": ""
          }
        ]
      },
      {
        "name": "ground_truth_s3_input",
        "type": "object",
        "description": "Ground truth input provided in S3",
        "children": [
          {
            "name": "s3_uri",
            "type": "string",
            "description": "A URI that identifies the Amazon S3 storage location where Amazon SageMaker saves the results of a monitoring job."
          }
        ]
      }
    ]
  },
  {
    "name": "model_quality_job_output_config",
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
        "description": "Monitoring outputs for monitoring jobs. This is where the output of the periodic monitoring jobs is uploaded.",
        "children": [
          {
            "name": "s3_output",
            "type": "object",
            "description": "Information about where and how to store the results of a monitoring job.",
            "children": [
              {
                "name": "local_path",
                "type": "string",
                "description": "The local path to the Amazon S3 storage location where Amazon SageMaker saves the results of a monitoring job. LocalPath is an absolute path for the output data."
              },
              {
                "name": "s3_upload_mode",
                "type": "string",
                "description": "Whether to upload the results of the monitoring job continuously or after the job completes."
              },
              {
                "name": "s3_uri",
                "type": "string",
                "description": "A URI that identifies the Amazon S3 storage location where Amazon SageMaker saves the results of a monitoring job."
              }
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "job_resources",
    "type": "object",
    "description": "Identifies the resources to deploy for a monitoring job.",
    "children": [
      {
        "name": "cluster_config",
        "type": "object",
        "description": "Configuration for the cluster used to run model monitoring jobs.",
        "children": [
          {
            "name": "instance_count",
            "type": "integer",
            "description": "The number of ML compute instances to use in the model monitoring job. For distributed processing jobs, specify a value greater than 1. The default value is 1."
          },
          {
            "name": "instance_type",
            "type": "string",
            "description": "The ML compute instance type for the processing job."
          },
          {
            "name": "volume_kms_key_id",
            "type": "string",
            "description": "The AWS Key Management Service (AWS KMS) key that Amazon SageMaker uses to encrypt data on the storage volume attached to the ML compute instance(s) that run the model monitoring job."
          },
          {
            "name": "volume_size_in_gb",
            "type": "integer",
            "description": "The size of the ML storage volume, in gigabytes, that you want to provision. You must specify sufficient ML storage for your scenario."
          }
        ]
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
        "description": "Specifies a VPC that your training jobs and hosted models have access to. Control access to and from your training and model containers by configuring the VPC.",
        "children": [
          {
            "name": "security_group_ids",
            "type": "array",
            "description": "The VPC security group IDs, in the form sg-xxxxxxxx. Specify the security groups for the VPC that is specified in the Subnets field."
          },
          {
            "name": "subnets",
            "type": "array",
            "description": "The ID of the subnets in the VPC to which you want to connect to your monitoring jobs."
          }
        ]
      }
    ]
  },
  {
    "name": "endpoint_name",
    "type": "string",
    "description": "The name of the endpoint used to run the monitoring job."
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
    "description": "The time at which the job definition was created."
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
    "name": "job_definition_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of job definition."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-sagemaker-modelqualityjobdefinition.html"><code>AWS::SageMaker::ModelQualityJobDefinition</code></a>.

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
    <td><code>model_quality_job_definitions</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="ModelQualityAppSpecification, ModelQualityJobInput, ModelQualityJobOutputConfig, JobResources, RoleArn, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>model_quality_job_definitions</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>model_quality_job_definitions_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>model_quality_job_definitions</code></td>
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

Gets all properties from an individual <code>model_quality_job_definition</code>.
```sql
SELECT
  region,
  job_definition_arn,
  job_definition_name,
  model_quality_baseline_config,
  model_quality_app_specification,
  model_quality_job_input,
  model_quality_job_output_config,
  job_resources,
  network_config,
  endpoint_name,
  role_arn,
  stopping_condition,
  tags,
  creation_time
FROM awscc.sagemaker.model_quality_job_definitions
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ job_definition_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>model_quality_job_definitions</code> in a region.
```sql
SELECT
  region,
  job_definition_arn
FROM awscc.sagemaker.model_quality_job_definitions_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>model_quality_job_definition</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.sagemaker.model_quality_job_definitions (
  ModelQualityAppSpecification,
  ModelQualityJobInput,
  ModelQualityJobOutputConfig,
  JobResources,
  RoleArn,
  region
)
SELECT
  '{{ model_quality_app_specification }}',
  '{{ model_quality_job_input }}',
  '{{ model_quality_job_output_config }}',
  '{{ job_resources }}',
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
INSERT INTO awscc.sagemaker.model_quality_job_definitions (
  JobDefinitionName,
  ModelQualityBaselineConfig,
  ModelQualityAppSpecification,
  ModelQualityJobInput,
  ModelQualityJobOutputConfig,
  JobResources,
  NetworkConfig,
  EndpointName,
  RoleArn,
  StoppingCondition,
  Tags,
  region
)
SELECT
  '{{ job_definition_name }}',
  '{{ model_quality_baseline_config }}',
  '{{ model_quality_app_specification }}',
  '{{ model_quality_job_input }}',
  '{{ model_quality_job_output_config }}',
  '{{ job_resources }}',
  '{{ network_config }}',
  '{{ endpoint_name }}',
  '{{ role_arn }}',
  '{{ stopping_condition }}',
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
  - name: model_quality_job_definition
    props:
      - name: job_definition_name
        value: '{{ job_definition_name }}'
      - name: model_quality_baseline_config
        value:
          baselining_job_name: '{{ baselining_job_name }}'
          constraints_resource:
            s3_uri: '{{ s3_uri }}'
      - name: model_quality_app_specification
        value:
          container_arguments:
            - '{{ container_arguments[0] }}'
          container_entrypoint:
            - '{{ container_entrypoint[0] }}'
          image_uri: '{{ image_uri }}'
          post_analytics_processor_source_uri: null
          record_preprocessor_source_uri: null
          environment: {}
          problem_type: '{{ problem_type }}'
      - name: model_quality_job_input
        value:
          endpoint_input:
            endpoint_name: '{{ endpoint_name }}'
            local_path: '{{ local_path }}'
            s3_data_distribution_type: '{{ s3_data_distribution_type }}'
            s3_input_mode: '{{ s3_input_mode }}'
            start_time_offset: '{{ start_time_offset }}'
            end_time_offset: null
            inference_attribute: '{{ inference_attribute }}'
            probability_attribute: '{{ probability_attribute }}'
            probability_threshold_attribute: null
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
            start_time_offset: null
            end_time_offset: null
            inference_attribute: '{{ inference_attribute }}'
            probability_attribute: '{{ probability_attribute }}'
            probability_threshold_attribute: null
          ground_truth_s3_input:
            s3_uri: '{{ s3_uri }}'
      - name: model_quality_job_output_config
        value:
          kms_key_id: '{{ kms_key_id }}'
          monitoring_outputs:
            - s3_output:
                local_path: '{{ local_path }}'
                s3_upload_mode: '{{ s3_upload_mode }}'
                s3_uri: '{{ s3_uri }}'
      - name: job_resources
        value:
          cluster_config:
            instance_count: '{{ instance_count }}'
            instance_type: '{{ instance_type }}'
            volume_kms_key_id: '{{ volume_kms_key_id }}'
            volume_size_in_gb: '{{ volume_size_in_gb }}'
      - name: network_config
        value:
          enable_inter_container_traffic_encryption: '{{ enable_inter_container_traffic_encryption }}'
          enable_network_isolation: '{{ enable_network_isolation }}'
          vpc_config:
            security_group_ids:
              - '{{ security_group_ids[0] }}'
            subnets:
              - '{{ subnets[0] }}'
      - name: endpoint_name
        value: null
      - name: role_arn
        value: '{{ role_arn }}'
      - name: stopping_condition
        value:
          max_runtime_in_seconds: '{{ max_runtime_in_seconds }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.sagemaker.model_quality_job_definitions
WHERE
  Identifier = '{{ job_definition_arn }}' AND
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

To operate on the <code>model_quality_job_definitions</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Delete', value: 'delete', },
      { label: 'Read', value: 'read', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
sagemaker:CreateModelQualityJobDefinition,
sagemaker:DescribeModelQualityJobDefinition,
sagemaker:AddTags,
sagemaker:ListTags,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
sagemaker:DeleteModelQualityJobDefinition
```

</TabItem>
<TabItem value="read">

```json
sagemaker:DescribeModelQualityJobDefinition,
sagemaker:ListTags
```

</TabItem>
<TabItem value="list">

```json
sagemaker:ListModelQualityJobDefinitions,
sagemaker:ListTags
```

</TabItem>
</Tabs>