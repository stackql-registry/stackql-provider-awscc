---
title: endpoint_groups
hide_title: false
hide_table_of_contents: false
keywords:
  - endpoint_groups
  - globalaccelerator
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the endpoint_groups resource in the awscc globalaccelerator service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>endpoint_group</code> resource or lists <code>endpoint_groups</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>endpoint_groups</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::GlobalAccelerator::EndpointGroup</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.globalaccelerator.endpoint_groups" /></td></tr>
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
    "name": "listener_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the listener"
  },
  {
    "name": "endpoint_group_region",
    "type": "string",
    "description": "The name of the AWS Region where the endpoint group is located"
  },
  {
    "name": "endpoint_configurations",
    "type": "array",
    "description": "The list of endpoint objects.",
    "children": [
      {
        "name": "endpoint_id",
        "type": "string",
        "description": "Id of the endpoint. For Network/Application Load Balancer this value is the ARN.  For EIP, this value is the allocation ID.  For EC2 instances, this is the EC2 instance ID"
      },
      {
        "name": "attachment_arn",
        "type": "string",
        "description": "Attachment ARN that provides access control to the cross account endpoint. Not required for resources hosted in the same account as the endpoint group."
      },
      {
        "name": "weight",
        "type": "integer",
        "description": "The weight for the endpoint."
      },
      {
        "name": "client_ip_preservation_enabled",
        "type": "boolean",
        "description": "true if client ip should be preserved"
      }
    ]
  },
  {
    "name": "traffic_dial_percentage",
    "type": "number",
    "description": "The percentage of traffic to sent to an AWS Region"
  },
  {
    "name": "health_check_port",
    "type": "integer",
    "description": "The port that AWS Global Accelerator uses to check the health of endpoints in this endpoint group."
  },
  {
    "name": "health_check_protocol",
    "type": "string",
    "description": "The protocol that AWS Global Accelerator uses to check the health of endpoints in this endpoint group."
  },
  {
    "name": "health_check_path",
    "type": "string",
    "description": ""
  },
  {
    "name": "health_check_interval_seconds",
    "type": "integer",
    "description": "The time in seconds between each health check for an endpoint. Must be a value of 10 or 30"
  },
  {
    "name": "threshold_count",
    "type": "integer",
    "description": "The number of consecutive health checks required to set the state of the endpoint to unhealthy."
  },
  {
    "name": "endpoint_group_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the endpoint group"
  },
  {
    "name": "port_overrides",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "listener_port",
        "type": "integer",
        "description": "A network port number"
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
    "name": "endpoint_group_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the endpoint group"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-globalaccelerator-endpointgroup.html"><code>AWS::GlobalAccelerator::EndpointGroup</code></a>.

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
    <td><code>endpoint_groups</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="ListenerArn, EndpointGroupRegion, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>endpoint_groups</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>endpoint_groups</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>endpoint_groups_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>endpoint_groups</code></td>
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

Gets all properties from an individual <code>endpoint_group</code>.
```sql
SELECT
  region,
  listener_arn,
  endpoint_group_region,
  endpoint_configurations,
  traffic_dial_percentage,
  health_check_port,
  health_check_protocol,
  health_check_path,
  health_check_interval_seconds,
  threshold_count,
  endpoint_group_arn,
  port_overrides
FROM awscc.globalaccelerator.endpoint_groups
WHERE
  region = 'us-east-1' AND
  Identifier = '{{ endpoint_group_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>endpoint_groups</code> in a region.
```sql
SELECT
  region,
  endpoint_group_arn
FROM awscc.globalaccelerator.endpoint_groups_list_only
WHERE
  region = 'us-east-1';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>endpoint_group</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.globalaccelerator.endpoint_groups (
  ListenerArn,
  EndpointGroupRegion,
  region
)
SELECT
  '{{ listener_arn }}',
  '{{ endpoint_group_region }}',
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
INSERT INTO awscc.globalaccelerator.endpoint_groups (
  ListenerArn,
  EndpointGroupRegion,
  EndpointConfigurations,
  TrafficDialPercentage,
  HealthCheckPort,
  HealthCheckProtocol,
  HealthCheckPath,
  HealthCheckIntervalSeconds,
  ThresholdCount,
  PortOverrides,
  region
)
SELECT
  '{{ listener_arn }}',
  '{{ endpoint_group_region }}',
  '{{ endpoint_configurations }}',
  '{{ traffic_dial_percentage }}',
  '{{ health_check_port }}',
  '{{ health_check_protocol }}',
  '{{ health_check_path }}',
  '{{ health_check_interval_seconds }}',
  '{{ threshold_count }}',
  '{{ port_overrides }}',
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
  - name: endpoint_group
    props:
      - name: listener_arn
        value: '{{ listener_arn }}'
      - name: endpoint_group_region
        value: '{{ endpoint_group_region }}'
      - name: endpoint_configurations
        value:
          - endpoint_id: '{{ endpoint_id }}'
            attachment_arn: '{{ attachment_arn }}'
            weight: '{{ weight }}'
            client_ip_preservation_enabled: '{{ client_ip_preservation_enabled }}'
      - name: traffic_dial_percentage
        value: null
      - name: health_check_port
        value: '{{ health_check_port }}'
      - name: health_check_protocol
        value: '{{ health_check_protocol }}'
      - name: health_check_path
        value: '{{ health_check_path }}'
      - name: health_check_interval_seconds
        value: '{{ health_check_interval_seconds }}'
      - name: threshold_count
        value: '{{ threshold_count }}'
      - name: port_overrides
        value:
          - listener_port: '{{ listener_port }}'
            endpoint_port: null`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>endpoint_group</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.globalaccelerator.endpoint_groups
SET PatchDocument = string('{{ {
    "EndpointConfigurations": endpoint_configurations,
    "TrafficDialPercentage": traffic_dial_percentage,
    "HealthCheckPort": health_check_port,
    "HealthCheckProtocol": health_check_protocol,
    "HealthCheckPath": health_check_path,
    "HealthCheckIntervalSeconds": health_check_interval_seconds,
    "ThresholdCount": threshold_count,
    "PortOverrides": port_overrides
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ endpoint_group_arn }}'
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
DELETE FROM awscc.globalaccelerator.endpoint_groups
WHERE
  Identifier = '{{ endpoint_group_arn }}' AND
  region = 'us-east-1'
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

To operate on the <code>endpoint_groups</code> resource, the following permissions are required:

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
globalaccelerator:CreateEndpointGroup,
globalaccelerator:DescribeEndpointGroup,
globalaccelerator:DescribeAccelerator,
globalaccelerator:DescribeListener,
globalaccelerator:ListAccelerators,
globalaccelerator:ListListeners
```

</TabItem>
<TabItem value="read">

```json
globalaccelerator:DescribeEndpointGroup
```

</TabItem>
<TabItem value="update">

```json
globalaccelerator:UpdateEndpointGroup,
globalaccelerator:DescribeEndpointGroup,
globalaccelerator:DescribeListener,
globalaccelerator:DescribeAccelerator
```

</TabItem>
<TabItem value="delete">

```json
globalaccelerator:DeleteEndpointGroup,
globalaccelerator:DescribeEndpointGroup,
globalaccelerator:DescribeAccelerator
```

</TabItem>
<TabItem value="list">

```json
globalaccelerator:ListEndpointGroups
```

</TabItem>
</Tabs>