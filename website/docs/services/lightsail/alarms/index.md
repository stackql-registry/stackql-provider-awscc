---
title: alarms
hide_title: false
hide_table_of_contents: false
keywords:
  - alarms
  - lightsail
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the alarms resource in the awscc lightsail service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>alarm</code> resource or lists <code>alarms</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>alarms</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Lightsail::Alarm</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.lightsail.alarms" /></td></tr>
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
    "name": "alarm_name",
    "type": "string",
    "description": "The name for the alarm. Specify the name of an existing alarm to update, and overwrite the previous configuration of the alarm."
  },
  {
    "name": "monitored_resource_name",
    "type": "string",
    "description": "The name of the Lightsail resource that the alarm monitors."
  },
  {
    "name": "metric_name",
    "type": "string",
    "description": "The name of the metric to associate with the alarm."
  },
  {
    "name": "comparison_operator",
    "type": "string",
    "description": "The arithmetic operation to use when comparing the specified statistic to the threshold. The specified statistic value is used as the first operand."
  },
  {
    "name": "contact_protocols",
    "type": "array",
    "description": "The contact protocols to use for the alarm, such as Email, SMS (text messaging), or both."
  },
  {
    "name": "alarm_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "datapoints_to_alarm",
    "type": "integer",
    "description": "The number of data points that must be not within the specified threshold to trigger the alarm. If you are setting an \"M out of N\" alarm, this value (datapointsToAlarm) is the M."
  },
  {
    "name": "evaluation_periods",
    "type": "integer",
    "description": "The number of most recent periods over which data is compared to the specified threshold. If you are setting an \"M out of N\" alarm, this value (evaluationPeriods) is the N."
  },
  {
    "name": "notification_enabled",
    "type": "boolean",
    "description": "Indicates whether the alarm is enabled. Notifications are enabled by default if you don't specify this parameter."
  },
  {
    "name": "notification_triggers",
    "type": "array",
    "description": "The alarm states that trigger a notification."
  },
  {
    "name": "threshold",
    "type": "number",
    "description": "The value against which the specified statistic is compared."
  },
  {
    "name": "treat_missing_data",
    "type": "string",
    "description": "Sets how this alarm will handle missing data points."
  },
  {
    "name": "state",
    "type": "string",
    "description": "The current state of the alarm."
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
    "name": "alarm_name",
    "type": "string",
    "description": "The name for the alarm. Specify the name of an existing alarm to update, and overwrite the previous configuration of the alarm."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-lightsail-alarm.html"><code>AWS::Lightsail::Alarm</code></a>.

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
    <td><code>alarms</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="AlarmName, MonitoredResourceName, MetricName, ComparisonOperator, EvaluationPeriods, Threshold, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>alarms</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>alarms</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>alarms_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>alarms</code></td>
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

Gets all properties from an individual <code>alarm</code>.
```sql
SELECT
  region,
  alarm_name,
  monitored_resource_name,
  metric_name,
  comparison_operator,
  contact_protocols,
  alarm_arn,
  datapoints_to_alarm,
  evaluation_periods,
  notification_enabled,
  notification_triggers,
  threshold,
  treat_missing_data,
  state
FROM awscc.lightsail.alarms
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ alarm_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>alarms</code> in a region.
```sql
SELECT
  region,
  alarm_name
FROM awscc.lightsail.alarms_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>alarm</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.lightsail.alarms (
  AlarmName,
  MonitoredResourceName,
  MetricName,
  ComparisonOperator,
  EvaluationPeriods,
  Threshold,
  region
)
SELECT
  '{{ alarm_name }}',
  '{{ monitored_resource_name }}',
  '{{ metric_name }}',
  '{{ comparison_operator }}',
  '{{ evaluation_periods }}',
  '{{ threshold }}',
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
INSERT INTO awscc.lightsail.alarms (
  AlarmName,
  MonitoredResourceName,
  MetricName,
  ComparisonOperator,
  ContactProtocols,
  DatapointsToAlarm,
  EvaluationPeriods,
  NotificationEnabled,
  NotificationTriggers,
  Threshold,
  TreatMissingData,
  region
)
SELECT
  '{{ alarm_name }}',
  '{{ monitored_resource_name }}',
  '{{ metric_name }}',
  '{{ comparison_operator }}',
  '{{ contact_protocols }}',
  '{{ datapoints_to_alarm }}',
  '{{ evaluation_periods }}',
  '{{ notification_enabled }}',
  '{{ notification_triggers }}',
  '{{ threshold }}',
  '{{ treat_missing_data }}',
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
  - name: alarm
    props:
      - name: alarm_name
        value: '{{ alarm_name }}'
      - name: monitored_resource_name
        value: '{{ monitored_resource_name }}'
      - name: metric_name
        value: '{{ metric_name }}'
      - name: comparison_operator
        value: '{{ comparison_operator }}'
      - name: contact_protocols
        value:
          - '{{ contact_protocols[0] }}'
      - name: datapoints_to_alarm
        value: '{{ datapoints_to_alarm }}'
      - name: evaluation_periods
        value: '{{ evaluation_periods }}'
      - name: notification_enabled
        value: '{{ notification_enabled }}'
      - name: notification_triggers
        value:
          - '{{ notification_triggers[0] }}'
      - name: threshold
        value: null
      - name: treat_missing_data
        value: '{{ treat_missing_data }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>alarm</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.lightsail.alarms
SET PatchDocument = string('{{ {
    "ComparisonOperator": comparison_operator,
    "ContactProtocols": contact_protocols,
    "DatapointsToAlarm": datapoints_to_alarm,
    "EvaluationPeriods": evaluation_periods,
    "NotificationEnabled": notification_enabled,
    "NotificationTriggers": notification_triggers,
    "Threshold": threshold,
    "TreatMissingData": treat_missing_data
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ alarm_name }}'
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
DELETE FROM awscc.lightsail.alarms
WHERE
  Identifier = '{{ alarm_name }}' AND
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

To operate on the <code>alarms</code> resource, the following permissions are required:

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
lightsail:PutAlarm,
lightsail:GetAlarms
```

</TabItem>
<TabItem value="read">

```json
lightsail:GetAlarms
```

</TabItem>
<TabItem value="update">

```json
lightsail:PutAlarm,
lightsail:GetAlarms
```

</TabItem>
<TabItem value="delete">

```json
lightsail:DeleteAlarm,
lightsail:GetAlarms
```

</TabItem>
<TabItem value="list">

```json
lightsail:GetAlarms
```

</TabItem>
</Tabs>