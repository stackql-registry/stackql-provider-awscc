---
title: scheduled_actions
hide_title: false
hide_table_of_contents: false
keywords:
  - scheduled_actions
  - redshift
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the scheduled_actions resource in the awscc redshift service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>scheduled_action</code> resource or lists <code>scheduled_actions</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>scheduled_actions</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The <code>AWS::Redshift::ScheduledAction</code> resource creates an Amazon Redshift Scheduled Action.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.redshift.scheduled_actions" /></td></tr>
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
    "name": "scheduled_action_description",
    "type": "string",
    "description": "The description of the scheduled action."
  },
  {
    "name": "scheduled_action_name",
    "type": "string",
    "description": "The name of the scheduled action. The name must be unique within an account."
  },
  {
    "name": "end_time",
    "type": "string",
    "description": "The end time in UTC of the scheduled action. After this time, the scheduled action does not trigger."
  },
  {
    "name": "state",
    "type": "string",
    "description": "The state of the scheduled action."
  },
  {
    "name": "schedule",
    "type": "string",
    "description": "The schedule in <code>at( )</code> or <code>cron( )</code> format."
  },
  {
    "name": "iam_role",
    "type": "string",
    "description": "The IAM role to assume to run the target action."
  },
  {
    "name": "enable",
    "type": "boolean",
    "description": "If true, the schedule is enabled. If false, the scheduled action does not trigger."
  },
  {
    "name": "target_action",
    "type": "object",
    "description": "A JSON format string of the Amazon Redshift API operation with input parameters."
  },
  {
    "name": "next_invocations",
    "type": "array",
    "description": "List of times when the scheduled action will run."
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
    "name": "scheduled_action_name",
    "type": "string",
    "description": "The name of the scheduled action. The name must be unique within an account."
  },
  {
    "name": "schedule",
    "type": "string",
    "description": "The schedule in <code>at( )</code> or <code>cron( )</code> format."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-redshift-scheduledaction.html"><code>AWS::Redshift::ScheduledAction</code></a>.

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
    <td><code>scheduled_actions</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="ScheduledActionName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>scheduled_actions</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>scheduled_actions</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>scheduled_actions_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>scheduled_actions</code></td>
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

Gets all properties from an individual <code>scheduled_action</code>.
```sql
SELECT
  region,
  scheduled_action_description,
  scheduled_action_name,
  end_time,
  state,
  schedule,
  iam_role,
  start_time,
  enable,
  target_action,
  next_invocations
FROM awscc.redshift.scheduled_actions
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ scheduled_action_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>scheduled_actions</code> in a region.
```sql
SELECT
  region,
  scheduled_action_name
FROM awscc.redshift.scheduled_actions_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>scheduled_action</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.redshift.scheduled_actions (
  ScheduledActionName,
  region
)
SELECT
  '{{ scheduled_action_name }}',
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
INSERT INTO awscc.redshift.scheduled_actions (
  ScheduledActionDescription,
  ScheduledActionName,
  EndTime,
  Schedule,
  IamRole,
  StartTime,
  Enable,
  TargetAction,
  region
)
SELECT
  '{{ scheduled_action_description }}',
  '{{ scheduled_action_name }}',
  '{{ end_time }}',
  '{{ schedule }}',
  '{{ iam_role }}',
  '{{ start_time }}',
  '{{ enable }}',
  '{{ target_action }}',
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
  - name: scheduled_action
    props:
      - name: scheduled_action_description
        value: '{{ scheduled_action_description }}'
      - name: scheduled_action_name
        value: '{{ scheduled_action_name }}'
      - name: end_time
        value: '{{ end_time }}'
      - name: schedule
        value: '{{ schedule }}'
      - name: iam_role
        value: '{{ iam_role }}'
      - name: start_time
        value: null
      - name: enable
        value: '{{ enable }}'
      - name: target_action
        value: {}`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>scheduled_action</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.redshift.scheduled_actions
SET PatchDocument = string('{{ {
    "ScheduledActionDescription": scheduled_action_description,
    "EndTime": end_time,
    "Schedule": schedule,
    "IamRole": iam_role,
    "StartTime": start_time,
    "Enable": enable,
    "TargetAction": target_action
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ scheduled_action_name }}'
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
DELETE FROM awscc.redshift.scheduled_actions
WHERE
  Identifier = '{{ scheduled_action_name }}' AND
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

To operate on the <code>scheduled_actions</code> resource, the following permissions are required:

<Tabs
    defaultValue="read"
    values={[
      { label: 'Read', value: 'read', },
      { label: 'Create', value: 'create', },
      { label: 'Update', value: 'update', },
      { label: 'List', value: 'list', },
      { label: 'Delete', value: 'delete', },
    ]
}>
<TabItem value="read">

```json
redshift:DescribeScheduledActions,
redshift:DescribeTags
```

</TabItem>
<TabItem value="create">

```json
redshift:CreateScheduledAction,
redshift:DescribeScheduledActions,
redshift:DescribeTags,
redshift:PauseCluster,
redshift:ResumeCluster,
redshift:ResizeCluster,
iam:PassRole
```

</TabItem>
<TabItem value="update">

```json
redshift:DescribeScheduledActions,
redshift:ModifyScheduledAction,
redshift:PauseCluster,
redshift:ResumeCluster,
redshift:ResizeCluster,
redshift:DescribeTags,
iam:PassRole
```

</TabItem>
<TabItem value="list">

```json
redshift:DescribeTags,
redshift:DescribeScheduledActions
```

</TabItem>
<TabItem value="delete">

```json
redshift:DescribeTags,
redshift:DescribeScheduledActions,
redshift:DeleteScheduledAction
```

</TabItem>
</Tabs>