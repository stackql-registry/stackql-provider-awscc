---
title: deliveries
hide_title: false
hide_table_of_contents: false
keywords:
  - deliveries
  - logs
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the deliveries resource in the awscc logs service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>delivery</code> resource or lists <code>deliveries</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>deliveries</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td><details><summary>This structure contains information about one delivery in your account.</summary>A delivery is a connection between a logical delivery source and a logical delivery destination.<br />For more information, see <a href="https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_CreateDelivery.html">CreateDelivery</a>.</details></td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.logs.deliveries" /></td></tr>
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
    "name": "delivery_id",
    "type": "string",
    "description": "The unique ID that identifies this delivery in your account."
  },
  {
    "name": "arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) that uniquely identifies this delivery."
  },
  {
    "name": "delivery_source_name",
    "type": "string",
    "description": "The name of the delivery source that is associated with this delivery."
  },
  {
    "name": "delivery_destination_type",
    "type": "string",
    "description": "Displays whether the delivery destination associated with this delivery is CloudWatch Logs, Amazon S3, or Kinesis Data Firehose."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "The tags that have been assigned to this delivery.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key name of the tag. You can specify a value that is 1 to 128 Unicode"
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for the tag. You can specify a value that is 0 to 256 Unicode"
      }
    ]
  },
  {
    "name": "record_fields",
    "type": "array",
    "description": "The list of record fields to be delivered to the destination, in order. If the delivery's log source has mandatory fields, they must be included in this list."
  },
  {
    "name": "field_delimiter",
    "type": "string",
    "description": "The field delimiter to use between record fields when the final output format of a delivery is in Plain , W3C , or Raw format."
  },
  {
    "name": "s3_suffix_path",
    "type": "string",
    "description": "This string allows re-configuring the S3 object prefix to contain either static or variable sections. The valid variables to use in the suffix path will vary by each log source. See ConfigurationTemplate$allowedSuffixPathFields for more info on what values are supported in the suffix path for each log source."
  },
  {
    "name": "s3_enable_hive_compatible_path",
    "type": "boolean",
    "description": "This parameter causes the S3 objects that contain delivered logs to use a prefix structure that allows for integration with Apache Hive."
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
    "name": "delivery_id",
    "type": "string",
    "description": "The unique ID that identifies this delivery in your account."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-logs-delivery.html"><code>AWS::Logs::Delivery</code></a>.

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
    <td><code>deliveries</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="DeliverySourceName, DeliveryDestinationArn, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>deliveries</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>deliveries</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>deliveries_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>deliveries</code></td>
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

Gets all properties from an individual <code>delivery</code>.
```sql
SELECT
  region,
  delivery_id,
  arn,
  delivery_source_name,
  delivery_destination_arn,
  delivery_destination_type,
  tags,
  record_fields,
  field_delimiter,
  s3_suffix_path,
  s3_enable_hive_compatible_path
FROM awscc.logs.deliveries
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ delivery_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>deliveries</code> in a region.
```sql
SELECT
  region,
  delivery_id
FROM awscc.logs.deliveries_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>delivery</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.logs.deliveries (
  DeliverySourceName,
  DeliveryDestinationArn,
  region
)
SELECT
  '{{ delivery_source_name }}',
  '{{ delivery_destination_arn }}',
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
INSERT INTO awscc.logs.deliveries (
  DeliverySourceName,
  DeliveryDestinationArn,
  Tags,
  RecordFields,
  FieldDelimiter,
  S3SuffixPath,
  S3EnableHiveCompatiblePath,
  region
)
SELECT
  '{{ delivery_source_name }}',
  '{{ delivery_destination_arn }}',
  '{{ tags }}',
  '{{ record_fields }}',
  '{{ field_delimiter }}',
  '{{ s3_suffix_path }}',
  '{{ s3_enable_hive_compatible_path }}',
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
  - name: delivery
    props:
      - name: delivery_source_name
        value: '{{ delivery_source_name }}'
      - name: delivery_destination_arn
        value: '{{ delivery_destination_arn }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: record_fields
        value:
          - '{{ record_fields[0] }}'
      - name: field_delimiter
        value: '{{ field_delimiter }}'
      - name: s3_suffix_path
        value: '{{ s3_suffix_path }}'
      - name: s3_enable_hive_compatible_path
        value: '{{ s3_enable_hive_compatible_path }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>delivery</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.logs.deliveries
SET PatchDocument = string('{{ {
    "Tags": tags,
    "RecordFields": record_fields,
    "FieldDelimiter": field_delimiter,
    "S3SuffixPath": s3_suffix_path,
    "S3EnableHiveCompatiblePath": s3_enable_hive_compatible_path
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ delivery_id }}'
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
DELETE FROM awscc.logs.deliveries
WHERE
  Identifier = '{{ delivery_id }}' AND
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

To operate on the <code>deliveries</code> resource, the following permissions are required:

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
logs:CreateDelivery,
logs:GetDelivery,
logs:DescribeDeliveries,
logs:ListTagsForResource,
logs:TagResource,
logs:GetDeliverySource,
logs:GetDeliveryDestination
```

</TabItem>
<TabItem value="read">

```json
logs:GetDelivery,
logs:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
logs:GetDelivery,
logs:ListTagsForResource,
logs:TagResource,
logs:UntagResource,
logs:UpdateDeliveryConfiguration
```

</TabItem>
<TabItem value="delete">

```json
logs:DeleteDelivery,
logs:ListTagsForResource,
logs:UntagResource
```

</TabItem>
<TabItem value="list">

```json
logs:DescribeDeliveries,
logs:ListTagsForResource
```

</TabItem>
</Tabs>