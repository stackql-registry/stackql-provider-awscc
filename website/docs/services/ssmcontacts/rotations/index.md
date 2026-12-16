---
title: rotations
hide_title: false
hide_table_of_contents: false
keywords:
  - rotations
  - ssmcontacts
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the rotations resource in the awscc ssmcontacts service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>rotation</code> resource or lists <code>rotations</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>rotations</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::SSMContacts::Rotation.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.ssmcontacts.rotations" /></td></tr>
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
    "name": "name",
    "type": "string",
    "description": "Name of the Rotation"
  },
  {
    "name": "contact_ids",
    "type": "array",
    "description": "Members of the rotation"
  },
  {
    "name": "start_time",
    "type": "string",
    "description": "Start time of the first shift of Oncall Schedule"
  },
  {
    "name": "time_zone_id",
    "type": "string",
    "description": "TimeZone Identifier for the Oncall Schedule"
  },
  {
    "name": "recurrence",
    "type": "object",
    "description": "Information about when an on-call rotation is in effect and how long the rotation period lasts.",
    "children": [
      {
        "name": "monthly_settings",
        "type": "array",
        "description": "Information about on-call rotations that recur monthly.",
        "children": [
          {
            "name": "day_of_month",
            "type": "integer",
            "description": "The day of the month when monthly recurring on-call rotations begin."
          },
          {
            "name": "hand_off_time",
            "type": "string",
            "description": "Details about when an on-call rotation shift begins or ends. Time of the day in format HH:MM"
          }
        ]
      },
      {
        "name": "weekly_settings",
        "type": "array",
        "description": "Information about on-call rotations that recur weekly.",
        "children": [
          {
            "name": "day_of_week",
            "type": "string",
            "description": "The day of the week when weekly recurring on-call shift rotations begin."
          },
          {
            "name": "hand_off_time",
            "type": "string",
            "description": "Details about when an on-call rotation shift begins or ends. Time of the day in format HH:MM"
          }
        ]
      },
      {
        "name": "daily_settings",
        "type": "array",
        "description": "Information about on-call rotations that recur daily."
      },
      {
        "name": "number_of_on_calls",
        "type": "integer",
        "description": "Number of Oncalls per shift."
      },
      {
        "name": "recurrence_multiplier",
        "type": "integer",
        "description": "The number of days, weeks, or months a single rotation lasts."
      },
      {
        "name": "shift_coverages",
        "type": "array",
        "description": "Information about the days of the week included in on-call rotation coverage.",
        "children": [
          {
            "name": "day_of_week",
            "type": "string",
            "description": "The day of the week when weekly recurring on-call shift rotations begin."
          },
          {
            "name": "coverage_times",
            "type": "array",
            "description": "Information about when an on-call shift begins and ends."
          }
        ]
      }
    ]
  },
  {
    "name": "tags",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key name of the tag"
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for the tag."
      }
    ]
  },
  {
    "name": "arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the rotation."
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
    "description": "The Amazon Resource Name (ARN) of the rotation."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ssmcontacts-rotation.html"><code>AWS::SSMContacts::Rotation</code></a>.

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
    <td><code>rotations</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, ContactIds, StartTime, TimeZoneId, Recurrence, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>rotations</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>rotations</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>rotations_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>rotations</code></td>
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

Gets all properties from an individual <code>rotation</code>.
```sql
SELECT
  region,
  name,
  contact_ids,
  start_time,
  time_zone_id,
  recurrence,
  tags,
  arn
FROM awscc.ssmcontacts.rotations
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>rotations</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.ssmcontacts.rotations_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>rotation</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.ssmcontacts.rotations (
  Name,
  ContactIds,
  StartTime,
  TimeZoneId,
  Recurrence,
  region
)
SELECT
  '{{ name }}',
  '{{ contact_ids }}',
  '{{ start_time }}',
  '{{ time_zone_id }}',
  '{{ recurrence }}',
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
INSERT INTO awscc.ssmcontacts.rotations (
  Name,
  ContactIds,
  StartTime,
  TimeZoneId,
  Recurrence,
  Tags,
  region
)
SELECT
  '{{ name }}',
  '{{ contact_ids }}',
  '{{ start_time }}',
  '{{ time_zone_id }}',
  '{{ recurrence }}',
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
  - name: rotation
    props:
      - name: name
        value: '{{ name }}'
      - name: contact_ids
        value:
          - '{{ contact_ids[0] }}'
      - name: start_time
        value: '{{ start_time }}'
      - name: time_zone_id
        value: '{{ time_zone_id }}'
      - name: recurrence
        value:
          monthly_settings:
            - day_of_month: '{{ day_of_month }}'
              hand_off_time: '{{ hand_off_time }}'
          weekly_settings:
            - day_of_week: '{{ day_of_week }}'
              hand_off_time: null
          daily_settings:
            - null
          number_of_on_calls: '{{ number_of_on_calls }}'
          recurrence_multiplier: '{{ recurrence_multiplier }}'
          shift_coverages:
            - day_of_week: null
              coverage_times:
                - start_time: null
                  end_time: null
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>rotation</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.ssmcontacts.rotations
SET PatchDocument = string('{{ {
    "Name": name,
    "ContactIds": contact_ids,
    "StartTime": start_time,
    "TimeZoneId": time_zone_id,
    "Recurrence": recurrence,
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
DELETE FROM awscc.ssmcontacts.rotations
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

To operate on the <code>rotations</code> resource, the following permissions are required:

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
ssm-contacts:CreateRotation,
ssm-contacts:GetRotation,
ssm-contacts:TagResource,
ssm-contacts:ListTagsForResource
```

</TabItem>
<TabItem value="read">

```json
ssm-contacts:GetRotation,
ssm-contacts:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
ssm-contacts:UpdateRotation,
ssm-contacts:GetRotation,
ssm-contacts:TagResource,
ssm-contacts:ListTagsForResource,
ssm-contacts:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
ssm-contacts:DeleteRotation,
ssm-contacts:GetRotation,
ssm-contacts:ListTagsForResource,
ssm-contacts:UntagResource
```

</TabItem>
<TabItem value="list">

```json
ssm-contacts:ListRotations,
ssm-contacts:GetRotation,
ssm-contacts:ListTagsForResource
```

</TabItem>
</Tabs>