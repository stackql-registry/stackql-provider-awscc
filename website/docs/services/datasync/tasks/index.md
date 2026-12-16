---
title: tasks
hide_title: false
hide_table_of_contents: false
keywords:
  - tasks
  - datasync
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the tasks resource in the awscc datasync service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>task</code> resource or lists <code>tasks</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>tasks</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource schema for AWS::DataSync::Task.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.datasync.tasks" /></td></tr>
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
    "name": "excludes",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "filter_type",
        "type": "string",
        "description": "The type of filter rule to apply. AWS DataSync only supports the SIMPLE_PATTERN rule type."
      },
      {
        "name": "value",
        "type": "string",
        "description": "A single filter string that consists of the patterns to include or exclude. The patterns are delimited by \"|\"."
      }
    ]
  },
  {
    "name": "includes",
    "type": "array",
    "description": ""
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key for an AWS resource tag."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for an AWS resource tag."
      }
    ]
  },
  {
    "name": "cloud_watch_log_group_arn",
    "type": "string",
    "description": "The ARN of the Amazon CloudWatch log group that is used to monitor and log events in the task."
  },
  {
    "name": "destination_location_arn",
    "type": "string",
    "description": "The ARN of an AWS storage resource's location."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of a task. This value is a text reference that is used to identify the task in the console."
  },
  {
    "name": "options",
    "type": "object",
    "description": "Represents the options that are available to control the behavior of a StartTaskExecution operation.",
    "children": [
      {
        "name": "atime",
        "type": "string",
        "description": "A file metadata value that shows the last time a file was accessed (that is, when the file was read or written to)."
      },
      {
        "name": "bytes_per_second",
        "type": "integer",
        "description": "A value that limits the bandwidth used by AWS DataSync."
      },
      {
        "name": "gid",
        "type": "string",
        "description": "The group ID (GID) of the file's owners."
      },
      {
        "name": "log_level",
        "type": "string",
        "description": "A value that determines the types of logs that DataSync publishes to a log stream in the Amazon CloudWatch log group that you provide."
      },
      {
        "name": "mtime",
        "type": "string",
        "description": "A value that indicates the last time that a file was modified (that is, a file was written to) before the PREPARING phase."
      },
      {
        "name": "overwrite_mode",
        "type": "string",
        "description": "A value that determines whether files at the destination should be overwritten or preserved when copying files."
      },
      {
        "name": "posix_permissions",
        "type": "string",
        "description": "A value that determines which users or groups can access a file for a specific purpose such as reading, writing, or execution of the file."
      },
      {
        "name": "preserve_deleted_files",
        "type": "string",
        "description": "A value that specifies whether files in the destination that don't exist in the source file system should be preserved."
      },
      {
        "name": "preserve_devices",
        "type": "string",
        "description": "A value that determines whether AWS DataSync should preserve the metadata of block and character devices in the source file system, and recreate the files with that device name and metadata on the destination."
      },
      {
        "name": "security_descriptor_copy_flags",
        "type": "string",
        "description": "A value that determines which components of the SMB security descriptor are copied during transfer."
      },
      {
        "name": "task_queueing",
        "type": "string",
        "description": "A value that determines whether tasks should be queued before executing the tasks."
      },
      {
        "name": "transfer_mode",
        "type": "string",
        "description": "A value that determines whether DataSync transfers only the data and metadata that differ between the source and the destination location, or whether DataSync transfers all the content from the source, without comparing to the destination location."
      },
      {
        "name": "uid",
        "type": "string",
        "description": "The user ID (UID) of the file's owner."
      },
      {
        "name": "verify_mode",
        "type": "string",
        "description": "A value that determines whether a data integrity verification should be performed at the end of a task execution after all data and metadata have been transferred."
      },
      {
        "name": "object_tags",
        "type": "string",
        "description": "A value that determines whether object tags should be read from the source object store and written to the destination object store."
      }
    ]
  },
  {
    "name": "task_report_config",
    "type": "object",
    "description": "Specifies how you want to configure a task report, which provides detailed information about for your Datasync transfer.",
    "children": [
      {
        "name": "destination",
        "type": "object",
        "description": "Specifies where DataSync uploads your task report.",
        "children": [
          {
            "name": "s3",
            "type": "object",
            "description": "Specifies the Amazon S3 bucket where DataSync uploads your task report.",
            "children": [
              {
                "name": "subdirectory",
                "type": "string",
                "description": "Specifies a bucket prefix for your report."
              },
              {
                "name": "bucket_access_role_arn",
                "type": "string",
                "description": "Specifies the Amazon Resource Name (ARN) of the IAM policy that allows Datasync to upload a task report to your S3 bucket."
              },
              {
                "name": "s3_bucket_arn",
                "type": "string",
                "description": "Specifies the ARN of the S3 bucket where Datasync uploads your report."
              }
            ]
          }
        ]
      },
      {
        "name": "output_type",
        "type": "string",
        "description": "Specifies the type of task report that you want."
      },
      {
        "name": "report_level",
        "type": "string",
        "description": "Specifies whether you want your task report to include only what went wrong with your transfer or a list of what succeeded and didn't."
      },
      {
        "name": "object_version_ids",
        "type": "string",
        "description": "Specifies whether your task report includes the new version of each object transferred into an S3 bucket, this only applies if you enable versioning on your bucket."
      },
      {
        "name": "overrides",
        "type": "object",
        "description": "Customizes the reporting level for aspects of your task report. For example, your report might generally only include errors, but you could specify that you want a list of successes and errors just for the files that Datasync attempted to delete in your destination location.",
        "children": [
          {
            "name": "transferred",
            "type": "object",
            "description": "Specifies the level of reporting for the files, objects, and directories that Datasync attempted to transfer.",
            "children": [
              {
                "name": "report_level",
                "type": "string",
                "description": "Specifies whether you want your task report to include only what went wrong with your transfer or a list of what succeeded and didn't."
              }
            ]
          },
          {
            "name": "verified",
            "type": "object",
            "description": "Specifies the level of reporting for the files, objects, and directories that Datasync attempted to verify at the end of your transfer. This only applies if you configure your task to verify data during and after the transfer (which Datasync does by default)",
            "children": [
              {
                "name": "report_level",
                "type": "string",
                "description": "Specifies whether you want your task report to include only what went wrong with your transfer or a list of what succeeded and didn't."
              }
            ]
          },
          {
            "name": "deleted",
            "type": "object",
            "description": "Specifies the level of reporting for the files, objects, and directories that Datasync attempted to delete in your destination location. This only applies if you configure your task to delete data in the destination that isn't in the source.",
            "children": [
              {
                "name": "report_level",
                "type": "string",
                "description": "Specifies whether you want your task report to include only what went wrong with your transfer or a list of what succeeded and didn't."
              }
            ]
          },
          {
            "name": "skipped",
            "type": "object",
            "description": "Specifies the level of reporting for the files, objects, and directories that Datasync attempted to skip during your transfer.",
            "children": [
              {
                "name": "report_level",
                "type": "string",
                "description": "Specifies whether you want your task report to include only what went wrong with your transfer or a list of what succeeded and didn't."
              }
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "manifest_config",
    "type": "object",
    "description": "Configures a manifest, which is a list of files or objects that you want DataSync to transfer.",
    "children": [
      {
        "name": "action",
        "type": "string",
        "description": "Specifies what DataSync uses the manifest for."
      },
      {
        "name": "format",
        "type": "string",
        "description": "Specifies the file format of your manifest."
      },
      {
        "name": "source",
        "type": "object",
        "description": "Specifies the manifest that you want DataSync to use and where it's hosted.",
        "children": [
          {
            "name": "s3",
            "type": "object",
            "description": "Specifies the S3 bucket where you're hosting the manifest that you want AWS DataSync to use.",
            "children": [
              {
                "name": "manifest_object_path",
                "type": "string",
                "description": "Specifies the Amazon S3 object key of your manifest."
              },
              {
                "name": "bucket_access_role_arn",
                "type": "string",
                "description": "Specifies the AWS Identity and Access Management (IAM) role that allows DataSync to access your manifest."
              },
              {
                "name": "s3_bucket_arn",
                "type": "string",
                "description": "Specifies the Amazon Resource Name (ARN) of the S3 bucket where you're hosting your manifest."
              },
              {
                "name": "manifest_object_version_id",
                "type": "string",
                "description": "Specifies the object version ID of the manifest that you want DataSync to use."
              }
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "schedule",
    "type": "object",
    "description": "Specifies the schedule you want your task to use for repeated executions.",
    "children": [
      {
        "name": "schedule_expression",
        "type": "string",
        "description": "A cron expression that specifies when AWS DataSync initiates a scheduled transfer from a source to a destination location"
      },
      {
        "name": "status",
        "type": "string",
        "description": "Specifies status of a schedule."
      }
    ]
  },
  {
    "name": "source_location_arn",
    "type": "string",
    "description": "The ARN of the source location for the task."
  },
  {
    "name": "task_arn",
    "type": "string",
    "description": "The ARN of the task."
  },
  {
    "name": "task_mode",
    "type": "string",
    "description": "Specifies the task mode for the task."
  },
  {
    "name": "status",
    "type": "string",
    "description": "The status of the task that was described."
  },
  {
    "name": "source_network_interface_arns",
    "type": "array",
    "description": "The Amazon Resource Names (ARNs) of the source ENIs (Elastic Network Interfaces) that were created for your subnet."
  },
  {
    "name": "destination_network_interface_arns",
    "type": "array",
    "description": "The Amazon Resource Names (ARNs) of the destination ENIs (Elastic Network Interfaces) that were created for your subnet."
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
    "name": "task_arn",
    "type": "string",
    "description": "The ARN of the task."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-datasync-task.html"><code>AWS::DataSync::Task</code></a>.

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
    <td><code>tasks</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="DestinationLocationArn, SourceLocationArn, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>tasks</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>tasks</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>tasks_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>tasks</code></td>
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

Gets all properties from an individual <code>task</code>.
```sql
SELECT
  region,
  excludes,
  includes,
  tags,
  cloud_watch_log_group_arn,
  destination_location_arn,
  name,
  options,
  task_report_config,
  manifest_config,
  schedule,
  source_location_arn,
  task_arn,
  task_mode,
  status,
  source_network_interface_arns,
  destination_network_interface_arns
FROM awscc.datasync.tasks
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ task_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>tasks</code> in a region.
```sql
SELECT
  region,
  task_arn
FROM awscc.datasync.tasks_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>task</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.datasync.tasks (
  DestinationLocationArn,
  SourceLocationArn,
  region
)
SELECT
  '{{ destination_location_arn }}',
  '{{ source_location_arn }}',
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
INSERT INTO awscc.datasync.tasks (
  Excludes,
  Includes,
  Tags,
  CloudWatchLogGroupArn,
  DestinationLocationArn,
  Name,
  Options,
  TaskReportConfig,
  ManifestConfig,
  Schedule,
  SourceLocationArn,
  TaskMode,
  region
)
SELECT
  '{{ excludes }}',
  '{{ includes }}',
  '{{ tags }}',
  '{{ cloud_watch_log_group_arn }}',
  '{{ destination_location_arn }}',
  '{{ name }}',
  '{{ options }}',
  '{{ task_report_config }}',
  '{{ manifest_config }}',
  '{{ schedule }}',
  '{{ source_location_arn }}',
  '{{ task_mode }}',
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
  - name: task
    props:
      - name: excludes
        value:
          - filter_type: '{{ filter_type }}'
            value: '{{ value }}'
      - name: includes
        value:
          - null
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: cloud_watch_log_group_arn
        value: '{{ cloud_watch_log_group_arn }}'
      - name: destination_location_arn
        value: '{{ destination_location_arn }}'
      - name: name
        value: '{{ name }}'
      - name: options
        value:
          atime: '{{ atime }}'
          bytes_per_second: '{{ bytes_per_second }}'
          gid: '{{ gid }}'
          log_level: '{{ log_level }}'
          mtime: '{{ mtime }}'
          overwrite_mode: '{{ overwrite_mode }}'
          posix_permissions: '{{ posix_permissions }}'
          preserve_deleted_files: '{{ preserve_deleted_files }}'
          preserve_devices: '{{ preserve_devices }}'
          security_descriptor_copy_flags: '{{ security_descriptor_copy_flags }}'
          task_queueing: '{{ task_queueing }}'
          transfer_mode: '{{ transfer_mode }}'
          uid: '{{ uid }}'
          verify_mode: '{{ verify_mode }}'
          object_tags: '{{ object_tags }}'
      - name: task_report_config
        value:
          destination:
            s3:
              subdirectory: '{{ subdirectory }}'
              bucket_access_role_arn: '{{ bucket_access_role_arn }}'
              s3_bucket_arn: '{{ s3_bucket_arn }}'
          output_type: '{{ output_type }}'
          report_level: '{{ report_level }}'
          object_version_ids: '{{ object_version_ids }}'
          overrides:
            transferred:
              report_level: '{{ report_level }}'
            verified:
              report_level: '{{ report_level }}'
            deleted:
              report_level: '{{ report_level }}'
            skipped:
              report_level: '{{ report_level }}'
      - name: manifest_config
        value:
          action: '{{ action }}'
          format: '{{ format }}'
          source:
            s3:
              manifest_object_path: '{{ manifest_object_path }}'
              bucket_access_role_arn: '{{ bucket_access_role_arn }}'
              s3_bucket_arn: '{{ s3_bucket_arn }}'
              manifest_object_version_id: '{{ manifest_object_version_id }}'
      - name: schedule
        value:
          schedule_expression: '{{ schedule_expression }}'
          status: '{{ status }}'
      - name: source_location_arn
        value: '{{ source_location_arn }}'
      - name: task_mode
        value: '{{ task_mode }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>task</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.datasync.tasks
SET PatchDocument = string('{{ {
    "Excludes": excludes,
    "Includes": includes,
    "Tags": tags,
    "CloudWatchLogGroupArn": cloud_watch_log_group_arn,
    "Name": name,
    "Options": options,
    "TaskReportConfig": task_report_config,
    "ManifestConfig": manifest_config,
    "Schedule": schedule
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ task_arn }}'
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
DELETE FROM awscc.datasync.tasks
WHERE
  Identifier = '{{ task_arn }}' AND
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

To operate on the <code>tasks</code> resource, the following permissions are required:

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
datasync:CreateTask,
datasync:DescribeTask,
datasync:ListTagsForResource,
datasync:TagResource,
s3:ListAllMyBuckets,
s3:ListBucket,
s3:GetObject,
s3:GetObjectVersion,
ec2:DescribeNetworkInterfaces,
ec2:CreateNetworkInterface,
ec2:DeleteNetworkInterface,
ec2:DescribeSecurityGroups,
ec2:DescribeSubnets,
ec2:CreateNetworkInterfacePermission,
fsx:DescribeFileSystems,
elasticfilesystem:DescribeFileSystems,
elasticfilesystem:DescribeMountTargets,
logs:DescribeLogGroups,
iam:GetRole,
iam:PassRole,
iam:AssumeRole
```

</TabItem>
<TabItem value="read">

```json
datasync:DescribeTask,
datasync:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
datasync:UpdateTask,
datasync:DescribeTask,
datasync:ListTagsForResource,
datasync:TagResource,
datasync:UntagResource,
logs:DescribeLogGroups,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
datasync:DeleteTask,
ec2:DescribeNetworkInterfaces,
ec2:DeleteNetworkInterface,
ec2:DescribeSecurityGroups,
ec2:DescribeSubnets,
fsx:DescribeFileSystems,
elasticfilesystem:DescribeFileSystems,
elasticfilesystem:DescribeMountTargets,
iam:GetRole
```

</TabItem>
<TabItem value="list">

```json
datasync:ListTasks
```

</TabItem>
</Tabs>