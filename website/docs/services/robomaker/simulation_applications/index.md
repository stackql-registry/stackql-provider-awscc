---
title: simulation_applications
hide_title: false
hide_table_of_contents: false
keywords:
  - simulation_applications
  - robomaker
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the simulation_applications resource in the awscc robomaker service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>simulation_application</code> resource or lists <code>simulation_applications</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>simulation_applications</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>This schema is for testing purpose only.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.robomaker.simulation_applications" /></td></tr>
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
    "description": ""
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of the simulation application."
  },
  {
    "name": "current_revision_id",
    "type": "string",
    "description": "The current revision id."
  },
  {
    "name": "rendering_engine",
    "type": "object",
    "description": "The rendering engine for the simulation application.",
    "children": [
      {
        "name": "name",
        "type": "string",
        "description": "The name of the rendering engine."
      },
      {
        "name": "version",
        "type": "string",
        "description": "The version of the rendering engine."
      }
    ]
  },
  {
    "name": "robot_software_suite",
    "type": "object",
    "description": "The robot software suite used by the simulation application.",
    "children": [
      {
        "name": "name",
        "type": "string",
        "description": "The name of the robot software suite."
      },
      {
        "name": "version",
        "type": "string",
        "description": "The version of the robot software suite."
      }
    ]
  },
  {
    "name": "simulation_software_suite",
    "type": "object",
    "description": "The simulation software suite used by the simulation application.",
    "children": [
      {
        "name": "name",
        "type": "string",
        "description": "The name of the simulation software suite."
      },
      {
        "name": "version",
        "type": "string",
        "description": "The version of the simulation software suite."
      }
    ]
  },
  {
    "name": "sources",
    "type": "array",
    "description": "The sources of the simulation application.",
    "children": [
      {
        "name": "s3_bucket",
        "type": "string",
        "description": "The Amazon S3 bucket name."
      },
      {
        "name": "s3_key",
        "type": "string",
        "description": "The s3 object key."
      },
      {
        "name": "architecture",
        "type": "string",
        "description": "The target processor architecture for the application."
      }
    ]
  },
  {
    "name": "environment",
    "type": "string",
    "description": "The URI of the Docker image for the robot application."
  },
  {
    "name": "tags",
    "type": "object",
    "description": "A key-value pair to associate with a resource."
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-robomaker-simulationapplication.html"><code>AWS::RoboMaker::SimulationApplication</code></a>.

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
    <td><code>simulation_applications</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="RobotSoftwareSuite, SimulationSoftwareSuite, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>simulation_applications</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>simulation_applications</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>simulation_applications_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>simulation_applications</code></td>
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

Gets all properties from an individual <code>simulation_application</code>.
```sql
SELECT
  region,
  arn,
  name,
  current_revision_id,
  rendering_engine,
  robot_software_suite,
  simulation_software_suite,
  sources,
  environment,
  tags
FROM awscc.robomaker.simulation_applications
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>simulation_applications</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.robomaker.simulation_applications_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>simulation_application</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.robomaker.simulation_applications (
  RobotSoftwareSuite,
  SimulationSoftwareSuite,
  region
)
SELECT
  '{{ robot_software_suite }}',
  '{{ simulation_software_suite }}',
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
INSERT INTO awscc.robomaker.simulation_applications (
  Name,
  CurrentRevisionId,
  RenderingEngine,
  RobotSoftwareSuite,
  SimulationSoftwareSuite,
  Sources,
  Environment,
  Tags,
  region
)
SELECT
  '{{ name }}',
  '{{ current_revision_id }}',
  '{{ rendering_engine }}',
  '{{ robot_software_suite }}',
  '{{ simulation_software_suite }}',
  '{{ sources }}',
  '{{ environment }}',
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
  - name: simulation_application
    props:
      - name: name
        value: '{{ name }}'
      - name: current_revision_id
        value: '{{ current_revision_id }}'
      - name: rendering_engine
        value:
          name: '{{ name }}'
          version: '{{ version }}'
      - name: robot_software_suite
        value:
          name: '{{ name }}'
          version: '{{ version }}'
      - name: simulation_software_suite
        value:
          name: '{{ name }}'
          version: '{{ version }}'
      - name: sources
        value:
          - s3_bucket: '{{ s3_bucket }}'
            s3_key: '{{ s3_key }}'
            architecture: '{{ architecture }}'
      - name: environment
        value: '{{ environment }}'
      - name: tags
        value: {}`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>simulation_application</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.robomaker.simulation_applications
SET PatchDocument = string('{{ {
    "CurrentRevisionId": current_revision_id,
    "RenderingEngine": rendering_engine,
    "RobotSoftwareSuite": robot_software_suite,
    "SimulationSoftwareSuite": simulation_software_suite,
    "Sources": sources,
    "Environment": environment,
    "Tags": tags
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
DELETE FROM awscc.robomaker.simulation_applications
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

To operate on the <code>simulation_applications</code> resource, the following permissions are required:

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
robomaker:CreateSimulationApplication,
robomaker:TagResource,
robomaker:UntagResource,
ecr:BatchGetImage,
ecr:GetAuthorizationToken,
ecr:BatchCheckLayerAvailability,
ecr-public:GetAuthorizationToken,
sts:GetServiceBearerToken
```

</TabItem>
<TabItem value="read">

```json
robomaker:DescribeSimulationApplication
```

</TabItem>
<TabItem value="update">

```json
robomaker:TagResource,
robomaker:UntagResource,
robomaker:UpdateSimulationApplication,
ecr:BatchGetImage,
ecr:GetAuthorizationToken,
ecr:BatchCheckLayerAvailability,
ecr-public:GetAuthorizationToken
```

</TabItem>
<TabItem value="delete">

```json
robomaker:DescribeSimulationApplication,
robomaker:DeleteSimulationApplication
```

</TabItem>
<TabItem value="list">

```json
robomaker:ListSimulationApplications
```

</TabItem>
</Tabs>