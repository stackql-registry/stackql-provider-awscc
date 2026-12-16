---
title: gateways
hide_title: false
hide_table_of_contents: false
keywords:
  - gateways
  - iotsitewise
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the gateways resource in the awscc iotsitewise service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>gateway</code> resource or lists <code>gateways</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>gateways</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource schema for AWS::IoTSiteWise::Gateway</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.iotsitewise.gateways" /></td></tr>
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
    "name": "gateway_name",
    "type": "string",
    "description": "A unique, friendly name for the gateway."
  },
  {
    "name": "gateway_platform",
    "type": "object",
    "description": "The gateway's platform. You can only specify one platform in a gateway.",
    "children": [
      {
        "name": "greengrass_v2",
        "type": "object",
        "description": "A gateway that runs on AWS IoT Greengrass V2.",
        "children": [
          {
            "name": "core_device_thing_name",
            "type": "string",
            "description": "The name of the CoreDevice in GreenGrass V2."
          },
          {
            "name": "core_device_operating_system",
            "type": "string",
            "description": "The operating system of the core device in AWS IoT Greengrass V2."
          }
        ]
      },
      {
        "name": "siemens_ie",
        "type": "object",
        "description": "A gateway that runs on Siemens Industrial Edge.",
        "children": [
          {
            "name": "iot_core_thing_name",
            "type": "string",
            "description": "The name of the IoT Core Thing."
          }
        ]
      }
    ]
  },
  {
    "name": "gateway_version",
    "type": "string",
    "description": "The version of the gateway you want to create."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "A list of key-value pairs that contain metadata for the gateway.",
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
    "name": "gateway_id",
    "type": "string",
    "description": "The ID of the gateway device."
  },
  {
    "name": "gateway_capability_summaries",
    "type": "array",
    "description": "A list of gateway capability summaries that each contain a namespace and status.",
    "children": [
      {
        "name": "capability_namespace",
        "type": "string",
        "description": "The namespace of the capability configuration."
      },
      {
        "name": "capability_configuration",
        "type": "string",
        "description": "The JSON document that defines the gateway capability's configuration."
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
    "name": "gateway_id",
    "type": "string",
    "description": "The ID of the gateway device."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iotsitewise-gateway.html"><code>AWS::IoTSiteWise::Gateway</code></a>.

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
    <td><code>gateways</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="GatewayName, GatewayPlatform, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>gateways</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>gateways</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>gateways_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>gateways</code></td>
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

Gets all properties from an individual <code>gateway</code>.
```sql
SELECT
  region,
  gateway_name,
  gateway_platform,
  gateway_version,
  tags,
  gateway_id,
  gateway_capability_summaries
FROM awscc.iotsitewise.gateways
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ gateway_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>gateways</code> in a region.
```sql
SELECT
  region,
  gateway_id
FROM awscc.iotsitewise.gateways_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>gateway</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.iotsitewise.gateways (
  GatewayName,
  GatewayPlatform,
  region
)
SELECT
  '{{ gateway_name }}',
  '{{ gateway_platform }}',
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
INSERT INTO awscc.iotsitewise.gateways (
  GatewayName,
  GatewayPlatform,
  GatewayVersion,
  Tags,
  GatewayCapabilitySummaries,
  region
)
SELECT
  '{{ gateway_name }}',
  '{{ gateway_platform }}',
  '{{ gateway_version }}',
  '{{ tags }}',
  '{{ gateway_capability_summaries }}',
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
  - name: gateway
    props:
      - name: gateway_name
        value: '{{ gateway_name }}'
      - name: gateway_platform
        value:
          greengrass_v2:
            core_device_thing_name: '{{ core_device_thing_name }}'
            core_device_operating_system: '{{ core_device_operating_system }}'
          siemens_ie:
            iot_core_thing_name: '{{ iot_core_thing_name }}'
      - name: gateway_version
        value: '{{ gateway_version }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: gateway_capability_summaries
        value:
          - capability_namespace: '{{ capability_namespace }}'
            capability_configuration: '{{ capability_configuration }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>gateway</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.iotsitewise.gateways
SET PatchDocument = string('{{ {
    "GatewayName": gateway_name,
    "Tags": tags,
    "GatewayCapabilitySummaries": gateway_capability_summaries
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ gateway_id }}'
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
DELETE FROM awscc.iotsitewise.gateways
WHERE
  Identifier = '{{ gateway_id }}' AND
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

To operate on the <code>gateways</code> resource, the following permissions are required:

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
iotsitewise:CreateGateway,
iotsitewise:DescribeGateway,
iotsitewise:DescribeGatewayCapabilityConfiguration,
iotsitewise:UpdateGatewayCapabilityConfiguration,
iam:PassRole,
iam:GetRole,
iotsitewise:ListTagsForResource,
iotsitewise:TagResource
```

</TabItem>
<TabItem value="read">

```json
iotsitewise:DescribeGateway,
iotsitewise:DescribeGatewayCapabilityConfiguration,
iotsitewise:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
iotsitewise:UpdateGateway,
iotsitewise:UpdateGatewayCapabilityConfiguration,
iotsitewise:TagResource,
iotsitewise:UntagResource,
iotsitewise:DescribeGateway,
iotsitewise:DescribeGatewayCapabilityConfiguration,
iotsitewise:ListTagsForResource
```

</TabItem>
<TabItem value="delete">

```json
iotsitewise:DescribeGateway,
iotsitewise:DescribeGatewayCapabilityConfiguration,
iotsitewise:DeleteGateway
```

</TabItem>
<TabItem value="list">

```json
iotsitewise:ListGateways,
iotsitewise:ListTagsForResource
```

</TabItem>
</Tabs>