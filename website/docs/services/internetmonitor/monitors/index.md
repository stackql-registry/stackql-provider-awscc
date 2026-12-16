---
title: monitors
hide_title: false
hide_table_of_contents: false
keywords:
  - monitors
  - internetmonitor
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitors resource in the awscc internetmonitor service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>monitor</code> resource or lists <code>monitors</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>monitors</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Represents a monitor, which defines the monitoring boundaries for measurements that Internet Monitor publishes information about for an application</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.internetmonitor.monitors" /></td></tr>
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
    "name": "created_at",
    "type": "string",
    "description": "The date value in ISO 8601 format. The timezone is always UTC. (YYYY-MM-DDThh:mm:ssZ)"
  },
  {
    "name": "monitor_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "monitor_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "linked_account_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "include_linked_accounts",
    "type": "boolean",
    "description": ""
  },
  {
    "name": "processing_status",
    "type": "string",
    "description": ""
  },
  {
    "name": "processing_status_info",
    "type": "string",
    "description": ""
  },
  {
    "name": "resources",
    "type": "array",
    "description": ""
  },
  {
    "name": "resources_to_add",
    "type": "array",
    "description": ""
  },
  {
    "name": "resources_to_remove",
    "type": "array",
    "description": ""
  },
  {
    "name": "status",
    "type": "string",
    "description": ""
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
    "name": "max_city_networks_to_monitor",
    "type": "integer",
    "description": ""
  },
  {
    "name": "traffic_percentage_to_monitor",
    "type": "integer",
    "description": ""
  },
  {
    "name": "internet_measurements_log_delivery",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "s3_config",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "bucket_name",
            "type": "string",
            "description": ""
          },
          {
            "name": "bucket_prefix",
            "type": "string",
            "description": ""
          },
          {
            "name": "log_delivery_status",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "health_events_config",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "availability_score_threshold",
        "type": "number",
        "description": ""
      },
      {
        "name": "performance_score_threshold",
        "type": "number",
        "description": ""
      },
      {
        "name": "availability_local_health_events_config",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "status",
            "type": "string",
            "description": ""
          },
          {
            "name": "health_score_threshold",
            "type": "number",
            "description": ""
          },
          {
            "name": "min_traffic_impact",
            "type": "number",
            "description": ""
          }
        ]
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
    "name": "monitor_name",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-internetmonitor-monitor.html"><code>AWS::InternetMonitor::Monitor</code></a>.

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
    <td><code>monitors</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="MonitorName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>monitors</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>monitors</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>monitors_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>monitors</code></td>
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

Gets all properties from an individual <code>monitor</code>.
```sql
SELECT
  region,
  created_at,
  modified_at,
  monitor_arn,
  monitor_name,
  linked_account_id,
  include_linked_accounts,
  processing_status,
  processing_status_info,
  resources,
  resources_to_add,
  resources_to_remove,
  status,
  tags,
  max_city_networks_to_monitor,
  traffic_percentage_to_monitor,
  internet_measurements_log_delivery,
  health_events_config
FROM awscc.internetmonitor.monitors
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ monitor_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>monitors</code> in a region.
```sql
SELECT
  region,
  monitor_name
FROM awscc.internetmonitor.monitors_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>monitor</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.internetmonitor.monitors (
  MonitorName,
  region
)
SELECT
  '{{ monitor_name }}',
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
INSERT INTO awscc.internetmonitor.monitors (
  MonitorName,
  LinkedAccountId,
  IncludeLinkedAccounts,
  Resources,
  ResourcesToAdd,
  ResourcesToRemove,
  Status,
  Tags,
  MaxCityNetworksToMonitor,
  TrafficPercentageToMonitor,
  InternetMeasurementsLogDelivery,
  HealthEventsConfig,
  region
)
SELECT
  '{{ monitor_name }}',
  '{{ linked_account_id }}',
  '{{ include_linked_accounts }}',
  '{{ resources }}',
  '{{ resources_to_add }}',
  '{{ resources_to_remove }}',
  '{{ status }}',
  '{{ tags }}',
  '{{ max_city_networks_to_monitor }}',
  '{{ traffic_percentage_to_monitor }}',
  '{{ internet_measurements_log_delivery }}',
  '{{ health_events_config }}',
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
  - name: monitor
    props:
      - name: monitor_name
        value: '{{ monitor_name }}'
      - name: linked_account_id
        value: '{{ linked_account_id }}'
      - name: include_linked_accounts
        value: '{{ include_linked_accounts }}'
      - name: resources
        value:
          - '{{ resources[0] }}'
      - name: resources_to_add
        value:
          - '{{ resources_to_add[0] }}'
      - name: resources_to_remove
        value:
          - '{{ resources_to_remove[0] }}'
      - name: status
        value: '{{ status }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: max_city_networks_to_monitor
        value: '{{ max_city_networks_to_monitor }}'
      - name: traffic_percentage_to_monitor
        value: '{{ traffic_percentage_to_monitor }}'
      - name: internet_measurements_log_delivery
        value:
          s3_config:
            bucket_name: '{{ bucket_name }}'
            bucket_prefix: '{{ bucket_prefix }}'
            log_delivery_status: '{{ log_delivery_status }}'
      - name: health_events_config
        value:
          availability_score_threshold: null
          performance_score_threshold: null
          availability_local_health_events_config:
            status: '{{ status }}'
            health_score_threshold: null
            min_traffic_impact: null
          performance_local_health_events_config: null`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>monitor</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.internetmonitor.monitors
SET PatchDocument = string('{{ {
    "LinkedAccountId": linked_account_id,
    "IncludeLinkedAccounts": include_linked_accounts,
    "Resources": resources,
    "ResourcesToAdd": resources_to_add,
    "ResourcesToRemove": resources_to_remove,
    "Status": status,
    "Tags": tags,
    "MaxCityNetworksToMonitor": max_city_networks_to_monitor,
    "TrafficPercentageToMonitor": traffic_percentage_to_monitor,
    "InternetMeasurementsLogDelivery": internet_measurements_log_delivery,
    "HealthEventsConfig": health_events_config
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ monitor_name }}'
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
DELETE FROM awscc.internetmonitor.monitors
WHERE
  Identifier = '{{ monitor_name }}' AND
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

To operate on the <code>monitors</code> resource, the following permissions are required:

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
internetmonitor:CreateMonitor,
internetmonitor:GetMonitor,
internetmonitor:TagResource,
internetmonitor:UntagResource,
logs:CreateLogDelivery,
logs:GetLogDelivery,
s3:GetBucketPolicy,
s3:PutBucketPolicy,
s3:ListBucket,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
internetmonitor:GetMonitor,
internetmonitor:ListTagsForResource,
logs:GetLogDelivery
```

</TabItem>
<TabItem value="update">

```json
internetmonitor:CreateMonitor,
internetmonitor:GetMonitor,
internetmonitor:UpdateMonitor,
internetmonitor:TagResource,
internetmonitor:UntagResource,
logs:CreateLogDelivery,
logs:GetLogDelivery,
logs:UpdateLogDelivery,
logs:DeleteLogDelivery,
logs:ListLogDeliveries,
s3:GetBucketPolicy,
s3:PutBucketPolicy,
s3:ListBucket,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
internetmonitor:UpdateMonitor,
internetmonitor:DeleteMonitor,
internetmonitor:GetMonitor,
logs:DeleteLogDelivery
```

</TabItem>
<TabItem value="list">

```json
internetmonitor:ListMonitors,
internetmonitor:GetMonitor,
internetmonitor:ListTagsForResource,
logs:GetLogDelivery
```

</TabItem>
</Tabs>