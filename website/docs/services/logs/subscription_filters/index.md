---
title: subscription_filters
hide_title: false
hide_table_of_contents: false
keywords:
  - subscription_filters
  - logs
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the subscription_filters resource in the awscc logs service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>subscription_filter</code> resource or lists <code>subscription_filters</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>subscription_filters</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td><details><summary>The <code>AWS::Logs::SubscriptionFilter</code> resource specifies a subscription filter and associates it with the specified log group. Subscription filters allow you to subscribe to a real-time stream of log events and have them delivered to a specific destination. Currently, the supported destinations are:</summary>+  An Amazon Kinesis data stream belonging to the same account as the subscription filter, for same-account delivery.<br />+  A logical destination that belongs to a different account, for cross-account delivery.<br />+  An Amazon Kinesis Firehose delivery stream that belongs to the same account as the subscription filter, for same-account delivery.<br />+  An LAMlong function that belongs to the same account as the subscription filter, for same-account delivery.<br />There can be as many as two subscription filters associated with a log group.</details></td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.logs.subscription_filters" /></td></tr>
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
    "name": "filter_name",
    "type": "string",
    "description": "The name of the subscription filter."
  },
  {
    "name": "destination_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the destination."
  },
  {
    "name": "filter_pattern",
    "type": "string",
    "description": "The filtering expressions that restrict what gets delivered to the destination AWS resource. For more information about the filter pattern syntax, see <a href=\"https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntax.html\">Filter and Pattern Syntax</a>."
  },
  {
    "name": "log_group_name",
    "type": "string",
    "description": "The log group to associate with the subscription filter. All log events that are uploaded to this log group are filtered and delivered to the specified AWS resource if the filter pattern matches the log events."
  },
  {
    "name": "role_arn",
    "type": "string",
    "description": "The ARN of an IAM role that grants CWL permissions to deliver ingested log events to the destination stream. You don't need to provide the ARN when you are working with a logical destination for cross-account delivery."
  },
  {
    "name": "distribution",
    "type": "string",
    "description": "The method used to distribute log data to the destination, which can be either random or grouped by log stream."
  },
  {
    "name": "apply_on_transformed_logs",
    "type": "boolean",
    "description": "<details><summary>This parameter is valid only for log groups that have an active log transformer. For more information about log transformers, see <a href=\"https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutTransformer.html\">PutTransformer</a>.</summary>If this value is <code>true</code>, the subscription filter is applied on the transformed version of the log events instead of the original ingested log events.</details>"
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
    "name": "filter_name",
    "type": "string",
    "description": "The name of the subscription filter."
  },
  {
    "name": "log_group_name",
    "type": "string",
    "description": "The log group to associate with the subscription filter. All log events that are uploaded to this log group are filtered and delivered to the specified AWS resource if the filter pattern matches the log events."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-logs-subscriptionfilter.html"><code>AWS::Logs::SubscriptionFilter</code></a>.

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
    <td><code>subscription_filters</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="DestinationArn, FilterPattern, LogGroupName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>subscription_filters</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>subscription_filters</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>subscription_filters_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>subscription_filters</code></td>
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

Gets all properties from an individual <code>subscription_filter</code>.
```sql
SELECT
  region,
  filter_name,
  destination_arn,
  filter_pattern,
  log_group_name,
  role_arn,
  distribution,
  apply_on_transformed_logs
FROM awscc.logs.subscription_filters
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ filter_name }}|{{ log_group_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>subscription_filters</code> in a region.
```sql
SELECT
  region,
  filter_name,
  log_group_name
FROM awscc.logs.subscription_filters_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>subscription_filter</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.logs.subscription_filters (
  DestinationArn,
  FilterPattern,
  LogGroupName,
  region
)
SELECT
  '{{ destination_arn }}',
  '{{ filter_pattern }}',
  '{{ log_group_name }}',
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
INSERT INTO awscc.logs.subscription_filters (
  FilterName,
  DestinationArn,
  FilterPattern,
  LogGroupName,
  RoleArn,
  Distribution,
  ApplyOnTransformedLogs,
  region
)
SELECT
  '{{ filter_name }}',
  '{{ destination_arn }}',
  '{{ filter_pattern }}',
  '{{ log_group_name }}',
  '{{ role_arn }}',
  '{{ distribution }}',
  '{{ apply_on_transformed_logs }}',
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
  - name: subscription_filter
    props:
      - name: filter_name
        value: '{{ filter_name }}'
      - name: destination_arn
        value: '{{ destination_arn }}'
      - name: filter_pattern
        value: '{{ filter_pattern }}'
      - name: log_group_name
        value: '{{ log_group_name }}'
      - name: role_arn
        value: '{{ role_arn }}'
      - name: distribution
        value: '{{ distribution }}'
      - name: apply_on_transformed_logs
        value: '{{ apply_on_transformed_logs }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>subscription_filter</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.logs.subscription_filters
SET PatchDocument = string('{{ {
    "DestinationArn": destination_arn,
    "FilterPattern": filter_pattern,
    "RoleArn": role_arn,
    "Distribution": distribution,
    "ApplyOnTransformedLogs": apply_on_transformed_logs
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ filter_name }}|{{ log_group_name }}'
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
DELETE FROM awscc.logs.subscription_filters
WHERE
  Identifier = '{{ filter_name }}|{{ log_group_name }}' AND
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

To operate on the <code>subscription_filters</code> resource, the following permissions are required:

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
iam:PassRole,
logs:PutSubscriptionFilter,
logs:DescribeSubscriptionFilters
```

</TabItem>
<TabItem value="read">

```json
logs:DescribeSubscriptionFilters
```

</TabItem>
<TabItem value="update">

```json
iam:PassRole,
logs:PutSubscriptionFilter,
logs:DescribeSubscriptionFilters
```

</TabItem>
<TabItem value="delete">

```json
logs:DeleteSubscriptionFilter
```

</TabItem>
<TabItem value="list">

```json
logs:DescribeSubscriptionFilters
```

</TabItem>
</Tabs>