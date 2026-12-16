---
title: member_invitations
hide_title: false
hide_table_of_contents: false
keywords:
  - member_invitations
  - detective
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the member_invitations resource in the awscc detective service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>member_invitation</code> resource or lists <code>member_invitations</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>member_invitations</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource schema for AWS::Detective::MemberInvitation</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.detective.member_invitations" /></td></tr>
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
    "name": "graph_arn",
    "type": "string",
    "description": "The ARN of the graph to which the member account will be invited"
  },
  {
    "name": "member_id",
    "type": "string",
    "description": "The AWS account ID to be invited to join the graph as a member"
  },
  {
    "name": "member_email_address",
    "type": "string",
    "description": "The root email address for the account to be invited, for validation. Updating this field has no effect."
  },
  {
    "name": "disable_email_notification",
    "type": "boolean",
    "description": "When set to true, invitation emails are not sent to the member accounts. Member accounts must still accept the invitation before they are added to the behavior graph. Updating this field has no effect."
  },
  {
    "name": "message",
    "type": "string",
    "description": "A message to be included in the email invitation sent to the invited account. Updating this field has no effect."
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
    "name": "graph_arn",
    "type": "string",
    "description": "The ARN of the graph to which the member account will be invited"
  },
  {
    "name": "member_id",
    "type": "string",
    "description": "The AWS account ID to be invited to join the graph as a member"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-detective-memberinvitation.html"><code>AWS::Detective::MemberInvitation</code></a>.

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
    <td><code>member_invitations</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="GraphArn, MemberId, MemberEmailAddress, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>member_invitations</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>member_invitations_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>member_invitations</code></td>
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

Gets all properties from an individual <code>member_invitation</code>.
```sql
SELECT
  region,
  graph_arn,
  member_id,
  member_email_address,
  disable_email_notification,
  message
FROM awscc.detective.member_invitations
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ graph_arn }}|{{ member_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>member_invitations</code> in a region.
```sql
SELECT
  region,
  graph_arn,
  member_id
FROM awscc.detective.member_invitations_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>member_invitation</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.detective.member_invitations (
  GraphArn,
  MemberId,
  MemberEmailAddress,
  region
)
SELECT
  '{{ graph_arn }}',
  '{{ member_id }}',
  '{{ member_email_address }}',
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
INSERT INTO awscc.detective.member_invitations (
  GraphArn,
  MemberId,
  MemberEmailAddress,
  DisableEmailNotification,
  Message,
  region
)
SELECT
  '{{ graph_arn }}',
  '{{ member_id }}',
  '{{ member_email_address }}',
  '{{ disable_email_notification }}',
  '{{ message }}',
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
  - name: member_invitation
    props:
      - name: graph_arn
        value: '{{ graph_arn }}'
      - name: member_id
        value: '{{ member_id }}'
      - name: member_email_address
        value: '{{ member_email_address }}'
      - name: disable_email_notification
        value: '{{ disable_email_notification }}'
      - name: message
        value: '{{ message }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.detective.member_invitations
WHERE
  Identifier = '{{ graph_arn }}|{{ member_id }}' AND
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

To operate on the <code>member_invitations</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
detective:CreateMembers,
detective:GetMembers
```

</TabItem>
<TabItem value="read">

```json
detective:GetMembers
```

</TabItem>
<TabItem value="delete">

```json
detective:DeleteMembers
```

</TabItem>
<TabItem value="list">

```json
detective:ListGraphs,
detective:ListMembers
```

</TabItem>
</Tabs>