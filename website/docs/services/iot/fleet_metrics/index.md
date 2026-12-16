---
title: fleet_metrics
hide_title: false
hide_table_of_contents: false
keywords:
  - fleet_metrics
  - iot
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the fleet_metrics resource in the awscc iot service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>fleet_metric</code> resource or lists <code>fleet_metrics</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>fleet_metrics</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>An aggregated metric of certain devices in your fleet</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.iot.fleet_metrics" /></td></tr>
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
    "name": "metric_name",
    "type": "string",
    "description": "The name of the fleet metric"
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of a fleet metric"
  },
  {
    "name": "query_string",
    "type": "string",
    "description": "The Fleet Indexing query used by a fleet metric"
  },
  {
    "name": "period",
    "type": "integer",
    "description": "The period of metric emission in seconds"
  },
  {
    "name": "aggregation_field",
    "type": "string",
    "description": "The aggregation field to perform aggregation and metric emission"
  },
  {
    "name": "query_version",
    "type": "string",
    "description": "The version of a Fleet Indexing query used by a fleet metric"
  },
  {
    "name": "index_name",
    "type": "string",
    "description": "The index name of a fleet metric"
  },
  {
    "name": "unit",
    "type": "string",
    "description": "The unit of data points emitted by a fleet metric"
  },
  {
    "name": "aggregation_type",
    "type": "object",
    "description": "Aggregation types supported by Fleet Indexing",
    "children": [
      {
        "name": "name",
        "type": "string",
        "description": "Fleet Indexing aggregation type names such as Statistics, Percentiles and Cardinality"
      },
      {
        "name": "values",
        "type": "array",
        "description": "Fleet Indexing aggregation type values"
      }
    ]
  },
  {
    "name": "metric_arn",
    "type": "string",
    "description": "The Amazon Resource Number (ARN) of a fleet metric metric"
  },
  {
    "name": "creation_date",
    "type": "string",
    "description": "The creation date of a fleet metric"
  },
  {
    "name": "version",
    "type": "number",
    "description": "The version of a fleet metric"
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The tag's key"
      },
      {
        "name": "value",
        "type": "string",
        "description": "The tag's value"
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
    "name": "metric_name",
    "type": "string",
    "description": "The name of the fleet metric"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iot-fleetmetric.html"><code>AWS::IoT::FleetMetric</code></a>.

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
    <td><code>fleet_metrics</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="MetricName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>fleet_metrics</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>fleet_metrics</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>fleet_metrics_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>fleet_metrics</code></td>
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

Gets all properties from an individual <code>fleet_metric</code>.
```sql
SELECT
  region,
  metric_name,
  description,
  query_string,
  period,
  aggregation_field,
  query_version,
  index_name,
  unit,
  aggregation_type,
  metric_arn,
  creation_date,
  last_modified_date,
  version,
  tags
FROM awscc.iot.fleet_metrics
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ metric_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>fleet_metrics</code> in a region.
```sql
SELECT
  region,
  metric_name
FROM awscc.iot.fleet_metrics_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>fleet_metric</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.iot.fleet_metrics (
  MetricName,
  region
)
SELECT
  '{{ metric_name }}',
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
INSERT INTO awscc.iot.fleet_metrics (
  MetricName,
  Description,
  QueryString,
  Period,
  AggregationField,
  QueryVersion,
  IndexName,
  Unit,
  AggregationType,
  Tags,
  region
)
SELECT
  '{{ metric_name }}',
  '{{ description }}',
  '{{ query_string }}',
  '{{ period }}',
  '{{ aggregation_field }}',
  '{{ query_version }}',
  '{{ index_name }}',
  '{{ unit }}',
  '{{ aggregation_type }}',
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
  - name: fleet_metric
    props:
      - name: metric_name
        value: '{{ metric_name }}'
      - name: description
        value: '{{ description }}'
      - name: query_string
        value: '{{ query_string }}'
      - name: period
        value: '{{ period }}'
      - name: aggregation_field
        value: '{{ aggregation_field }}'
      - name: query_version
        value: '{{ query_version }}'
      - name: index_name
        value: '{{ index_name }}'
      - name: unit
        value: '{{ unit }}'
      - name: aggregation_type
        value:
          name: '{{ name }}'
          values:
            - '{{ values[0] }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>fleet_metric</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.iot.fleet_metrics
SET PatchDocument = string('{{ {
    "Description": description,
    "QueryString": query_string,
    "Period": period,
    "AggregationField": aggregation_field,
    "QueryVersion": query_version,
    "IndexName": index_name,
    "Unit": unit,
    "AggregationType": aggregation_type,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ metric_name }}'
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
DELETE FROM awscc.iot.fleet_metrics
WHERE
  Identifier = '{{ metric_name }}' AND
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

To operate on the <code>fleet_metrics</code> resource, the following permissions are required:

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
iot:CreateFleetMetric,
iot:DescribeFleetMetric,
iot:TagResource
```

</TabItem>
<TabItem value="read">

```json
iot:DescribeFleetMetric,
iot:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
iot:UpdateFleetMetric,
iot:DescribeFleetMetric,
iot:ListTagsForResource,
iot:UntagResource,
iot:TagResource
```

</TabItem>
<TabItem value="delete">

```json
iot:DeleteFleetMetric,
iot:DescribeFleetMetric
```

</TabItem>
<TabItem value="list">

```json
iot:ListFleetMetrics
```

</TabItem>
</Tabs>