---
title: agent_statuses
hide_title: false
hide_table_of_contents: false
keywords:
  - agent_statuses
  - connect
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the agent_statuses resource in the awscc connect service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>agent_status</code> resource or lists <code>agent_statuses</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>agent_statuses</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Connect::AgentStatus</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.connect.agent_statuses" /></td></tr>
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
    "name": "agent_status_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the agent status."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of the status."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of the status."
  },
  {
    "name": "display_order",
    "type": "integer",
    "description": "The display order of the status."
  },
  {
    "name": "state",
    "type": "string",
    "description": "The state of the status."
  },
  {
    "name": "type",
    "type": "string",
    "description": "The type of agent status."
  },
  {
    "name": "reset_order_number",
    "type": "boolean",
    "description": "A number indicating the reset order of the agent status."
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
    "name": "last_modified_region",
    "type": "string",
    "description": "Last modified region."
  },
  {
    "name": "last_modified_time",
    "type": "number",
    "description": "Last modified time."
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
    "name": "agent_status_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the agent status."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-connect-agentstatus.html"><code>AWS::Connect::AgentStatus</code></a>.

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
    <td><code>agent_statuses</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="InstanceArn, Name, State, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>agent_statuses</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>agent_statuses_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>agent_statuses</code></td>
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

Gets all properties from an individual <code>agent_status</code>.
```sql
SELECT
  region,
  instance_arn,
  agent_status_arn,
  description,
  name,
  display_order,
  state,
  type,
  reset_order_number,
  tags,
  last_modified_region,
  last_modified_time
FROM awscc.connect.agent_statuses
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ agent_status_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>agent_statuses</code> in a region.
```sql
SELECT
  region,
  agent_status_arn
FROM awscc.connect.agent_statuses_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>agent_status</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.connect.agent_statuses (
  InstanceArn,
  Name,
  State,
  region
)
SELECT
  '{{ instance_arn }}',
  '{{ name }}',
  '{{ state }}',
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
INSERT INTO awscc.connect.agent_statuses (
  InstanceArn,
  Description,
  Name,
  DisplayOrder,
  State,
  Type,
  ResetOrderNumber,
  Tags,
  region
)
SELECT
  '{{ instance_arn }}',
  '{{ description }}',
  '{{ name }}',
  '{{ display_order }}',
  '{{ state }}',
  '{{ type }}',
  '{{ reset_order_number }}',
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
  - name: agent_status
    props:
      - name: instance_arn
        value: '{{ instance_arn }}'
      - name: description
        value: '{{ description }}'
      - name: name
        value: '{{ name }}'
      - name: display_order
        value: '{{ display_order }}'
      - name: state
        value: '{{ state }}'
      - name: type
        value: '{{ type }}'
      - name: reset_order_number
        value: '{{ reset_order_number }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>agent_status</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.connect.agent_statuses
SET PatchDocument = string('{{ {
    "InstanceArn": instance_arn,
    "Description": description,
    "Name": name,
    "DisplayOrder": display_order,
    "State": state,
    "Type": type,
    "ResetOrderNumber": reset_order_number,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ agent_status_arn }}'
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

To operate on the <code>agent_statuses</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Update', value: 'update', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
connect:CreateAgentStatus,
connect:TagResource,
connect:ListAgentStatuses
```

</TabItem>
<TabItem value="read">

```json
connect:DescribeAgentStatus
```

</TabItem>
<TabItem value="update">

```json
connect:UpdateAgentStatus,
connect:UntagResource,
connect:TagResource
```

</TabItem>
<TabItem value="list">

```json
connect:ListAgentStatuses
```

</TabItem>
</Tabs>