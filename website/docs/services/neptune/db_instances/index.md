---
title: db_instances
hide_title: false
hide_table_of_contents: false
keywords:
  - db_instances
  - neptune
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the db_instances resource in the awscc neptune service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>db_instance</code> resource or lists <code>db_instances</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>db_instances</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The AWS::Neptune::DBInstance resource creates an Amazon Neptune DB instance.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.neptune.db_instances" /></td></tr>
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
    "name": "allow_major_version_upgrade",
    "type": "boolean",
    "description": "Indicates that major version upgrades are allowed. Changing this parameter doesn't result in an outage and the change is asynchronously applied as soon as possible. This parameter must be set to true when specifying a value for the EngineVersion parameter that is a different major version than the DB instance's current version."
  },
  {
    "name": "auto_minor_version_upgrade",
    "type": "boolean",
    "description": "<details><summary>Indicates that minor version patches are applied automatically.</summary>When updating this property, some interruptions may occur.</details>"
  },
  {
    "name": "availability_zone",
    "type": "string",
    "description": "Specifies the name of the Availability Zone the DB instance is located in."
  },
  {
    "name": "db_cluster_identifier",
    "type": "string",
    "description": "If the DB instance is a member of a DB cluster, contains the name of the DB cluster that the DB instance is a member of."
  },
  {
    "name": "db_instance_class",
    "type": "string",
    "description": "<details><summary>Contains the name of the compute and memory capacity class of the DB instance.</summary>If you update this property, some interruptions may occur.</details>"
  },
  {
    "name": "db_instance_identifier",
    "type": "string",
    "description": "Contains a user-supplied database identifier. This identifier is the unique key that identifies a DB instance."
  },
  {
    "name": "db_parameter_group_name",
    "type": "string",
    "description": "The name of an existing DB parameter group or a reference to an AWS::Neptune::DBParameterGroup resource created in the template. If any of the data members of the referenced parameter group are changed during an update, the DB instance might need to be restarted, which causes some interruption. If the parameter group contains static parameters, whether they were changed or not, an update triggers a reboot."
  },
  {
    "name": "db_snapshot_identifier",
    "type": "string",
    "description": "<details><summary>This parameter is not supported.</summary><code>AWS::Neptune::DBInstance</code> does not support restoring from snapshots.<br /><code>AWS::Neptune::DBCluster</code> does support restoring from snapshots.</details>"
  },
  {
    "name": "db_subnet_group_name",
    "type": "string",
    "description": "A DB subnet group to associate with the DB instance. If you update this value, the new subnet group must be a subnet group in a new virtual private cloud (VPC)."
  },
  {
    "name": "endpoint",
    "type": "string",
    "description": "The connection endpoint for the database. For example: <code>mystack-mydb-1apw1j4phylrk.cg034hpkmmjt.us-east-2.rds.amazonaws.com</code>."
  },
  {
    "name": "preferred_maintenance_window",
    "type": "string",
    "description": "Specifies the weekly time range during which system maintenance can occur, in Universal Coordinated Time (UTC)."
  },
  {
    "name": "port",
    "type": "string",
    "description": "The port number on which the database accepts connections. For example: <code>8182</code>."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An arbitrary set of tags (key-value pairs) for this DB instance.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key name of the tag. You can specify a value that is 1 to 128 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for the tag. You can specify a value that is 0 to 256 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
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
    "name": "db_instance_identifier",
    "type": "string",
    "description": "Contains a user-supplied database identifier. This identifier is the unique key that identifies a DB instance."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-neptune-dbinstance.html"><code>AWS::Neptune::DBInstance</code></a>.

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
    <td><code>db_instances</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="DBInstanceClass, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>db_instances</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>db_instances</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>db_instances_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>db_instances</code></td>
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

Gets all properties from an individual <code>db_instance</code>.
```sql
SELECT
  region,
  allow_major_version_upgrade,
  auto_minor_version_upgrade,
  availability_zone,
  db_cluster_identifier,
  db_instance_class,
  db_instance_identifier,
  db_parameter_group_name,
  db_snapshot_identifier,
  db_subnet_group_name,
  endpoint,
  preferred_maintenance_window,
  port,
  tags
FROM awscc.neptune.db_instances
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ db_instance_identifier }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>db_instances</code> in a region.
```sql
SELECT
  region,
  db_instance_identifier
FROM awscc.neptune.db_instances_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>db_instance</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.neptune.db_instances (
  DBInstanceClass,
  region
)
SELECT
  '{{ db_instance_class }}',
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
INSERT INTO awscc.neptune.db_instances (
  AllowMajorVersionUpgrade,
  AutoMinorVersionUpgrade,
  AvailabilityZone,
  DBClusterIdentifier,
  DBInstanceClass,
  DBInstanceIdentifier,
  DBParameterGroupName,
  DBSnapshotIdentifier,
  DBSubnetGroupName,
  PreferredMaintenanceWindow,
  Tags,
  region
)
SELECT
  '{{ allow_major_version_upgrade }}',
  '{{ auto_minor_version_upgrade }}',
  '{{ availability_zone }}',
  '{{ db_cluster_identifier }}',
  '{{ db_instance_class }}',
  '{{ db_instance_identifier }}',
  '{{ db_parameter_group_name }}',
  '{{ db_snapshot_identifier }}',
  '{{ db_subnet_group_name }}',
  '{{ preferred_maintenance_window }}',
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
  - name: db_instance
    props:
      - name: allow_major_version_upgrade
        value: '{{ allow_major_version_upgrade }}'
      - name: auto_minor_version_upgrade
        value: '{{ auto_minor_version_upgrade }}'
      - name: availability_zone
        value: '{{ availability_zone }}'
      - name: db_cluster_identifier
        value: '{{ db_cluster_identifier }}'
      - name: db_instance_class
        value: '{{ db_instance_class }}'
      - name: db_instance_identifier
        value: '{{ db_instance_identifier }}'
      - name: db_parameter_group_name
        value: '{{ db_parameter_group_name }}'
      - name: db_snapshot_identifier
        value: '{{ db_snapshot_identifier }}'
      - name: db_subnet_group_name
        value: '{{ db_subnet_group_name }}'
      - name: preferred_maintenance_window
        value: '{{ preferred_maintenance_window }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>db_instance</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.neptune.db_instances
SET PatchDocument = string('{{ {
    "AllowMajorVersionUpgrade": allow_major_version_upgrade,
    "AutoMinorVersionUpgrade": auto_minor_version_upgrade,
    "DBInstanceClass": db_instance_class,
    "DBParameterGroupName": db_parameter_group_name,
    "PreferredMaintenanceWindow": preferred_maintenance_window,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ db_instance_identifier }}'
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
DELETE FROM awscc.neptune.db_instances
WHERE
  Identifier = '{{ db_instance_identifier }}' AND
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

To operate on the <code>db_instances</code> resource, the following permissions are required:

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
ec2:DescribeAccountAttributes,
ec2:DescribeAvailabilityZones,
ec2:DescribeInternetGateways,
iam:GetRole,
iam:ListRoles,
iam:PassRole,
rds:AddTagsToResource,
rds:CreateDBInstance,
rds:DescribeDBInstances,
rds:DescribeEvents,
rds:ListTagsForResource,
rds:ModifyDBInstance,
rds:RebootDBInstance,
iam:CreateServiceLinkedRole
```

</TabItem>
<TabItem value="read">

```json
ec2:DescribeAccountAttributes,
ec2:DescribeAvailabilityZones,
ec2:DescribeInternetGateways,
rds:DescribeDBInstances,
rds:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
ec2:DescribeAccountAttributes,
ec2:DescribeAvailabilityZones,
ec2:DescribeInternetGateways,
iam:GetRole,
iam:ListRoles,
iam:PassRole,
rds:AddTagsToResource,
rds:DescribeDBClusters,
rds:DescribeDBInstances,
rds:DescribeDBParameterGroups,
rds:DescribeEvents,
rds:ListTagsForResource,
rds:ModifyDBInstance,
rds:RebootDBInstance,
rds:RemoveTagsFromResource
```

</TabItem>
<TabItem value="delete">

```json
rds:AddTagsToResource,
rds:CreateDBSnapshot,
rds:DeleteDBInstance,
rds:DescribeDBInstances
```

</TabItem>
<TabItem value="list">

```json
rds:DescribeDBInstances,
rds:ListTagsForResource
```

</TabItem>
</Tabs>