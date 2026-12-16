---
title: hours_of_operations
hide_title: false
hide_table_of_contents: false
keywords:
  - hours_of_operations
  - connect
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the hours_of_operations resource in the awscc connect service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>hours_of_operation</code> resource or lists <code>hours_of_operations</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>hours_of_operations</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Connect::HoursOfOperation</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.connect.hours_of_operations" /></td></tr>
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
    "name": "instance_arn",
    "type": "string",
    "description": "The identifier of the Amazon Connect instance."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of the hours of operation."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of the hours of operation."
  },
  {
    "name": "time_zone",
    "type": "string",
    "description": "The time zone of the hours of operation."
  },
  {
    "name": "config",
    "type": "array",
    "description": "Configuration information for the hours of operation: day, start time, and end time.",
    "children": [
      {
        "name": "day",
        "type": "string",
        "description": "The day that the hours of operation applies to."
      },
      {
        "name": "start_time",
        "type": "object",
        "description": "The start time that your contact center opens.",
        "children": [
          {
            "name": "hours",
            "type": "integer",
            "description": "The hours."
          },
          {
            "name": "minutes",
            "type": "integer",
            "description": "The minutes."
          }
        ]
      }
    ]
  },
  {
    "name": "hours_of_operation_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) for the hours of operation."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "One or more tags.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key name of the tag. You can specify a value that is 1 to 128 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for the tag. You can specify a value that is maximum of 256 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      }
    ]
  },
  {
    "name": "hours_of_operation_overrides",
    "type": "array",
    "description": "One or more hours of operation overrides assigned to an hour of operation.",
    "children": [
      {
        "name": "override_name",
        "type": "string",
        "description": "The name of the hours of operation override."
      },
      {
        "name": "override_description",
        "type": "string",
        "description": "The description of the hours of operation override."
      },
      {
        "name": "effective_from",
        "type": "string",
        "description": "The date from which the hours of operation override would be effective."
      },
      {
        "name": "effective_till",
        "type": "string",
        "description": "The date till which the hours of operation override would be effective."
      },
      {
        "name": "override_config",
        "type": "array",
        "description": "Configuration information for the hours of operation override: day, start time, and end time.",
        "children": [
          {
            "name": "day",
            "type": "string",
            "description": "The day that the hours of operation override applies to."
          },
          {
            "name": "start_time",
            "type": "object",
            "description": "The new start time that your contact center opens for the overriden days.",
            "children": [
              {
                "name": "hours",
                "type": "integer",
                "description": "The hours."
              },
              {
                "name": "minutes",
                "type": "integer",
                "description": "The minutes."
              }
            ]
          }
        ]
      },
      {
        "name": "hours_of_operation_override_id",
        "type": "string",
        "description": "The Resource Identifier for the hours of operation override."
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
    "name": "hours_of_operation_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) for the hours of operation."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-connect-hoursofoperation.html"><code>AWS::Connect::HoursOfOperation</code></a>.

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
    <td><code>hours_of_operations</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="InstanceArn, Name, TimeZone, Config, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>hours_of_operations</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>hours_of_operations</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>hours_of_operations_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>hours_of_operations</code></td>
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

Gets all properties from an individual <code>hours_of_operation</code>.
```sql
SELECT
  region,
  instance_arn,
  name,
  description,
  time_zone,
  config,
  hours_of_operation_arn,
  tags,
  hours_of_operation_overrides
FROM awscc.connect.hours_of_operations
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ hours_of_operation_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>hours_of_operations</code> in a region.
```sql
SELECT
  region,
  hours_of_operation_arn
FROM awscc.connect.hours_of_operations_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>hours_of_operation</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.connect.hours_of_operations (
  InstanceArn,
  Name,
  TimeZone,
  Config,
  region
)
SELECT
  '{{ instance_arn }}',
  '{{ name }}',
  '{{ time_zone }}',
  '{{ config }}',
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
INSERT INTO awscc.connect.hours_of_operations (
  InstanceArn,
  Name,
  Description,
  TimeZone,
  Config,
  Tags,
  HoursOfOperationOverrides,
  region
)
SELECT
  '{{ instance_arn }}',
  '{{ name }}',
  '{{ description }}',
  '{{ time_zone }}',
  '{{ config }}',
  '{{ tags }}',
  '{{ hours_of_operation_overrides }}',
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
  - name: hours_of_operation
    props:
      - name: instance_arn
        value: '{{ instance_arn }}'
      - name: name
        value: '{{ name }}'
      - name: description
        value: '{{ description }}'
      - name: time_zone
        value: '{{ time_zone }}'
      - name: config
        value:
          - day: '{{ day }}'
            start_time:
              hours: '{{ hours }}'
              minutes: '{{ minutes }}'
            end_time: null
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: hours_of_operation_overrides
        value:
          - override_name: '{{ override_name }}'
            override_description: '{{ override_description }}'
            effective_from: '{{ effective_from }}'
            effective_till: '{{ effective_till }}'
            override_config:
              - day: '{{ day }}'
                start_time:
                  hours: '{{ hours }}'
                  minutes: '{{ minutes }}'
                end_time: null
            hours_of_operation_override_id: '{{ hours_of_operation_override_id }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>hours_of_operation</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.connect.hours_of_operations
SET PatchDocument = string('{{ {
    "InstanceArn": instance_arn,
    "Name": name,
    "Description": description,
    "TimeZone": time_zone,
    "Config": config,
    "Tags": tags,
    "HoursOfOperationOverrides": hours_of_operation_overrides
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ hours_of_operation_arn }}'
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
DELETE FROM awscc.connect.hours_of_operations
WHERE
  Identifier = '{{ hours_of_operation_arn }}' AND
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

To operate on the <code>hours_of_operations</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'Update', value: 'update', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
connect:CreateHoursOfOperation,
connect:TagResource,
connect:CreateHoursOfOperationOverride
```

</TabItem>
<TabItem value="read">

```json
connect:DescribeHoursOfOperation,
connect:ListHoursOfOperationOverrides
```

</TabItem>
<TabItem value="delete">

```json
connect:DeleteHoursOfOperation,
connect:UntagResource
```

</TabItem>
<TabItem value="update">

```json
connect:UpdateHoursOfOperation,
connect:CreateHoursOfOperationOverride,
connect:UpdateHoursOfOperationOverride,
connect:DeleteHoursOfOperationOverride,
connect:ListHoursOfOperationOverrides,
connect:TagResource,
connect:UntagResource
```

</TabItem>
<TabItem value="list">

```json
connect:ListHoursOfOperations
```

</TabItem>
</Tabs>