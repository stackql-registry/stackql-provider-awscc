---
title: resiliency_policies
hide_title: false
hide_table_of_contents: false
keywords:
  - resiliency_policies
  - resiliencehub
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the resiliency_policies resource in the awscc resiliencehub service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>resiliency_policy</code> resource or lists <code>resiliency_policies</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>resiliency_policies</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type Definition for Resiliency Policy.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.resiliencehub.resiliency_policies" /></td></tr>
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
    "name": "policy_name",
    "type": "string",
    "description": "Name of Resiliency Policy."
  },
  {
    "name": "policy_description",
    "type": "string",
    "description": "Description of Resiliency Policy."
  },
  {
    "name": "data_location_constraint",
    "type": "string",
    "description": "Data Location Constraint of the Policy."
  },
  {
    "name": "tier",
    "type": "string",
    "description": "Resiliency Policy Tier."
  },
  {
    "name": "policy",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "az",
        "type": "object",
        "description": "Failure Policy.",
        "children": [
          {
            "name": "rto_in_secs",
            "type": "integer",
            "description": "RTO in seconds."
          },
          {
            "name": "rpo_in_secs",
            "type": "integer",
            "description": "RPO in seconds."
          }
        ]
      }
    ]
  },
  {
    "name": "policy_arn",
    "type": "string",
    "description": "Amazon Resource Name (ARN) of the Resiliency Policy."
  },
  {
    "name": "tags",
    "type": "object",
    "description": ""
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
    "name": "policy",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "az",
        "type": "object",
        "description": "Failure Policy.",
        "children": [
          {
            "name": "rto_in_secs",
            "type": "integer",
            "description": "RTO in seconds."
          },
          {
            "name": "rpo_in_secs",
            "type": "integer",
            "description": "RPO in seconds."
          }
        ]
      }
    ]
  },
  {
    "name": "policy_arn",
    "type": "string",
    "description": "Amazon Resource Name (ARN) of the Resiliency Policy."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-resiliencehub-resiliencypolicy.html"><code>AWS::ResilienceHub::ResiliencyPolicy</code></a>.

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
    <td><code>resiliency_policies</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="PolicyName, Tier, Policy, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>resiliency_policies</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>resiliency_policies</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>resiliency_policies_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>resiliency_policies</code></td>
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

Gets all properties from an individual <code>resiliency_policy</code>.
```sql
SELECT
  region,
  policy_name,
  policy_description,
  data_location_constraint,
  tier,
  policy,
  policy_arn,
  tags
FROM awscc.resiliencehub.resiliency_policies
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ policy_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>resiliency_policies</code> in a region.
```sql
SELECT
  region,
  policy_arn
FROM awscc.resiliencehub.resiliency_policies_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>resiliency_policy</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.resiliencehub.resiliency_policies (
  PolicyName,
  Tier,
  Policy,
  region
)
SELECT
  '{{ policy_name }}',
  '{{ tier }}',
  '{{ policy }}',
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
INSERT INTO awscc.resiliencehub.resiliency_policies (
  PolicyName,
  PolicyDescription,
  DataLocationConstraint,
  Tier,
  Policy,
  Tags,
  region
)
SELECT
  '{{ policy_name }}',
  '{{ policy_description }}',
  '{{ data_location_constraint }}',
  '{{ tier }}',
  '{{ policy }}',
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
  - name: resiliency_policy
    props:
      - name: policy_name
        value: '{{ policy_name }}'
      - name: policy_description
        value: '{{ policy_description }}'
      - name: data_location_constraint
        value: '{{ data_location_constraint }}'
      - name: tier
        value: '{{ tier }}'
      - name: policy
        value:
          az:
            rto_in_secs: '{{ rto_in_secs }}'
            rpo_in_secs: '{{ rpo_in_secs }}'
          hardware: null
          software: null
          region: null
      - name: tags
        value: {}`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>resiliency_policy</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.resiliencehub.resiliency_policies
SET PatchDocument = string('{{ {
    "PolicyName": policy_name,
    "PolicyDescription": policy_description,
    "DataLocationConstraint": data_location_constraint,
    "Tier": tier,
    "Policy": policy,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ policy_arn }}'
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
DELETE FROM awscc.resiliencehub.resiliency_policies
WHERE
  Identifier = '{{ policy_arn }}' AND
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

To operate on the <code>resiliency_policies</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Update', value: 'update', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
resiliencehub:CreateResiliencyPolicy,
resiliencehub:DescribeResiliencyPolicy,
resiliencehub:TagResource
```

</TabItem>
<TabItem value="update">

```json
resiliencehub:DescribeResiliencyPolicy,
resiliencehub:UpdateResiliencyPolicy,
resiliencehub:TagResource,
resiliencehub:UntagResource,
resiliencehub:ListTagsForResource
```

</TabItem>
<TabItem value="read">

```json
resiliencehub:DescribeResiliencyPolicy,
resiliencehub:ListTagsForResource
```

</TabItem>
<TabItem value="delete">

```json
resiliencehub:DeleteResiliencyPolicy,
resiliencehub:UntagResource
```

</TabItem>
<TabItem value="list">

```json
resiliencehub:ListResiliencyPolicies
```

</TabItem>
</Tabs>