---
title: jobs
hide_title: false
hide_table_of_contents: false
keywords:
  - jobs
  - glue
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the jobs resource in the awscc glue service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>job</code> resource or lists <code>jobs</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>jobs</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Glue::Job</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.glue.jobs" /></td></tr>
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
    "name": "connections",
    "type": "object",
    "description": "Specifies the connections used by a job",
    "children": [
      {
        "name": "connections",
        "type": "array",
        "description": "A list of connections used by the job."
      }
    ]
  },
  {
    "name": "max_retries",
    "type": "number",
    "description": "The maximum number of times to retry this job after a JobRun fails"
  },
  {
    "name": "description",
    "type": "string",
    "description": "A description of the job."
  },
  {
    "name": "timeout",
    "type": "integer",
    "description": "The maximum time that a job run can consume resources before it is terminated and enters TIMEOUT status."
  },
  {
    "name": "allocated_capacity",
    "type": "number",
    "description": "The number of capacity units that are allocated to this job."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name you assign to the job definition"
  },
  {
    "name": "role",
    "type": "string",
    "description": "The name or Amazon Resource Name (ARN) of the IAM role associated with this job."
  },
  {
    "name": "default_arguments",
    "type": "object",
    "description": "The default arguments for this job, specified as name-value pairs."
  },
  {
    "name": "notification_property",
    "type": "object",
    "description": "Specifies configuration properties of a notification.",
    "children": [
      {
        "name": "notify_delay_after",
        "type": "integer",
        "description": "It is the number of minutes to wait before sending a job run delay notification after a job run starts"
      }
    ]
  },
  {
    "name": "worker_type",
    "type": "string",
    "description": "TThe type of predefined worker that is allocated when a job runs."
  },
  {
    "name": "execution_class",
    "type": "string",
    "description": "Indicates whether the job is run with a standard or flexible execution class."
  },
  {
    "name": "log_uri",
    "type": "string",
    "description": "This field is reserved for future use."
  },
  {
    "name": "command",
    "type": "object",
    "description": "The code that executes a job.",
    "children": [
      {
        "name": "name",
        "type": "string",
        "description": "The name of the job command"
      },
      {
        "name": "python_version",
        "type": "string",
        "description": "The Python version being used to execute a Python shell job."
      },
      {
        "name": "runtime",
        "type": "string",
        "description": "Runtime is used to specify the versions of Ray, Python and additional libraries available in your environment"
      },
      {
        "name": "script_location",
        "type": "string",
        "description": "Specifies the Amazon Simple Storage Service (Amazon S3) path to a script that executes a job"
      }
    ]
  },
  {
    "name": "glue_version",
    "type": "string",
    "description": "Glue version determines the versions of Apache Spark and Python that AWS Glue supports."
  },
  {
    "name": "execution_property",
    "type": "object",
    "description": "The maximum number of concurrent runs that are allowed for this job.",
    "children": [
      {
        "name": "max_concurrent_runs",
        "type": "number",
        "description": "The maximum number of concurrent runs allowed for the job."
      }
    ]
  },
  {
    "name": "security_configuration",
    "type": "string",
    "description": "The name of the SecurityConfiguration structure to be used with this job."
  },
  {
    "name": "number_of_workers",
    "type": "integer",
    "description": "The number of workers of a defined workerType that are allocated when a job runs."
  },
  {
    "name": "tags",
    "type": "object",
    "description": "The tags to use with this job."
  },
  {
    "name": "max_capacity",
    "type": "number",
    "description": "The number of AWS Glue data processing units (DPUs) that can be allocated when this job runs."
  },
  {
    "name": "non_overridable_arguments",
    "type": "object",
    "description": "Non-overridable arguments for this job, specified as name-value pairs."
  },
  {
    "name": "maintenance_window",
    "type": "string",
    "description": "Property description not available."
  },
  {
    "name": "job_mode",
    "type": "string",
    "description": "Property description not available."
  },
  {
    "name": "job_run_queuing_enabled",
    "type": "boolean",
    "description": "Property description not available."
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
    "name": "name",
    "type": "string",
    "description": "The name you assign to the job definition"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-glue-job.html"><code>AWS::Glue::Job</code></a>.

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
    <td><code>jobs</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Role, Command, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>jobs</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>jobs</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>jobs_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>jobs</code></td>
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

Gets all properties from an individual <code>job</code>.
```sql
SELECT
  region,
  connections,
  max_retries,
  description,
  timeout,
  allocated_capacity,
  name,
  role,
  default_arguments,
  notification_property,
  worker_type,
  execution_class,
  log_uri,
  command,
  glue_version,
  execution_property,
  security_configuration,
  number_of_workers,
  tags,
  max_capacity,
  non_overridable_arguments,
  maintenance_window,
  job_mode,
  job_run_queuing_enabled
FROM awscc.glue.jobs
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>jobs</code> in a region.
```sql
SELECT
  region,
  name
FROM awscc.glue.jobs_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>job</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.glue.jobs (
  Role,
  Command,
  region
)
SELECT
  '{{ role }}',
  '{{ command }}',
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
INSERT INTO awscc.glue.jobs (
  Connections,
  MaxRetries,
  Description,
  Timeout,
  AllocatedCapacity,
  Name,
  Role,
  DefaultArguments,
  NotificationProperty,
  WorkerType,
  ExecutionClass,
  LogUri,
  Command,
  GlueVersion,
  ExecutionProperty,
  SecurityConfiguration,
  NumberOfWorkers,
  Tags,
  MaxCapacity,
  NonOverridableArguments,
  MaintenanceWindow,
  JobMode,
  JobRunQueuingEnabled,
  region
)
SELECT
  '{{ connections }}',
  '{{ max_retries }}',
  '{{ description }}',
  '{{ timeout }}',
  '{{ allocated_capacity }}',
  '{{ name }}',
  '{{ role }}',
  '{{ default_arguments }}',
  '{{ notification_property }}',
  '{{ worker_type }}',
  '{{ execution_class }}',
  '{{ log_uri }}',
  '{{ command }}',
  '{{ glue_version }}',
  '{{ execution_property }}',
  '{{ security_configuration }}',
  '{{ number_of_workers }}',
  '{{ tags }}',
  '{{ max_capacity }}',
  '{{ non_overridable_arguments }}',
  '{{ maintenance_window }}',
  '{{ job_mode }}',
  '{{ job_run_queuing_enabled }}',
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
  - name: job
    props:
      - name: connections
        value:
          connections:
            - '{{ connections[0] }}'
      - name: max_retries
        value: null
      - name: description
        value: '{{ description }}'
      - name: timeout
        value: '{{ timeout }}'
      - name: allocated_capacity
        value: null
      - name: name
        value: '{{ name }}'
      - name: role
        value: '{{ role }}'
      - name: default_arguments
        value: {}
      - name: notification_property
        value:
          notify_delay_after: '{{ notify_delay_after }}'
      - name: worker_type
        value: '{{ worker_type }}'
      - name: execution_class
        value: '{{ execution_class }}'
      - name: log_uri
        value: '{{ log_uri }}'
      - name: command
        value:
          name: '{{ name }}'
          python_version: '{{ python_version }}'
          runtime: '{{ runtime }}'
          script_location: '{{ script_location }}'
      - name: glue_version
        value: '{{ glue_version }}'
      - name: execution_property
        value:
          max_concurrent_runs: null
      - name: security_configuration
        value: '{{ security_configuration }}'
      - name: number_of_workers
        value: '{{ number_of_workers }}'
      - name: tags
        value: {}
      - name: max_capacity
        value: null
      - name: non_overridable_arguments
        value: {}
      - name: maintenance_window
        value: '{{ maintenance_window }}'
      - name: job_mode
        value: '{{ job_mode }}'
      - name: job_run_queuing_enabled
        value: '{{ job_run_queuing_enabled }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>job</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.glue.jobs
SET PatchDocument = string('{{ {
    "Connections": connections,
    "MaxRetries": max_retries,
    "Description": description,
    "Timeout": timeout,
    "AllocatedCapacity": allocated_capacity,
    "Role": role,
    "DefaultArguments": default_arguments,
    "NotificationProperty": notification_property,
    "WorkerType": worker_type,
    "ExecutionClass": execution_class,
    "LogUri": log_uri,
    "Command": command,
    "GlueVersion": glue_version,
    "ExecutionProperty": execution_property,
    "SecurityConfiguration": security_configuration,
    "NumberOfWorkers": number_of_workers,
    "Tags": tags,
    "MaxCapacity": max_capacity,
    "NonOverridableArguments": non_overridable_arguments,
    "MaintenanceWindow": maintenance_window,
    "JobMode": job_mode,
    "JobRunQueuingEnabled": job_run_queuing_enabled
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ name }}'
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
DELETE FROM awscc.glue.jobs
WHERE
  Identifier = '{{ name }}' AND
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

To operate on the <code>jobs</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'Update', value: 'update', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
iam:GetRole,
iam:PassRole,
glue:CreateJob,
glue:GetJob,
glue:TagResource
```

</TabItem>
<TabItem value="read">

```json
glue:GetJob,
glue:GetTags
```

</TabItem>
<TabItem value="delete">

```json
glue:DeleteJob,
glue:GetJob,
glue:UntagResource
```

</TabItem>
<TabItem value="update">

```json
iam:GetRole,
iam:PassRole,
glue:UpdateJob,
glue:UntagResource,
glue:TagResource
```

</TabItem>
<TabItem value="list">

```json
glue:ListJobs
```

</TabItem>
</Tabs>