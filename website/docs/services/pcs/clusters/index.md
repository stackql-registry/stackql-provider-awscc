---
title: clusters
hide_title: false
hide_table_of_contents: false
keywords:
  - clusters
  - pcs
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the clusters resource in the awscc pcs service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>cluster</code> resource or lists <code>clusters</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>clusters</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>AWS::PCS::Cluster resource creates an AWS PCS cluster.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.pcs.clusters" /></td></tr>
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
    "description": "The unique Amazon Resource Name (ARN) of the cluster."
  },
  {
    "name": "endpoints",
    "type": "array",
    "description": "The list of endpoints available for interaction with the scheduler.",
    "children": [
      {
        "name": "port",
        "type": "string",
        "description": "The endpoint's connection port number."
      },
      {
        "name": "private_ip_address",
        "type": "string",
        "description": "The endpoint's private IP address."
      },
      {
        "name": "ipv6_address",
        "type": "string",
        "description": "The endpoint's IPv6 address."
      },
      {
        "name": "type",
        "type": "string",
        "description": "Indicates the type of endpoint running at the specific IP address."
      },
      {
        "name": "public_ip_address",
        "type": "string",
        "description": "The endpoint's public IP address."
      }
    ]
  },
  {
    "name": "error_info",
    "type": "array",
    "description": "The list of errors that occurred during cluster provisioning.",
    "children": [
      {
        "name": "code",
        "type": "string",
        "description": "The short-form error code."
      },
      {
        "name": "message",
        "type": "string",
        "description": "The detailed error information."
      }
    ]
  },
  {
    "name": "id",
    "type": "string",
    "description": "The generated unique ID of the cluster."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name that identifies the cluster."
  },
  {
    "name": "networking",
    "type": "object",
    "description": "The networking configuration for the cluster's control plane.",
    "children": [
      {
        "name": "security_group_ids",
        "type": "array",
        "description": "The list of security group IDs associated with the Elastic Network Interface (ENI) created in subnets."
      },
      {
        "name": "subnet_ids",
        "type": "array",
        "description": "The list of subnet IDs where AWS PCS creates an Elastic Network Interface (ENI) to enable communication between managed controllers and AWS PCS resources. The subnet must have an available IP address, cannot reside in AWS Outposts, AWS Wavelength, or an AWS Local Zone. AWS PCS currently supports only 1 subnet in this list."
      },
      {
        "name": "network_type",
        "type": "string",
        "description": "The IP of the cluster (IPV4 or IPV6)"
      }
    ]
  },
  {
    "name": "scheduler",
    "type": "object",
    "description": "The cluster management and job scheduling software associated with the cluster.",
    "children": [
      {
        "name": "type",
        "type": "string",
        "description": "The software AWS PCS uses to manage cluster scaling and job scheduling."
      },
      {
        "name": "version",
        "type": "string",
        "description": "The version of the specified scheduling software that AWS PCS uses to manage cluster scaling and job scheduling."
      }
    ]
  },
  {
    "name": "size",
    "type": "string",
    "description": "The size of the cluster."
  },
  {
    "name": "slurm_configuration",
    "type": "object",
    "description": "Additional options related to the Slurm scheduler.",
    "children": [
      {
        "name": "accounting",
        "type": "object",
        "description": "The accounting configuration includes configurable settings for Slurm accounting.",
        "children": [
          {
            "name": "default_purge_time_in_days",
            "type": "integer",
            "description": "The default value for all purge settings for <code>slurmdbd.conf</code>. For more information, see the <a href=\"https://slurm.schedmd.com/slurmdbd.conf.html\">slurmdbd.conf documentation at SchedMD</a>. The default value is <code>-1</code>. A value of <code>-1</code> means there is no purge time and records persist as long as the cluster exists."
          },
          {
            "name": "mode",
            "type": "string",
            "description": "The default value is <code>STANDARD</code>. A value of <code>STANDARD</code> means that Slurm accounting is enabled."
          }
        ]
      },
      {
        "name": "auth_key",
        "type": "object",
        "description": "The shared Slurm key for authentication, also known as the cluster secret.",
        "children": [
          {
            "name": "secret_arn",
            "type": "string",
            "description": "The Amazon Resource Name (ARN) of the the shared Slurm key."
          },
          {
            "name": "secret_version",
            "type": "string",
            "description": "The version of the shared Slurm key."
          }
        ]
      },
      {
        "name": "scale_down_idle_time_in_seconds",
        "type": "integer",
        "description": "The time before an idle node is scaled down."
      },
      {
        "name": "slurm_custom_settings",
        "type": "array",
        "description": "Additional Slurm-specific configuration that directly maps to Slurm settings.",
        "children": [
          {
            "name": "parameter_name",
            "type": "string",
            "description": "AWS PCS supports configuration of the following Slurm parameters for clusters: Prolog, Epilog, and SelectTypeParameters."
          },
          {
            "name": "parameter_value",
            "type": "string",
            "description": "The value for the configured Slurm setting."
          }
        ]
      }
    ]
  },
  {
    "name": "status",
    "type": "string",
    "description": "The provisioning status of the cluster. The provisioning status doesn't indicate the overall health of the cluster."
  },
  {
    "name": "tags",
    "type": "object",
    "description": "1 or more tags added to the resource. Each tag consists of a tag key and tag value. The tag value is optional and can be an empty string."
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
    "description": "The unique Amazon Resource Name (ARN) of the cluster."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-pcs-cluster.html"><code>AWS::PCS::Cluster</code></a>.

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
    <td><code>clusters</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Networking, Scheduler, Size, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>clusters</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>clusters</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>clusters_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>clusters</code></td>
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

Gets all properties from an individual <code>cluster</code>.
```sql
SELECT
  region,
  arn,
  endpoints,
  error_info,
  id,
  name,
  networking,
  scheduler,
  size,
  slurm_configuration,
  status,
  tags
FROM awscc.pcs.clusters
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>clusters</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.pcs.clusters_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>cluster</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.pcs.clusters (
  Networking,
  Scheduler,
  Size,
  region
)
SELECT
  '{{ networking }}',
  '{{ scheduler }}',
  '{{ size }}',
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
INSERT INTO awscc.pcs.clusters (
  Name,
  Networking,
  Scheduler,
  Size,
  SlurmConfiguration,
  Tags,
  region
)
SELECT
  '{{ name }}',
  '{{ networking }}',
  '{{ scheduler }}',
  '{{ size }}',
  '{{ slurm_configuration }}',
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
  - name: cluster
    props:
      - name: name
        value: '{{ name }}'
      - name: networking
        value:
          security_group_ids:
            - '{{ security_group_ids[0] }}'
          subnet_ids:
            - '{{ subnet_ids[0] }}'
          network_type: '{{ network_type }}'
      - name: scheduler
        value:
          type: '{{ type }}'
          version: '{{ version }}'
      - name: size
        value: '{{ size }}'
      - name: slurm_configuration
        value:
          accounting:
            default_purge_time_in_days: '{{ default_purge_time_in_days }}'
            mode: '{{ mode }}'
          auth_key:
            secret_arn: '{{ secret_arn }}'
            secret_version: '{{ secret_version }}'
          scale_down_idle_time_in_seconds: '{{ scale_down_idle_time_in_seconds }}'
          slurm_custom_settings:
            - parameter_name: '{{ parameter_name }}'
              parameter_value: '{{ parameter_value }}'
      - name: tags
        value: null`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>cluster</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.pcs.clusters
SET PatchDocument = string('{{ {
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
DELETE FROM awscc.pcs.clusters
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

To operate on the <code>clusters</code> resource, the following permissions are required:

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
ec2:DescribeVpcs,
ec2:DescribeSubnets,
ec2:DescribeSecurityGroups,
ec2:GetSecurityGroupsForVpc,
iam:CreateServiceLinkedRole,
secretsmanager:CreateSecret,
secretsmanager:TagResource,
pcs:CreateCluster,
pcs:GetCluster,
pcs:ListTagsForResource,
pcs:TagResource
```

</TabItem>
<TabItem value="read">

```json
pcs:GetCluster,
pcs:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
pcs:GetCluster,
pcs:ListTagsForResource,
pcs:TagResource,
pcs:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
pcs:DeleteCluster,
pcs:GetCluster
```

</TabItem>
<TabItem value="list">

```json
pcs:ListClusters
```

</TabItem>
</Tabs>