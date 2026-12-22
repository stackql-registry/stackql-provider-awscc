---
title: environments
hide_title: false
hide_table_of_contents: false
keywords:
  - environments
  - m2
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the environments resource in the awscc m2 service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>environment</code> resource or lists <code>environments</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>environments</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Represents a runtime environment that can run migrated mainframe applications.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.m2.environments" /></td></tr>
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
    "name": "description",
    "type": "string",
    "description": "The description of the environment."
  },
  {
    "name": "engine_type",
    "type": "string",
    "description": "The target platform for the environment."
  },
  {
    "name": "engine_version",
    "type": "string",
    "description": "The version of the runtime engine for the environment."
  },
  {
    "name": "environment_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the runtime environment."
  },
  {
    "name": "environment_id",
    "type": "string",
    "description": "The unique identifier of the environment."
  },
  {
    "name": "high_availability_config",
    "type": "object",
    "description": "Defines the details of a high availability configuration.",
    "children": [
      {
        "name": "desired_capacity",
        "type": "integer",
        "description": ""
      }
    ]
  },
  {
    "name": "instance_type",
    "type": "string",
    "description": "The type of instance underlying the environment."
  },
  {
    "name": "kms_key_id",
    "type": "string",
    "description": "The ID or the Amazon Resource Name (ARN) of the customer managed KMS Key used for encrypting environment-related resources."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of the environment."
  },
  {
    "name": "network_type",
    "type": "string",
    "description": ""
  },
  {
    "name": "preferred_maintenance_window",
    "type": "string",
    "description": "Configures a desired maintenance window for the environment. If you do not provide a value, a random system-generated value will be assigned."
  },
  {
    "name": "publicly_accessible",
    "type": "boolean",
    "description": "Specifies whether the environment is publicly accessible."
  },
  {
    "name": "security_group_ids",
    "type": "array",
    "description": "The list of security groups for the VPC associated with this environment."
  },
  {
    "name": "storage_configurations",
    "type": "array",
    "description": "The storage configurations defined for the runtime environment."
  },
  {
    "name": "subnet_ids",
    "type": "array",
    "description": "The unique identifiers of the subnets assigned to this runtime environment."
  },
  {
    "name": "tags",
    "type": "object",
    "description": "Tags associated to this environment."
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
    "name": "environment_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the runtime environment."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-m2-environment.html"><code>AWS::M2::Environment</code></a>.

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
    <td><code>environments</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="EngineType, InstanceType, Name, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>environments</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>environments</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>environments_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>environments</code></td>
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

Gets all properties from an individual <code>environment</code>.
```sql
SELECT
  region,
  description,
  engine_type,
  engine_version,
  environment_arn,
  environment_id,
  high_availability_config,
  instance_type,
  kms_key_id,
  name,
  network_type,
  preferred_maintenance_window,
  publicly_accessible,
  security_group_ids,
  storage_configurations,
  subnet_ids,
  tags
FROM awscc.m2.environments
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ environment_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>environments</code> in a region.
```sql
SELECT
  region,
  environment_arn
FROM awscc.m2.environments_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>environment</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.m2.environments (
  EngineType,
  InstanceType,
  Name,
  region
)
SELECT
  '{{ engine_type }}',
  '{{ instance_type }}',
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
INSERT INTO awscc.m2.environments (
  Description,
  EngineType,
  EngineVersion,
  HighAvailabilityConfig,
  InstanceType,
  KmsKeyId,
  Name,
  NetworkType,
  PreferredMaintenanceWindow,
  PubliclyAccessible,
  SecurityGroupIds,
  StorageConfigurations,
  SubnetIds,
  Tags,
  region
)
SELECT
  '{{ description }}',
  '{{ engine_type }}',
  '{{ engine_version }}',
  '{{ high_availability_config }}',
  '{{ instance_type }}',
  '{{ kms_key_id }}',
  '{{ name }}',
  '{{ network_type }}',
  '{{ preferred_maintenance_window }}',
  '{{ publicly_accessible }}',
  '{{ security_group_ids }}',
  '{{ storage_configurations }}',
  '{{ subnet_ids }}',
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
  - name: environment
    props:
      - name: description
        value: '{{ description }}'
      - name: engine_type
        value: '{{ engine_type }}'
      - name: engine_version
        value: '{{ engine_version }}'
      - name: high_availability_config
        value:
          desired_capacity: '{{ desired_capacity }}'
      - name: instance_type
        value: '{{ instance_type }}'
      - name: kms_key_id
        value: '{{ kms_key_id }}'
      - name: name
        value: '{{ name }}'
      - name: network_type
        value: '{{ network_type }}'
      - name: preferred_maintenance_window
        value: '{{ preferred_maintenance_window }}'
      - name: publicly_accessible
        value: '{{ publicly_accessible }}'
      - name: security_group_ids
        value:
          - '{{ security_group_ids[0] }}'
      - name: storage_configurations
        value:
          - {}
      - name: subnet_ids
        value:
          - '{{ subnet_ids[0] }}'
      - name: tags
        value: {}`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>environment</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.m2.environments
SET PatchDocument = string('{{ {
    "EngineVersion": engine_version,
    "HighAvailabilityConfig": high_availability_config,
    "InstanceType": instance_type,
    "PreferredMaintenanceWindow": preferred_maintenance_window,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ environment_arn }}'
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
DELETE FROM awscc.m2.environments
WHERE
  Identifier = '{{ environment_arn }}' AND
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

To operate on the <code>environments</code> resource, the following permissions are required:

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
ec2:CreateNetworkInterface,
ec2:CreateNetworkInterfacePermission,
ec2:DescribeNetworkInterfaces,
ec2:DescribeSecurityGroups,
ec2:DescribeSubnets,
ec2:DescribeVpcAttribute,
ec2:DescribeVpcs,
ec2:ModifyNetworkInterfaceAttribute,
elasticfilesystem:DescribeMountTargets,
elasticloadbalancing:CreateLoadBalancer,
elasticloadbalancing:DeleteLoadBalancer,
elasticloadbalancing:AddTags,
fsx:DescribeFileSystems,
iam:CreateServiceLinkedRole,
kms:DescribeKey,
kms:CreateGrant,
m2:CreateEnvironment,
m2:GetEnvironment,
m2:ListTagsForResource,
m2:TagResource
```

</TabItem>
<TabItem value="read">

```json
m2:ListTagsForResource,
m2:GetEnvironment
```

</TabItem>
<TabItem value="update">

```json
m2:TagResource,
m2:UntagResource,
m2:ListTagsForResource,
m2:GetEnvironment,
m2:UpdateEnvironment,
kms:DescribeKey
```

</TabItem>
<TabItem value="delete">

```json
elasticloadbalancing:DeleteLoadBalancer,
m2:DeleteEnvironment,
m2:GetEnvironment
```

</TabItem>
<TabItem value="list">

```json
m2:ListEnvironments
```

</TabItem>
</Tabs>