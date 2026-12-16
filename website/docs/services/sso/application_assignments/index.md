---
title: application_assignments
hide_title: false
hide_table_of_contents: false
keywords:
  - application_assignments
  - sso
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the application_assignments resource in the awscc sso service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>application_assignment</code> resource or lists <code>application_assignments</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>application_assignments</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for SSO application access grant to a user or group.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.sso.application_assignments" /></td></tr>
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
    "name": "application_arn",
    "type": "string",
    "description": "The ARN of the application."
  },
  {
    "name": "principal_type",
    "type": "string",
    "description": "The entity type for which the assignment will be created."
  },
  {
    "name": "principal_id",
    "type": "string",
    "description": "An identifier for an object in IAM Identity Center, such as a user or group"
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
    "name": "application_arn",
    "type": "string",
    "description": "The ARN of the application."
  },
  {
    "name": "principal_type",
    "type": "string",
    "description": "The entity type for which the assignment will be created."
  },
  {
    "name": "principal_id",
    "type": "string",
    "description": "An identifier for an object in IAM Identity Center, such as a user or group"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-sso-applicationassignment.html"><code>AWS::SSO::ApplicationAssignment</code></a>.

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
    <td><code>application_assignments</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="ApplicationArn, PrincipalType, PrincipalId, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>application_assignments</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>application_assignments_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>application_assignments</code></td>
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

Gets all properties from an individual <code>application_assignment</code>.
```sql
SELECT
  region,
  application_arn,
  principal_type,
  principal_id
FROM awscc.sso.application_assignments
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ application_arn }}|{{ principal_type }}|{{ principal_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>application_assignments</code> in a region.
```sql
SELECT
  region,
  application_arn,
  principal_type,
  principal_id
FROM awscc.sso.application_assignments_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>application_assignment</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.sso.application_assignments (
  ApplicationArn,
  PrincipalType,
  PrincipalId,
  region
)
SELECT
  '{{ application_arn }}',
  '{{ principal_type }}',
  '{{ principal_id }}',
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
INSERT INTO awscc.sso.application_assignments (
  ApplicationArn,
  PrincipalType,
  PrincipalId,
  region
)
SELECT
  '{{ application_arn }}',
  '{{ principal_type }}',
  '{{ principal_id }}',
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
  - name: application_assignment
    props:
      - name: application_arn
        value: '{{ application_arn }}'
      - name: principal_type
        value: '{{ principal_type }}'
      - name: principal_id
        value: '{{ principal_id }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.sso.application_assignments
WHERE
  Identifier = '{{ application_arn }}|{{ principal_type }}|{{ principal_id }}' AND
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

To operate on the <code>application_assignments</code> resource, the following permissions are required:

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
sso:CreateApplicationAssignment,
sso:DescribeApplicationAssignment
```

</TabItem>
<TabItem value="read">

```json
sso:DescribeApplicationAssignment
```

</TabItem>
<TabItem value="delete">

```json
sso:DeleteApplicationAssignment
```

</TabItem>
<TabItem value="list">

```json
sso:ListApplicationAssignments
```

</TabItem>
</Tabs>