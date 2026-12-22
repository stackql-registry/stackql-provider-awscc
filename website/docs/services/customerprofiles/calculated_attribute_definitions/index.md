---
title: calculated_attribute_definitions
hide_title: false
hide_table_of_contents: false
keywords:
  - calculated_attribute_definitions
  - customerprofiles
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the calculated_attribute_definitions resource in the awscc customerprofiles service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>calculated_attribute_definition</code> resource or lists <code>calculated_attribute_definitions</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>calculated_attribute_definitions</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>A calculated attribute definition for Customer Profiles</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.customerprofiles.calculated_attribute_definitions" /></td></tr>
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
    "name": "domain_name",
    "type": "string",
    "description": "The unique name of the domain."
  },
  {
    "name": "calculated_attribute_name",
    "type": "string",
    "description": "The unique name of the calculated attribute."
  },
  {
    "name": "display_name",
    "type": "string",
    "description": "The display name of the calculated attribute."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of the calculated attribute."
  },
  {
    "name": "attribute_details",
    "type": "object",
    "description": "Mathematical expression and a list of attribute items specified in that expression.",
    "children": [
      {
        "name": "attributes",
        "type": "array",
        "description": "A list of attribute items specified in the mathematical expression.",
        "children": [
          {
            "name": "name",
            "type": "string",
            "description": "The name of an attribute defined in a profile object type."
          }
        ]
      },
      {
        "name": "expression",
        "type": "string",
        "description": "Mathematical expression that is performed on attribute items provided in the attribute list. Each element in the expression should follow the structure of \"&#123;ObjectTypeName.AttributeName&#125;\"."
      }
    ]
  },
  {
    "name": "conditions",
    "type": "object",
    "description": "The conditions including range, object count, and threshold for the calculated attribute.",
    "children": [
      {
        "name": "range",
        "type": "object",
        "description": "The relative time period over which data is included in the aggregation.",
        "children": [
          {
            "name": "value",
            "type": "integer",
            "description": "The amount of time of the specified unit."
          },
          {
            "name": "unit",
            "type": "string",
            "description": "The unit of time."
          },
          {
            "name": "value_range",
            "type": "object",
            "description": "A structure specifying the endpoints of the relative time period over which data is included in the aggregation.",
            "children": [
              {
                "name": "start",
                "type": "integer",
                "description": "The starting point for this range. Positive numbers indicate how many days in the past data should be included, and negative numbers indicate how many days in the future."
              },
              {
                "name": "end",
                "type": "integer",
                "description": "The ending point for this range. Positive numbers indicate how many days in the past data should be included, and negative numbers indicate how many days in the future."
              }
            ]
          },
          {
            "name": "timestamp_source",
            "type": "string",
            "description": "An expression specifying the field in your JSON object from which the date should be parsed. The expression should follow the structure of \\\"&#123;ObjectTypeName.<Location of timestamp field in JSON pointer format>&#125;\\\". E.g. if your object type is MyType and source JSON is &#123;\"generatedAt\": &#123;\"timestamp\": \"1737587945945\"&#125;&#125;, then TimestampSource should be \"&#123;MyType.generatedAt.timestamp&#125;\"."
          },
          {
            "name": "timestamp_format",
            "type": "string",
            "description": "The format the timestamp field in your JSON object is specified. This value should be one of EPOCHMILLI or ISO_8601. E.g. if your object type is MyType and source JSON is &#123;\"generatedAt\": &#123;\"timestamp\": \"2001-07-04T12:08:56.235Z\"&#125;&#125;, then TimestampFormat should be \"ISO_8601\"."
          }
        ]
      },
      {
        "name": "object_count",
        "type": "integer",
        "description": "The number of profile objects used for the calculated attribute."
      },
      {
        "name": "threshold",
        "type": "object",
        "description": "The threshold for the calculated attribute.",
        "children": [
          {
            "name": "value",
            "type": "string",
            "description": "The value of the threshold."
          },
          {
            "name": "operator",
            "type": "string",
            "description": "The operator of the threshold."
          }
        ]
      }
    ]
  },
  {
    "name": "statistic",
    "type": "string",
    "description": "The aggregation operation to perform for the calculated attribute."
  },
  {
    "name": "use_historical_data",
    "type": "boolean",
    "description": "Whether to use historical data for the calculated attribute."
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "The timestamp of when the calculated attribute definition was created."
  },
  {
    "name": "last_updated_at",
    "type": "string",
    "description": "The timestamp of when the calculated attribute definition was most recently edited."
  },
  {
    "name": "status",
    "type": "string",
    "description": "The status of the calculated attribute definition."
  },
  {
    "name": "readiness",
    "type": "object",
    "description": "The readiness status of the calculated attribute.",
    "children": [
      {
        "name": "progress_percentage",
        "type": "integer",
        "description": "The progress percentage for including historical data in your calculated attribute."
      },
      {
        "name": "message",
        "type": "string",
        "description": "Any information pertaining to the status of the calculated attribute if required."
      }
    ]
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key name of the tag. You can specify a value that is 1 to 128 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for the tag. You can specify a value that is 0 to 256 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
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
    "name": "domain_name",
    "type": "string",
    "description": "The unique name of the domain."
  },
  {
    "name": "calculated_attribute_name",
    "type": "string",
    "description": "The unique name of the calculated attribute."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-customerprofiles-calculatedattributedefinition.html"><code>AWS::CustomerProfiles::CalculatedAttributeDefinition</code></a>.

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
    <td><code>calculated_attribute_definitions</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="DomainName, CalculatedAttributeName, AttributeDetails, Statistic, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>calculated_attribute_definitions</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>calculated_attribute_definitions</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>calculated_attribute_definitions_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>calculated_attribute_definitions</code></td>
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

Gets all properties from an individual <code>calculated_attribute_definition</code>.
```sql
SELECT
  region,
  domain_name,
  calculated_attribute_name,
  display_name,
  description,
  attribute_details,
  conditions,
  statistic,
  use_historical_data,
  created_at,
  last_updated_at,
  status,
  readiness,
  tags
FROM awscc.customerprofiles.calculated_attribute_definitions
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ domain_name }}|{{ calculated_attribute_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>calculated_attribute_definitions</code> in a region.
```sql
SELECT
  region,
  domain_name,
  calculated_attribute_name
FROM awscc.customerprofiles.calculated_attribute_definitions_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>calculated_attribute_definition</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.customerprofiles.calculated_attribute_definitions (
  DomainName,
  CalculatedAttributeName,
  AttributeDetails,
  Statistic,
  region
)
SELECT
  '{{ domain_name }}',
  '{{ calculated_attribute_name }}',
  '{{ attribute_details }}',
  '{{ statistic }}',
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
INSERT INTO awscc.customerprofiles.calculated_attribute_definitions (
  DomainName,
  CalculatedAttributeName,
  DisplayName,
  Description,
  AttributeDetails,
  Conditions,
  Statistic,
  UseHistoricalData,
  Tags,
  region
)
SELECT
  '{{ domain_name }}',
  '{{ calculated_attribute_name }}',
  '{{ display_name }}',
  '{{ description }}',
  '{{ attribute_details }}',
  '{{ conditions }}',
  '{{ statistic }}',
  '{{ use_historical_data }}',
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
  - name: calculated_attribute_definition
    props:
      - name: domain_name
        value: '{{ domain_name }}'
      - name: calculated_attribute_name
        value: '{{ calculated_attribute_name }}'
      - name: display_name
        value: '{{ display_name }}'
      - name: description
        value: '{{ description }}'
      - name: attribute_details
        value:
          attributes:
            - name: '{{ name }}'
          expression: '{{ expression }}'
      - name: conditions
        value:
          range:
            value: '{{ value }}'
            unit: '{{ unit }}'
            value_range:
              start: '{{ start }}'
              end: '{{ end }}'
            timestamp_source: '{{ timestamp_source }}'
            timestamp_format: '{{ timestamp_format }}'
          object_count: '{{ object_count }}'
          threshold:
            value: '{{ value }}'
            operator: '{{ operator }}'
      - name: statistic
        value: '{{ statistic }}'
      - name: use_historical_data
        value: '{{ use_historical_data }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>calculated_attribute_definition</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.customerprofiles.calculated_attribute_definitions
SET PatchDocument = string('{{ {
    "DisplayName": display_name,
    "Description": description,
    "AttributeDetails": attribute_details,
    "Statistic": statistic,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ domain_name }}|{{ calculated_attribute_name }}'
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
DELETE FROM awscc.customerprofiles.calculated_attribute_definitions
WHERE
  Identifier = '{{ domain_name }}|{{ calculated_attribute_name }}' AND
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

To operate on the <code>calculated_attribute_definitions</code> resource, the following permissions are required:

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
profile:CreateCalculatedAttributeDefinition,
profile:TagResource
```

</TabItem>
<TabItem value="read">

```json
profile:GetCalculatedAttributeDefinition
```

</TabItem>
<TabItem value="update">

```json
profile:GetCalculatedAttributeDefinition,
profile:UpdateCalculatedAttributeDefinition,
profile:UntagResource,
profile:TagResource
```

</TabItem>
<TabItem value="delete">

```json
profile:DeleteCalculatedAttributeDefinition
```

</TabItem>
<TabItem value="list">

```json
profile:ListCalculatedAttributeDefinitions
```

</TabItem>
</Tabs>