---
title: processing_jobs
hide_title: false
hide_table_of_contents: false
keywords:
  - processing_jobs
  - sagemaker
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the processing_jobs resource in the awscc sagemaker service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>processing_job</code> resource or lists <code>processing_jobs</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>processing_jobs</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::SageMaker::ProcessingJob</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.sagemaker.processing_jobs" /></td></tr>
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
    "name": "app_specification",
    "type": "object",
    "description": "Configures the processing job to run a specified Docker container image.",
    "children": [
      {
        "name": "container_arguments",
        "type": "array",
        "description": "The arguments for a container used to run a processing job."
      },
      {
        "name": "container_entrypoint",
        "type": "array",
        "description": "The entrypoint for a container used to run a processing job."
      },
      {
        "name": "image_uri",
        "type": "string",
        "description": "The container image to be run by the processing job."
      }
    ]
  },
  {
    "name": "environment",
    "type": "object",
    "description": "Sets the environment variables in the Docker container"
  },
  {
    "name": "experiment_config",
    "type": "object",
    "description": "Associates a SageMaker job as a trial component with an experiment and trial.",
    "children": [
      {
        "name": "experiment_name",
        "type": "string",
        "description": "The name of an existing experiment to associate with the trial component."
      },
      {
        "name": "trial_name",
        "type": "string",
        "description": "The name of an existing trial to associate the trial component with. If not specified, a new trial is created."
      },
      {
        "name": "trial_component_display_name",
        "type": "string",
        "description": "The display name for the trial component. If this key isn't specified, the display name is the trial component name."
      },
      {
        "name": "run_name",
        "type": "string",
        "description": "The name of the experiment run to associate with the trial component."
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
        "description": "Specifies an Amazon Virtual Private Cloud (VPC) that your SageMaker jobs, hosted models, and compute resources have access to. You can control access to and from your resources by configuring a VPC. For more information, see https://docs.aws.amazon.com/sagemaker/latest/dg/infrastructure-give-access.html",
        "children": [
          {
            "name": "security_group_ids",
            "type": "array",
            "description": "The VPC security group IDs, in the form 'sg-xxxxxxxx'. Specify the security groups for the VPC that is specified in the 'Subnets' field."
          },
          {
            "name": "subnets",
            "type": "array",
            "description": "The ID of the subnets in the VPC to which you want to connect your training job or model. For information about the availability of specific instance types, see https://docs.aws.amazon.com/sagemaker/latest/dg/regions-quotas.html"
          }
        ]
      }
    ]
  },
  {
    "name": "processing_inputs",
    "type": "array",
    "description": "An array of inputs configuring the data to download into the processing container.",
    "children": [
      {
        "name": "s3_input",
        "type": "object",
        "description": "Configuration for downloading input data from Amazon S3 into the processing container.",
        "children": [
          {
            "name": "local_path",
            "type": "string",
            "description": "The local path in your container where you want Amazon SageMaker to write input data to. <code>LocalPath</code> is an absolute path to the input data and must begin with <code>/opt/ml/processing/</code>. LocalPath is a required parameter when <code>AppManaged</code> is <code>False</code> (default)."
          },
          {
            "name": "s3_compression_type",
            "type": "string",
            "description": "Whether to GZIP-decompress the data in Amazon S3 as it is streamed into the processing container. <code>Gzip</code> can only be used when <code>Pipe</code> mode is specified as the <code>S3InputMode</code>. In <code>Pipe</code> mode, Amazon SageMaker streams input data from the source directly to your container without using the EBS volume."
          },
          {
            "name": "s3_data_distribution_type",
            "type": "string",
            "description": "Whether to distribute the data from Amazon S3 to all processing instances with <code>FullyReplicated</code>, or whether the data from Amazon S3 is shared by Amazon S3 key, downloading one shard of data to each processing instance."
          },
          {
            "name": "s3_data_type",
            "type": "string",
            "description": "Whether you use an S3Prefix or a ManifestFile for the data type. If you choose S3Prefix, S3Uri identifies a key name prefix. Amazon SageMaker uses all objects with the specified key name prefix for the processing job. If you choose ManifestFile, S3Uri identifies an object that is a manifest file containing a list of object keys that you want Amazon SageMaker to use for the processing job."
          },
          {
            "name": "s3_input_mode",
            "type": "string",
            "description": "Whether to use File or Pipe input mode. In File mode, Amazon SageMaker copies the data from the input source onto the local ML storage volume before starting your processing container. This is the most commonly used input mode. In Pipe mode, Amazon SageMaker streams input data from the source directly to your processing container into named pipes without using the ML storage volume."
          },
          {
            "name": "s3_uri",
            "type": "string",
            "description": "The URI of the Amazon S3 prefix Amazon SageMaker downloads data required to run a processing job."
          }
        ]
      },
      {
        "name": "dataset_definition",
        "type": "object",
        "description": "Configuration for Dataset Definition inputs. The Dataset Definition input must specify exactly one of either <code>AthenaDatasetDefinition</code> or <code>RedshiftDatasetDefinition</code> types.",
        "children": [
          {
            "name": "athena_dataset_definition",
            "type": "object",
            "description": "Configuration for Athena Dataset Definition input.",
            "children": [
              {
                "name": "catalog",
                "type": "string",
                "description": "The name of the data catalog used in Athena query execution."
              },
              {
                "name": "database",
                "type": "string",
                "description": "The name of the database used in the Athena query execution."
              },
              {
                "name": "output_s3_uri",
                "type": "string",
                "description": "The location in Amazon S3 where Athena query results are stored."
              },
              {
                "name": "query_string",
                "type": "string",
                "description": "The SQL query statements, to be executed."
              },
              {
                "name": "work_group",
                "type": "string",
                "description": "The name of the workgroup in which the Athena query is being started."
              },
              {
                "name": "output_format",
                "type": "string",
                "description": "The data storage format for Athena query results."
              },
              {
                "name": "kms_key_id",
                "type": "string",
                "description": "The AWS Key Management Service (AWS KMS) key that Amazon SageMaker uses to encrypt data generated from an Athena query execution."
              },
              {
                "name": "output_compression",
                "type": "string",
                "description": "The compression used for Athena query results."
              }
            ]
          },
          {
            "name": "redshift_dataset_definition",
            "type": "object",
            "description": "Configuration for Redshift Dataset Definition input.",
            "children": [
              {
                "name": "database",
                "type": "string",
                "description": "The name of the Redshift database used in Redshift query execution."
              },
              {
                "name": "db_user",
                "type": "string",
                "description": "The database user name used in Redshift query execution."
              },
              {
                "name": "query_string",
                "type": "string",
                "description": "The SQL query statements to be executed."
              },
              {
                "name": "cluster_id",
                "type": "string",
                "description": "The Redshift cluster Identifier."
              },
              {
                "name": "cluster_role_arn",
                "type": "string",
                "description": "The IAM role attached to your Redshift cluster that Amazon SageMaker uses to generate datasets."
              },
              {
                "name": "output_s3_uri",
                "type": "string",
                "description": "The location in Amazon S3 where the Redshift query results are stored."
              },
              {
                "name": "output_format",
                "type": "string",
                "description": "The data storage format for Redshift query results."
              },
              {
                "name": "kms_key_id",
                "type": "string",
                "description": "The AWS Key Management Service (AWS KMS) key that Amazon SageMaker uses to encrypt data from a Redshift execution."
              },
              {
                "name": "output_compression",
                "type": "string",
                "description": "The compression used for Redshift query results."
              }
            ]
          },
          {
            "name": "data_distribution_type",
            "type": "string",
            "description": "Whether the generated dataset is FullyReplicated or ShardedByS3Key (default)."
          },
          {
            "name": "input_mode",
            "type": "string",
            "description": "Whether to use File or Pipe input mode. In File (default) mode, Amazon SageMaker copies the data from the input source onto the local Amazon Elastic Block Store (Amazon EBS) volumes before starting your training algorithm. This is the most commonly used input mode. In Pipe mode, Amazon SageMaker streams input data from the source directly to your algorithm without using the EBS volume."
          },
          {
            "name": "local_path",
            "type": "string",
            "description": "The local path where you want Amazon SageMaker to download the Dataset Definition inputs to run a processing job. LocalPath is an absolute path to the input data. This is a required parameter when AppManaged is False (default)."
          }
        ]
      },
      {
        "name": "input_name",
        "type": "string",
        "description": "The name for the processing job input."
      },
      {
        "name": "app_managed",
        "type": "boolean",
        "description": "When True, input operations such as data download are managed natively by the processing job application. When False (default), input operations are managed by Amazon SageMaker."
      }
    ]
  },
  {
    "name": "processing_job_name",
    "type": "string",
    "description": "The name of the processing job. The name must be unique within an AWS Region in the AWS account."
  },
  {
    "name": "processing_output_config",
    "type": "object",
    "description": "Configuration for uploading output from the processing container.",
    "children": [
      {
        "name": "kms_key_id",
        "type": "string",
        "description": "The AWS Key Management Service (AWS KMS) key that Amazon SageMaker uses to encrypt the processing job output. KmsKeyId can be an ID of a KMS key, ARN of a KMS key, or alias of a KMS key. The KmsKeyId is applied to all outputs."
      },
      {
        "name": "outputs",
        "type": "array",
        "description": "An array of outputs configuring the data to upload from the processing container.",
        "children": [
          {
            "name": "output_name",
            "type": "string",
            "description": "The name for the processing job output."
          },
          {
            "name": "app_managed",
            "type": "boolean",
            "description": "When True, output operations such as data upload are managed natively by the processing job application. When False (default), output operations are managed by Amazon SageMaker."
          },
          {
            "name": "s3_output",
            "type": "object",
            "description": "Configuration for uploading output data to Amazon S3 from the processing container.",
            "children": [
              {
                "name": "local_path",
                "type": "string",
                "description": "The local path of a directory where you want Amazon SageMaker to upload its contents to Amazon S3. LocalPath is an absolute path to a directory containing output files. This directory will be created by the platform and exist when your container's entrypoint is invoked."
              },
              {
                "name": "s3_upload_mode",
                "type": "string",
                "description": "Whether to upload the results of the processing job continuously or after the job completes."
              },
              {
                "name": "s3_uri",
                "type": "string",
                "description": "A URI that identifies the Amazon S3 bucket where you want Amazon SageMaker to save the results of a processing job."
              }
            ]
          },
          {
            "name": "feature_store_output",
            "type": "object",
            "description": "Configuration for processing job outputs in Amazon SageMaker Feature Store.",
            "children": [
              {
                "name": "feature_group_name",
                "type": "string",
                "description": "The name of the Amazon SageMaker FeatureGroup to use as the destination for processing job output. Note that your processing script is responsible for putting records into your Feature Store."
              }
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "processing_resources",
    "type": "object",
    "description": "Identifies the resources, ML compute instances, and ML storage volumes to deploy for a processing job. In distributed training, you specify more than one instance.",
    "children": [
      {
        "name": "cluster_config",
        "type": "object",
        "description": "Configuration for the cluster used to run a processing job.",
        "children": [
          {
            "name": "instance_count",
            "type": "integer",
            "description": "The number of ML compute instances to use in the processing job. For distributed processing jobs, specify a value greater than 1. The default value is 1."
          },
          {
            "name": "instance_type",
            "type": "string",
            "description": "The ML compute instance type for the processing job."
          },
          {
            "name": "volume_size_in_gb",
            "type": "integer",
            "description": "The size of the ML storage volume in gigabytes that you want to provision. You must specify sufficient ML storage for your scenario."
          },
          {
            "name": "volume_kms_key_id",
            "type": "string",
            "description": "The AWS Key Management Service (AWS KMS) key that Amazon SageMaker uses to encrypt data on the storage volume attached to the ML compute instance(s) that run the processing job."
          }
        ]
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
    "description": "Configures conditions under which the processing job should be stopped, such as how long the processing job has been running. After the condition is met, the processing job is stopped.",
    "children": [
      {
        "name": "max_runtime_in_seconds",
        "type": "integer",
        "description": "Specifies the maximum runtime in seconds."
      }
    ]
  },
  {
    "name": "tags",
    "type": "array",
    "description": "(Optional) An array of key-value pairs. For more information, see Using Cost Allocation Tags(https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html#allocation-whatURL) in the AWS Billing and Cost Management User Guide.",
    "children": [
      {
        "name": "value",
        "type": "string",
        "description": "The tag value."
      },
      {
        "name": "key",
        "type": "string",
        "description": "The tag key. Tag keys must be unique per resource."
      }
    ]
  },
  {
    "name": "processing_job_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the processing job."
  },
  {
    "name": "auto_ml_job_arn",
    "type": "string",
    "description": "The ARN of an AutoML job associated with this processing job."
  },
  {
    "name": "exit_message",
    "type": "string",
    "description": "An optional string, up to one KB in size, that contains metadata from the processing container when the processing job exits."
  },
  {
    "name": "failure_reason",
    "type": "string",
    "description": "A string, up to one KB in size, that contains the reason a processing job failed, if it failed."
  },
  {
    "name": "monitoring_schedule_arn",
    "type": "string",
    "description": "The ARN of a monitoring schedule for an endpoint associated with this processing job."
  },
  {
    "name": "training_job_arn",
    "type": "string",
    "description": "The ARN of a training job associated with this processing job"
  },
  {
    "name": "processing_job_status",
    "type": "string",
    "description": "Provides the status of a processing job."
  },
  {
    "name": "creation_time",
    "type": "string",
    "description": "The time at which the processing job was created."
  },
  {
    "name": "last_modified_time",
    "type": "string",
    "description": "The time at which the processing job was last modified."
  },
  {
    "name": "processing_start_time",
    "type": "string",
    "description": "The time at which the processing job started."
  },
  {
    "name": "processing_end_time",
    "type": "string",
    "description": "The time at which the processing job completed."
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
    "name": "processing_job_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the processing job."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-sagemaker-processingjob.html"><code>AWS::SageMaker::ProcessingJob</code></a>.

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
    <td><code>processing_jobs</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="AppSpecification, ProcessingResources, RoleArn, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>processing_jobs</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>processing_jobs_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>processing_jobs</code></td>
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

Gets all properties from an individual <code>processing_job</code>.
```sql
SELECT
  region,
  app_specification,
  environment,
  experiment_config,
  network_config,
  processing_inputs,
  processing_job_name,
  processing_output_config,
  processing_resources,
  role_arn,
  stopping_condition,
  tags,
  processing_job_arn,
  auto_ml_job_arn,
  exit_message,
  failure_reason,
  monitoring_schedule_arn,
  training_job_arn,
  processing_job_status,
  creation_time,
  last_modified_time,
  processing_start_time,
  processing_end_time
FROM awscc.sagemaker.processing_jobs
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ processing_job_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>processing_jobs</code> in a region.
```sql
SELECT
  region,
  processing_job_arn
FROM awscc.sagemaker.processing_jobs_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>processing_job</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.sagemaker.processing_jobs (
  AppSpecification,
  ProcessingResources,
  RoleArn,
  region
)
SELECT
  '{{ app_specification }}',
  '{{ processing_resources }}',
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
INSERT INTO awscc.sagemaker.processing_jobs (
  AppSpecification,
  Environment,
  ExperimentConfig,
  NetworkConfig,
  ProcessingInputs,
  ProcessingJobName,
  ProcessingOutputConfig,
  ProcessingResources,
  RoleArn,
  StoppingCondition,
  Tags,
  region
)
SELECT
  '{{ app_specification }}',
  '{{ environment }}',
  '{{ experiment_config }}',
  '{{ network_config }}',
  '{{ processing_inputs }}',
  '{{ processing_job_name }}',
  '{{ processing_output_config }}',
  '{{ processing_resources }}',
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
  - name: processing_job
    props:
      - name: app_specification
        value:
          container_arguments:
            - '{{ container_arguments[0] }}'
          container_entrypoint:
            - '{{ container_entrypoint[0] }}'
          image_uri: '{{ image_uri }}'
      - name: environment
        value: {}
      - name: experiment_config
        value:
          experiment_name: '{{ experiment_name }}'
          trial_name: '{{ trial_name }}'
          trial_component_display_name: '{{ trial_component_display_name }}'
          run_name: '{{ run_name }}'
      - name: network_config
        value:
          enable_inter_container_traffic_encryption: '{{ enable_inter_container_traffic_encryption }}'
          enable_network_isolation: '{{ enable_network_isolation }}'
          vpc_config:
            security_group_ids:
              - '{{ security_group_ids[0] }}'
            subnets:
              - '{{ subnets[0] }}'
      - name: processing_inputs
        value:
          - s3_input:
              local_path: '{{ local_path }}'
              s3_compression_type: '{{ s3_compression_type }}'
              s3_data_distribution_type: '{{ s3_data_distribution_type }}'
              s3_data_type: '{{ s3_data_type }}'
              s3_input_mode: '{{ s3_input_mode }}'
              s3_uri: '{{ s3_uri }}'
            dataset_definition:
              athena_dataset_definition:
                catalog: '{{ catalog }}'
                database: '{{ database }}'
                output_s3_uri: '{{ output_s3_uri }}'
                query_string: '{{ query_string }}'
                work_group: '{{ work_group }}'
                output_format: '{{ output_format }}'
                kms_key_id: '{{ kms_key_id }}'
                output_compression: '{{ output_compression }}'
              redshift_dataset_definition:
                database: '{{ database }}'
                db_user: '{{ db_user }}'
                query_string: '{{ query_string }}'
                cluster_id: '{{ cluster_id }}'
                cluster_role_arn: '{{ cluster_role_arn }}'
                output_s3_uri: '{{ output_s3_uri }}'
                output_format: '{{ output_format }}'
                kms_key_id: '{{ kms_key_id }}'
                output_compression: '{{ output_compression }}'
              data_distribution_type: '{{ data_distribution_type }}'
              input_mode: '{{ input_mode }}'
              local_path: '{{ local_path }}'
            input_name: '{{ input_name }}'
            app_managed: '{{ app_managed }}'
      - name: processing_job_name
        value: '{{ processing_job_name }}'
      - name: processing_output_config
        value:
          kms_key_id: '{{ kms_key_id }}'
          outputs:
            - output_name: '{{ output_name }}'
              app_managed: '{{ app_managed }}'
              s3_output:
                local_path: '{{ local_path }}'
                s3_upload_mode: '{{ s3_upload_mode }}'
                s3_uri: '{{ s3_uri }}'
              feature_store_output:
                feature_group_name: '{{ feature_group_name }}'
      - name: processing_resources
        value:
          cluster_config:
            instance_count: '{{ instance_count }}'
            instance_type: '{{ instance_type }}'
            volume_size_in_gb: '{{ volume_size_in_gb }}'
            volume_kms_key_id: '{{ volume_kms_key_id }}'
      - name: role_arn
        value: '{{ role_arn }}'
      - name: stopping_condition
        value:
          max_runtime_in_seconds: '{{ max_runtime_in_seconds }}'
      - name: tags
        value:
          - value: '{{ value }}'
            key: '{{ key }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.sagemaker.processing_jobs
WHERE
  Identifier = '{{ processing_job_arn }}' AND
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

To operate on the <code>processing_jobs</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
ec2:CreateNetworkInterface,
ec2:CreateNetworkInterfacePermission,
ec2:DeleteNetworkInterface,
ec2:DeleteNetworkInterfacePermission,
ec2:DescribeNetworkInterfaces,
ec2:DescribeVpcs,
ec2:DescribeDhcpOptions,
ec2:DescribeSubnets,
ec2:DescribeSecurityGroups,
kms:CreateGrant,
kms:Decrypt,
kms:DescribeKey,
sagemaker:CreateProcessingJob,
sagemaker:DescribeProcessingJob,
sagemaker:AddTags,
sagemaker:ListTags,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
sagemaker:DescribeProcessingJob,
sagemaker:ListTags
```

</TabItem>
<TabItem value="delete">

```json
ec2:DeleteNetworkInterface,
ec2:DeleteNetworkInterfacePermission,
ec2:DescribeNetworkInterfaces,
ec2:DescribeVpcs,
ec2:DescribeSubnets,
ec2:DescribeSecurityGroups,
sagemaker:StopProcessingJob,
sagemaker:DescribeProcessingJob,
sagemaker:ListTags,
sagemaker:DeleteTags
```

</TabItem>
<TabItem value="list">

```json
sagemaker:ListProcessingJobs,
sagemaker:DescribeProcessingJob,
sagemaker:ListTags
```

</TabItem>
</Tabs>