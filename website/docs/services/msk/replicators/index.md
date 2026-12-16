---
title: replicators
hide_title: false
hide_table_of_contents: false
keywords:
  - replicators
  - msk
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the replicators resource in the awscc msk service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>replicator</code> resource or lists <code>replicators</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>replicators</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::MSK::Replicator</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.msk.replicators" /></td></tr>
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
    "name": "replicator_arn",
    "type": "string",
    "description": "Amazon Resource Name for the created replicator."
  },
  {
    "name": "replicator_name",
    "type": "string",
    "description": "The name of the replicator."
  },
  {
    "name": "current_version",
    "type": "string",
    "description": "The current version of the MSK replicator."
  },
  {
    "name": "description",
    "type": "string",
    "description": "A summary description of the replicator."
  },
  {
    "name": "kafka_clusters",
    "type": "array",
    "description": "Specifies a list of Kafka clusters which are targets of the replicator.",
    "children": [
      {
        "name": "amazon_msk_cluster",
        "type": "object",
        "description": "Details of an Amazon MSK cluster. Exactly one of AmazonMskCluster is required.",
        "children": [
          {
            "name": "msk_cluster_arn",
            "type": "string",
            "description": "The ARN of an Amazon MSK cluster."
          }
        ]
      },
      {
        "name": "vpc_config",
        "type": "object",
        "description": "Details of an Amazon VPC which has network connectivity to the Apache Kafka cluster.",
        "children": [
          {
            "name": "security_group_ids",
            "type": "array",
            "description": "The AWS security groups to associate with the elastic network interfaces in order to specify what the replicator has access to. If a security group is not specified, the default security group associated with the VPC is used."
          },
          {
            "name": "subnet_ids",
            "type": "array",
            "description": "The list of subnets to connect to in the virtual private cloud (VPC). AWS creates elastic network interfaces inside these subnets."
          }
        ]
      }
    ]
  },
  {
    "name": "replication_info_list",
    "type": "array",
    "description": "A list of replication configurations, where each configuration targets a given source cluster to target cluster replication flow.",
    "children": [
      {
        "name": "source_kafka_cluster_arn",
        "type": "string",
        "description": "Amazon Resource Name of the source Kafka cluster."
      },
      {
        "name": "target_kafka_cluster_arn",
        "type": "string",
        "description": "Amazon Resource Name of the target Kafka cluster."
      },
      {
        "name": "target_compression_type",
        "type": "string",
        "description": "The type of compression to use writing records to target Kafka cluster."
      },
      {
        "name": "topic_replication",
        "type": "object",
        "description": "Configuration relating to topic replication.",
        "children": [
          {
            "name": "topics_to_replicate",
            "type": "array",
            "description": "List of regular expression patterns indicating the topics to copy."
          },
          {
            "name": "topics_to_exclude",
            "type": "array",
            "description": "List of regular expression patterns indicating the topics that should not be replicated."
          },
          {
            "name": "copy_topic_configurations",
            "type": "boolean",
            "description": "Whether to periodically configure remote topics to match their corresponding upstream topics."
          },
          {
            "name": "copy_access_control_lists_for_topics",
            "type": "boolean",
            "description": "Whether to periodically configure remote topic ACLs to match their corresponding upstream topics."
          },
          {
            "name": "detect_and_copy_new_topics",
            "type": "boolean",
            "description": "Whether to periodically check for new topics and partitions."
          },
          {
            "name": "starting_position",
            "type": "object",
            "description": "Configuration for specifying the position in the topics to start replicating from.",
            "children": [
              {
                "name": "type",
                "type": "string",
                "description": "The type of replication starting position."
              }
            ]
          },
          {
            "name": "topic_name_configuration",
            "type": "object",
            "description": "Configuration for specifying replicated topic names should be the same as their corresponding upstream topics or prefixed with source cluster alias.",
            "children": [
              {
                "name": "type",
                "type": "string",
                "description": "The type of replicated topic name."
              }
            ]
          }
        ]
      },
      {
        "name": "consumer_group_replication",
        "type": "object",
        "description": "Configuration relating to consumer group replication.",
        "children": [
          {
            "name": "consumer_groups_to_replicate",
            "type": "array",
            "description": "List of regular expression patterns indicating the consumer groups to copy."
          },
          {
            "name": "consumer_groups_to_exclude",
            "type": "array",
            "description": "List of regular expression patterns indicating the consumer groups that should not be replicated."
          },
          {
            "name": "synchronise_consumer_group_offsets",
            "type": "boolean",
            "description": "Whether to periodically write the translated offsets to __consumer_offsets topic in target cluster."
          },
          {
            "name": "detect_and_copy_new_consumer_groups",
            "type": "boolean",
            "description": "Whether to periodically check for new consumer groups."
          }
        ]
      }
    ]
  },
  {
    "name": "service_execution_role_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the IAM role used by the replicator to access external resources."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "A collection of tags associated with a resource",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": ""
      },
      {
        "name": "value",
        "type": "string",
        "description": ""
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
    "name": "replicator_arn",
    "type": "string",
    "description": "Amazon Resource Name for the created replicator."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-msk-replicator.html"><code>AWS::MSK::Replicator</code></a>.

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
    <td><code>replicators</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="ReplicatorName, ReplicationInfoList, KafkaClusters, ServiceExecutionRoleArn, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>replicators</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>replicators</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>replicators_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>replicators</code></td>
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

Gets all properties from an individual <code>replicator</code>.
```sql
SELECT
  region,
  replicator_arn,
  replicator_name,
  current_version,
  description,
  kafka_clusters,
  replication_info_list,
  service_execution_role_arn,
  tags
FROM awscc.msk.replicators
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ replicator_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>replicators</code> in a region.
```sql
SELECT
  region,
  replicator_arn
FROM awscc.msk.replicators_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>replicator</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.msk.replicators (
  ReplicatorName,
  KafkaClusters,
  ReplicationInfoList,
  ServiceExecutionRoleArn,
  region
)
SELECT
  '{{ replicator_name }}',
  '{{ kafka_clusters }}',
  '{{ replication_info_list }}',
  '{{ service_execution_role_arn }}',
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
INSERT INTO awscc.msk.replicators (
  ReplicatorName,
  Description,
  KafkaClusters,
  ReplicationInfoList,
  ServiceExecutionRoleArn,
  Tags,
  region
)
SELECT
  '{{ replicator_name }}',
  '{{ description }}',
  '{{ kafka_clusters }}',
  '{{ replication_info_list }}',
  '{{ service_execution_role_arn }}',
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
  - name: replicator
    props:
      - name: replicator_name
        value: '{{ replicator_name }}'
      - name: description
        value: '{{ description }}'
      - name: kafka_clusters
        value:
          - amazon_msk_cluster:
              msk_cluster_arn: '{{ msk_cluster_arn }}'
            vpc_config:
              security_group_ids:
                - '{{ security_group_ids[0] }}'
              subnet_ids:
                - '{{ subnet_ids[0] }}'
      - name: replication_info_list
        value:
          - source_kafka_cluster_arn: '{{ source_kafka_cluster_arn }}'
            target_kafka_cluster_arn: '{{ target_kafka_cluster_arn }}'
            target_compression_type: '{{ target_compression_type }}'
            topic_replication:
              topics_to_replicate:
                - '{{ topics_to_replicate[0] }}'
              topics_to_exclude:
                - '{{ topics_to_exclude[0] }}'
              copy_topic_configurations: '{{ copy_topic_configurations }}'
              copy_access_control_lists_for_topics: '{{ copy_access_control_lists_for_topics }}'
              detect_and_copy_new_topics: '{{ detect_and_copy_new_topics }}'
              starting_position:
                type: '{{ type }}'
              topic_name_configuration:
                type: '{{ type }}'
            consumer_group_replication:
              consumer_groups_to_replicate:
                - '{{ consumer_groups_to_replicate[0] }}'
              consumer_groups_to_exclude:
                - '{{ consumer_groups_to_exclude[0] }}'
              synchronise_consumer_group_offsets: '{{ synchronise_consumer_group_offsets }}'
              detect_and_copy_new_consumer_groups: '{{ detect_and_copy_new_consumer_groups }}'
      - name: service_execution_role_arn
        value: '{{ service_execution_role_arn }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>replicator</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.msk.replicators
SET PatchDocument = string('{{ {
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ replicator_arn }}'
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
DELETE FROM awscc.msk.replicators
WHERE
  Identifier = '{{ replicator_arn }}' AND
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

To operate on the <code>replicators</code> resource, the following permissions are required:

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
ec2:DescribeSecurityGroups,
ec2:DescribeSubnets,
ec2:DescribeVpcs,
iam:CreateServiceLinkedRole,
iam:PassRole,
kafka:CreateReplicator,
kafka:CreateReplicatorReference,
kafka:DescribeClusterV2,
kafka:DescribeReplicator,
kafka:GetBootstrapBrokers,
kafka:ListTagsForResource,
kafka:TagResource
```

</TabItem>
<TabItem value="read">

```json
kafka:DescribeReplicator,
kafka:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
kafka:DescribeReplicator,
kafka:ListTagsForResource,
kafka:TagResource,
kafka:UntagResource,
kafka:UpdateReplicationInfo
```

</TabItem>
<TabItem value="delete">

```json
kafka:DeleteReplicator,
kafka:DescribeReplicator,
kafka:ListTagsForResource,
kafka:UntagResource
```

</TabItem>
<TabItem value="list">

```json
kafka:ListReplicators
```

</TabItem>
</Tabs>