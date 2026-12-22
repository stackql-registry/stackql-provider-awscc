---
title: dataflow_endpoint_groups
hide_title: false
hide_table_of_contents: false
keywords:
  - dataflow_endpoint_groups
  - groundstation
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the dataflow_endpoint_groups resource in the awscc groundstation service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>dataflow_endpoint_group</code> resource or lists <code>dataflow_endpoint_groups</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>dataflow_endpoint_groups</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>AWS Ground Station DataflowEndpointGroup schema for CloudFormation</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.groundstation.dataflow_endpoint_groups" /></td></tr>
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
    "name": "id",
    "type": "string",
    "description": ""
  },
  {
    "name": "arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "endpoint_details",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "security_details",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "subnet_ids",
            "type": "array",
            "description": ""
          },
          {
            "name": "security_group_ids",
            "type": "array",
            "description": ""
          },
          {
            "name": "role_arn",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "endpoint",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "name",
            "type": "string",
            "description": ""
          },
          {
            "name": "address",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "name",
                "type": "string",
                "description": ""
              },
              {
                "name": "port",
                "type": "integer",
                "description": ""
              }
            ]
          },
          {
            "name": "mtu",
            "type": "integer",
            "description": ""
          }
        ]
      },
      {
        "name": "aws_ground_station_agent_endpoint",
        "type": "object",
        "description": "Information about AwsGroundStationAgentEndpoint.",
        "children": [
          {
            "name": "name",
            "type": "string",
            "description": ""
          },
          {
            "name": "egress_address",
            "type": "object",
            "description": "Egress address of AgentEndpoint with an optional mtu.",
            "children": [
              {
                "name": "socket_address",
                "type": "object",
                "description": ""
              },
              {
                "name": "mtu",
                "type": "integer",
                "description": "Maximum transmission unit (MTU) size in bytes of a dataflow endpoint."
              }
            ]
          },
          {
            "name": "ingress_address",
            "type": "object",
            "description": "Ingress address of AgentEndpoint with a port range and an optional mtu.",
            "children": [
              {
                "name": "socket_address",
                "type": "object",
                "description": "A socket address with a port range."
              },
              {
                "name": "mtu",
                "type": "integer",
                "description": "Maximum transmission unit (MTU) size in bytes of a dataflow endpoint."
              }
            ]
          },
          {
            "name": "agent_status",
            "type": "string",
            "description": "The status of AgentEndpoint."
          },
          {
            "name": "audit_results",
            "type": "string",
            "description": "The results of the audit."
          }
        ]
      }
    ]
  },
  {
    "name": "contact_pre_pass_duration_seconds",
    "type": "integer",
    "description": "Amount of time, in seconds, before a contact starts that the Ground Station Dataflow Endpoint Group will be in a PREPASS state. A Ground Station Dataflow Endpoint Group State Change event will be emitted when the Dataflow Endpoint Group enters and exits the PREPASS state."
  },
  {
    "name": "contact_post_pass_duration_seconds",
    "type": "integer",
    "description": "Amount of time, in seconds, after a contact ends that the Ground Station Dataflow Endpoint Group will be in a POSTPASS state. A Ground Station Dataflow Endpoint Group State Change event will be emitted when the Dataflow Endpoint Group enters and exits the POSTPASS state."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "",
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
    "name": "id",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-groundstation-dataflowendpointgroup.html"><code>AWS::GroundStation::DataflowEndpointGroup</code></a>.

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
    <td><code>dataflow_endpoint_groups</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="EndpointDetails, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>dataflow_endpoint_groups</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>dataflow_endpoint_groups</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>dataflow_endpoint_groups_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>dataflow_endpoint_groups</code></td>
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

Gets all properties from an individual <code>dataflow_endpoint_group</code>.
```sql
SELECT
  region,
  id,
  arn,
  endpoint_details,
  contact_pre_pass_duration_seconds,
  contact_post_pass_duration_seconds,
  tags
FROM awscc.groundstation.dataflow_endpoint_groups
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>dataflow_endpoint_groups</code> in a region.
```sql
SELECT
  region,
  id
FROM awscc.groundstation.dataflow_endpoint_groups_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>dataflow_endpoint_group</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.groundstation.dataflow_endpoint_groups (
  EndpointDetails,
  region
)
SELECT
  '{{ endpoint_details }}',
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
INSERT INTO awscc.groundstation.dataflow_endpoint_groups (
  EndpointDetails,
  ContactPrePassDurationSeconds,
  ContactPostPassDurationSeconds,
  Tags,
  region
)
SELECT
  '{{ endpoint_details }}',
  '{{ contact_pre_pass_duration_seconds }}',
  '{{ contact_post_pass_duration_seconds }}',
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
  - name: dataflow_endpoint_group
    props:
      - name: endpoint_details
        value:
          - security_details:
              subnet_ids:
                - '{{ subnet_ids[0] }}'
              security_group_ids:
                - '{{ security_group_ids[0] }}'
              role_arn: '{{ role_arn }}'
            endpoint:
              name: '{{ name }}'
              address:
                name: '{{ name }}'
                port: '{{ port }}'
              mtu: '{{ mtu }}'
            aws_ground_station_agent_endpoint:
              name: '{{ name }}'
              egress_address:
                socket_address: null
                mtu: '{{ mtu }}'
              ingress_address:
                socket_address:
                  name: '{{ name }}'
                  port_range:
                    minimum: '{{ minimum }}'
                    maximum: '{{ maximum }}'
                mtu: '{{ mtu }}'
              agent_status: '{{ agent_status }}'
              audit_results: '{{ audit_results }}'
      - name: contact_pre_pass_duration_seconds
        value: '{{ contact_pre_pass_duration_seconds }}'
      - name: contact_post_pass_duration_seconds
        value: '{{ contact_post_pass_duration_seconds }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>dataflow_endpoint_group</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.groundstation.dataflow_endpoint_groups
SET PatchDocument = string('{{ {
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ id }}'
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
DELETE FROM awscc.groundstation.dataflow_endpoint_groups
WHERE
  Identifier = '{{ id }}' AND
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

To operate on the <code>dataflow_endpoint_groups</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Update', value: 'update', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
groundstation:CreateDataflowEndpointGroup,
groundstation:GetDataflowEndpointGroup,
groundstation:TagResource,
iam:PassRole,
ec2:describeAddresses,
ec2:describeNetworkInterfaces,
iam:createServiceLinkedRole
```

</TabItem>
<TabItem value="update">

```json
groundstation:ListTagsForResource,
groundstation:TagResource,
groundstation:UntagResource
```

</TabItem>
<TabItem value="read">

```json
groundstation:GetDataflowEndpointGroup,
groundstation:ListTagsForResource
```

</TabItem>
<TabItem value="delete">

```json
groundstation:DeleteDataflowEndpointGroup,
groundstation:GetDataflowEndpointGroup
```

</TabItem>
<TabItem value="list">

```json
groundstation:ListDataflowEndpointGroups
```

</TabItem>
</Tabs>