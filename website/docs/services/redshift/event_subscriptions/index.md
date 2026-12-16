---
title: event_subscriptions
hide_title: false
hide_table_of_contents: false
keywords:
  - event_subscriptions
  - redshift
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the event_subscriptions resource in the awscc redshift service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>event_subscription</code> resource or lists <code>event_subscriptions</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>event_subscriptions</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The <code>AWS::Redshift::EventSubscription</code> resource creates an Amazon Redshift Event Subscription.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.redshift.event_subscriptions" /></td></tr>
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
    "name": "status",
    "type": "string",
    "description": "The status of the Amazon Redshift event notification subscription."
  },
  {
    "name": "cust_subscription_id",
    "type": "string",
    "description": "The name of the Amazon Redshift event notification subscription."
  },
  {
    "name": "event_categories_list",
    "type": "array",
    "description": "The list of Amazon Redshift event categories specified in the event notification subscription."
  },
  {
    "name": "source_type",
    "type": "string",
    "description": "The type of source that will be generating the events."
  },
  {
    "name": "event_categories",
    "type": "array",
    "description": "Specifies the Amazon Redshift event categories to be published by the event notification subscription."
  },
  {
    "name": "enabled",
    "type": "boolean",
    "description": "A boolean value; set to true to activate the subscription, and set to false to create the subscription but not activate it."
  },
  {
    "name": "severity",
    "type": "string",
    "description": "Specifies the Amazon Redshift event severity to be published by the event notification subscription."
  },
  {
    "name": "subscription_name",
    "type": "string",
    "description": "The name of the Amazon Redshift event notification subscription"
  },
  {
    "name": "source_ids",
    "type": "array",
    "description": "A list of one or more identifiers of Amazon Redshift source objects."
  },
  {
    "name": "customer_aws_id",
    "type": "string",
    "description": "The AWS account associated with the Amazon Redshift event notification subscription."
  },
  {
    "name": "source_ids_list",
    "type": "array",
    "description": "A list of the sources that publish events to the Amazon Redshift event notification subscription."
  },
  {
    "name": "sns_topic_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the Amazon SNS topic used to transmit the event notifications."
  },
  {
    "name": "subscription_creation_time",
    "type": "string",
    "description": "The date and time the Amazon Redshift event notification subscription was created."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource.",
    "children": [
      {
        "name": "value",
        "type": "string",
        "description": "The value for the tag. You can specify a value that is 0 to 256 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      },
      {
        "name": "key",
        "type": "string",
        "description": "The key name of the tag. You can specify a value that is 1 to 128 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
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
    "name": "subscription_name",
    "type": "string",
    "description": "The name of the Amazon Redshift event notification subscription"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-redshift-eventsubscription.html"><code>AWS::Redshift::EventSubscription</code></a>.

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
    <td><code>event_subscriptions</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="SubscriptionName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>event_subscriptions</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>event_subscriptions</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>event_subscriptions_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>event_subscriptions</code></td>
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

Gets all properties from an individual <code>event_subscription</code>.
```sql
SELECT
  region,
  status,
  cust_subscription_id,
  event_categories_list,
  source_type,
  event_categories,
  enabled,
  severity,
  subscription_name,
  source_ids,
  customer_aws_id,
  source_ids_list,
  sns_topic_arn,
  subscription_creation_time,
  tags
FROM awscc.redshift.event_subscriptions
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ subscription_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>event_subscriptions</code> in a region.
```sql
SELECT
  region,
  subscription_name
FROM awscc.redshift.event_subscriptions_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>event_subscription</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.redshift.event_subscriptions (
  SubscriptionName,
  region
)
SELECT
  '{{ subscription_name }}',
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
INSERT INTO awscc.redshift.event_subscriptions (
  SourceType,
  EventCategories,
  Enabled,
  Severity,
  SubscriptionName,
  SourceIds,
  SnsTopicArn,
  Tags,
  region
)
SELECT
  '{{ source_type }}',
  '{{ event_categories }}',
  '{{ enabled }}',
  '{{ severity }}',
  '{{ subscription_name }}',
  '{{ source_ids }}',
  '{{ sns_topic_arn }}',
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
  - name: event_subscription
    props:
      - name: source_type
        value: '{{ source_type }}'
      - name: event_categories
        value:
          - '{{ event_categories[0] }}'
      - name: enabled
        value: '{{ enabled }}'
      - name: severity
        value: '{{ severity }}'
      - name: subscription_name
        value: '{{ subscription_name }}'
      - name: source_ids
        value:
          - '{{ source_ids[0] }}'
      - name: sns_topic_arn
        value: '{{ sns_topic_arn }}'
      - name: tags
        value:
          - value: '{{ value }}'
            key: '{{ key }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>event_subscription</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.redshift.event_subscriptions
SET PatchDocument = string('{{ {
    "SourceType": source_type,
    "EventCategories": event_categories,
    "Enabled": enabled,
    "Severity": severity,
    "SourceIds": source_ids,
    "SnsTopicArn": sns_topic_arn,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ subscription_name }}'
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
DELETE FROM awscc.redshift.event_subscriptions
WHERE
  Identifier = '{{ subscription_name }}' AND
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

To operate on the <code>event_subscriptions</code> resource, the following permissions are required:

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
redshift:DescribeEventSubscriptions,
redshift:DescribeTags
```

</TabItem>
<TabItem value="create">

```json
redshift:CreateEventSubscription,
redshift:CreateTags,
redshift:DescribeTags,
redshift:DescribeEventSubscriptions
```

</TabItem>
<TabItem value="update">

```json
redshift:ModifyEventSubscription,
redshift:CreateTags,
redshift:DescribeTags,
redshift:DescribeEventSubscriptions,
redshift:DeleteTags
```

</TabItem>
<TabItem value="list">

```json
redshift:DescribeTags,
redshift:DescribeEventSubscriptions
```

</TabItem>
<TabItem value="delete">

```json
redshift:DescribeEventSubscriptions,
redshift:DeleteEventSubscription,
redshift:DescribeTags,
redshift:DeleteTags
```

</TabItem>
</Tabs>