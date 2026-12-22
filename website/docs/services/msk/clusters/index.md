---
title: clusters
hide_title: false
hide_table_of_contents: false
keywords:
  - clusters
  - msk
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the clusters resource in the awscc msk service using SQL"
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
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::MSK::Cluster</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.msk.clusters" /></td></tr>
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
    "name": "broker_node_group_info",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "storage_info",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "ebs_storage_info",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "volume_size",
                "type": "integer",
                "description": ""
              },
              {
                "name": "provisioned_throughput",
                "type": "object",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "connectivity_info",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "public_access",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "type",
                "type": "string",
                "description": ""
              }
            ]
          },
          {
            "name": "vpc_connectivity",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "client_authentication",
                "type": "object",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "security_groups",
        "type": "array",
        "description": ""
      },
      {
        "name": "broker_az_distribution",
        "type": "string",
        "description": ""
      },
      {
        "name": "client_subnets",
        "type": "array",
        "description": ""
      },
      {
        "name": "instance_type",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "enhanced_monitoring",
    "type": "string",
    "description": ""
  },
  {
    "name": "kafka_version",
    "type": "string",
    "description": ""
  },
  {
    "name": "number_of_broker_nodes",
    "type": "integer",
    "description": ""
  },
  {
    "name": "encryption_info",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "encryption_at_rest",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "data_volume_kms_key_id",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "encryption_in_transit",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "in_cluster",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "client_broker",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "open_monitoring",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "prometheus",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "jmx_exporter",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "enabled_in_broker",
                "type": "boolean",
                "description": ""
              }
            ]
          },
          {
            "name": "node_exporter",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "enabled_in_broker",
                "type": "boolean",
                "description": ""
              }
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "cluster_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "current_version",
    "type": "string",
    "description": "The current version of the MSK cluster"
  },
  {
    "name": "client_authentication",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "tls",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "certificate_authority_arn_list",
            "type": "array",
            "description": ""
          },
          {
            "name": "enabled",
            "type": "boolean",
            "description": ""
          }
        ]
      },
      {
        "name": "sasl",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "scram",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "enabled",
                "type": "boolean",
                "description": ""
              }
            ]
          },
          {
            "name": "iam",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "enabled",
                "type": "boolean",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "unauthenticated",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "enabled",
            "type": "boolean",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "logging_info",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "broker_logs",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "s3",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "enabled",
                "type": "boolean",
                "description": ""
              },
              {
                "name": "prefix",
                "type": "string",
                "description": ""
              },
              {
                "name": "bucket",
                "type": "string",
                "description": ""
              }
            ]
          },
          {
            "name": "cloud_watch_logs",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "log_group",
                "type": "string",
                "description": ""
              },
              {
                "name": "enabled",
                "type": "boolean",
                "description": ""
              }
            ]
          },
          {
            "name": "firehose",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "enabled",
                "type": "boolean",
                "description": ""
              },
              {
                "name": "delivery_stream",
                "type": "string",
                "description": ""
              }
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "tags",
    "type": "object",
    "description": "A key-value pair to associate with a resource."
  },
  {
    "name": "configuration_info",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "revision",
        "type": "integer",
        "description": ""
      },
      {
        "name": "arn",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "storage_mode",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-msk-cluster.html"><code>AWS::MSK::Cluster</code></a>.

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
    <td><CopyableCode code="BrokerNodeGroupInfo, KafkaVersion, NumberOfBrokerNodes, ClusterName, region" /></td>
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
  broker_node_group_info,
  enhanced_monitoring,
  kafka_version,
  number_of_broker_nodes,
  encryption_info,
  open_monitoring,
  cluster_name,
  arn,
  current_version,
  client_authentication,
  logging_info,
  tags,
  configuration_info,
  storage_mode
FROM awscc.msk.clusters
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
FROM awscc.msk.clusters_list_only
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
INSERT INTO awscc.msk.clusters (
  BrokerNodeGroupInfo,
  KafkaVersion,
  NumberOfBrokerNodes,
  ClusterName,
  region
)
SELECT
  '{{ broker_node_group_info }}',
  '{{ kafka_version }}',
  '{{ number_of_broker_nodes }}',
  '{{ cluster_name }}',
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
INSERT INTO awscc.msk.clusters (
  BrokerNodeGroupInfo,
  EnhancedMonitoring,
  KafkaVersion,
  NumberOfBrokerNodes,
  EncryptionInfo,
  OpenMonitoring,
  ClusterName,
  CurrentVersion,
  ClientAuthentication,
  LoggingInfo,
  Tags,
  ConfigurationInfo,
  StorageMode,
  region
)
SELECT
  '{{ broker_node_group_info }}',
  '{{ enhanced_monitoring }}',
  '{{ kafka_version }}',
  '{{ number_of_broker_nodes }}',
  '{{ encryption_info }}',
  '{{ open_monitoring }}',
  '{{ cluster_name }}',
  '{{ current_version }}',
  '{{ client_authentication }}',
  '{{ logging_info }}',
  '{{ tags }}',
  '{{ configuration_info }}',
  '{{ storage_mode }}',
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
      - name: broker_node_group_info
        value:
          storage_info:
            ebs_storage_info:
              volume_size: '{{ volume_size }}'
              provisioned_throughput:
                enabled: '{{ enabled }}'
                volume_throughput: '{{ volume_throughput }}'
          connectivity_info:
            public_access:
              type: '{{ type }}'
            vpc_connectivity:
              client_authentication:
                tls:
                  enabled: '{{ enabled }}'
                sasl:
                  scram:
                    enabled: '{{ enabled }}'
                  iam:
                    enabled: '{{ enabled }}'
          security_groups:
            - '{{ security_groups[0] }}'
          broker_az_distribution: '{{ broker_az_distribution }}'
          client_subnets:
            - '{{ client_subnets[0] }}'
          instance_type: '{{ instance_type }}'
      - name: enhanced_monitoring
        value: '{{ enhanced_monitoring }}'
      - name: kafka_version
        value: '{{ kafka_version }}'
      - name: number_of_broker_nodes
        value: '{{ number_of_broker_nodes }}'
      - name: encryption_info
        value:
          encryption_at_rest:
            data_volume_kms_key_id: '{{ data_volume_kms_key_id }}'
          encryption_in_transit:
            in_cluster: '{{ in_cluster }}'
            client_broker: '{{ client_broker }}'
      - name: open_monitoring
        value:
          prometheus:
            jmx_exporter:
              enabled_in_broker: '{{ enabled_in_broker }}'
            node_exporter:
              enabled_in_broker: '{{ enabled_in_broker }}'
      - name: cluster_name
        value: '{{ cluster_name }}'
      - name: current_version
        value: '{{ current_version }}'
      - name: client_authentication
        value:
          tls:
            certificate_authority_arn_list:
              - '{{ certificate_authority_arn_list[0] }}'
            enabled: '{{ enabled }}'
          sasl:
            scram:
              enabled: '{{ enabled }}'
            iam:
              enabled: '{{ enabled }}'
          unauthenticated:
            enabled: '{{ enabled }}'
      - name: logging_info
        value:
          broker_logs:
            s3:
              enabled: '{{ enabled }}'
              prefix: '{{ prefix }}'
              bucket: '{{ bucket }}'
            cloud_watch_logs:
              log_group: '{{ log_group }}'
              enabled: '{{ enabled }}'
            firehose:
              enabled: '{{ enabled }}'
              delivery_stream: '{{ delivery_stream }}'
      - name: tags
        value: {}
      - name: configuration_info
        value:
          revision: '{{ revision }}'
          arn: '{{ arn }}'
      - name: storage_mode
        value: '{{ storage_mode }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>cluster</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.msk.clusters
SET PatchDocument = string('{{ {
    "EnhancedMonitoring": enhanced_monitoring,
    "KafkaVersion": kafka_version,
    "NumberOfBrokerNodes": number_of_broker_nodes,
    "OpenMonitoring": open_monitoring,
    "CurrentVersion": current_version,
    "ClientAuthentication": client_authentication,
    "LoggingInfo": logging_info,
    "Tags": tags,
    "ConfigurationInfo": configuration_info,
    "StorageMode": storage_mode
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
DELETE FROM awscc.msk.clusters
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
      { label: 'Update', value: 'update', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
      { label: 'Read', value: 'read', },
    ]
}>
<TabItem value="create">

```json
ec2:DescribeSecurityGroups,
ec2:DescribeSubnets,
ec2:DescribeVpcs,
iam:AttachRolePolicy,
iam:CreateServiceLinkedRole,
iam:PutRolePolicy,
kms:CreateGrant,
kms:DescribeKey,
kafka:CreateCluster,
kafka:DescribeCluster,
kafka:TagResource,
logs:CreateLogDelivery,
logs:GetLogDelivery,
logs:UpdateLogDelivery,
logs:DeleteLogDelivery,
logs:ListLogDeliveries,
s3:GetBucketPolicy,
s3:PutBucketPolicy,
logs:PutResourcePolicy,
logs:DescribeResourcePolicies,
logs:DescribeLogGroups,
firehose:TagDeliveryStream,
acm-pca:GetCertificateAuthorityCertificate
```

</TabItem>
<TabItem value="update">

```json
kafka:UpdateMonitoring,
kafka:UpdateClusterKafkaVersion,
kafka:UpdateClusterConfiguration,
kafka:UpdateBrokerType,
kafka:UpdateBrokerCount,
kafka:UpdateBrokerStorage,
kafka:UpdateStorage,
kafka:UpdateSecurity,
kafka:UpdateConnectivity,
kafka:DescribeCluster,
kafka:DescribeClusterOperation,
kafka:TagResource,
kafka:UntagResource,
ec2:DescribeSubnets,
ec2:DescribeVpcs,
ec2:DescribeSecurityGroups,
iam:AttachRolePolicy,
iam:CreateServiceLinkedRole,
iam:PutRolePolicy,
kms:DescribeKey,
kms:CreateGrant,
logs:CreateLogDelivery,
logs:GetLogDelivery,
logs:UpdateLogDelivery,
logs:DeleteLogDelivery,
logs:ListLogDeliveries,
s3:GetBucketPolicy,
logs:PutResourcePolicy,
logs:DescribeResourcePolicies,
logs:DescribeLogGroups,
firehose:TagDeliveryStream,
acm-pca:GetCertificateAuthorityCertificate
```

</TabItem>
<TabItem value="delete">

```json
kafka:DeleteCluster,
kafka:DescribeCluster
```

</TabItem>
<TabItem value="list">

```json
kafka:ListClusters
```

</TabItem>
<TabItem value="read">

```json
kafka:DescribeCluster
```

</TabItem>
</Tabs>