---
title: partner_accounts
hide_title: false
hide_table_of_contents: false
keywords:
  - partner_accounts
  - iotwireless
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the partner_accounts resource in the awscc iotwireless service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>partner_account</code> resource or lists <code>partner_accounts</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>partner_accounts</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Create and manage partner account</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.iotwireless.partner_accounts" /></td></tr>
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
    "name": "sidewalk",
    "type": "object",
    "description": "The Sidewalk account credentials.",
    "children": [
      {
        "name": "app_server_private_key",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "partner_account_id",
    "type": "string",
    "description": "The partner account ID to disassociate from the AWS account"
  },
  {
    "name": "partner_type",
    "type": "string",
    "description": "The partner type"
  },
  {
    "name": "sidewalk_response",
    "type": "object",
    "description": "The Sidewalk account credentials.",
    "children": [
      {
        "name": "amazon_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "fingerprint",
        "type": "string",
        "description": ""
      },
      {
        "name": "arn",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "account_linked",
    "type": "boolean",
    "description": "Whether the partner account is linked to the AWS account."
  },
  {
    "name": "sidewalk_update",
    "type": "object",
    "description": "The Sidewalk account credentials.",
    "children": [
      {
        "name": "app_server_private_key",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "fingerprint",
    "type": "string",
    "description": "The fingerprint of the Sidewalk application server private key."
  },
  {
    "name": "arn",
    "type": "string",
    "description": "PartnerAccount arn. Returned after successful create."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "A list of key-value pairs that contain metadata for the destination.",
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
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
<TabItem value="list">

<SchemaTable fields={[
  {
    "name": "partner_account_id",
    "type": "string",
    "description": "The partner account ID to disassociate from the AWS account"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iotwireless-partneraccount.html"><code>AWS::IoTWireless::PartnerAccount</code></a>.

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
    <td><code>partner_accounts</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>partner_accounts</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>partner_accounts</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>partner_accounts_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>partner_accounts</code></td>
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

Gets all properties from an individual <code>partner_account</code>.
```sql
SELECT
  region,
  sidewalk,
  partner_account_id,
  partner_type,
  sidewalk_response,
  account_linked,
  sidewalk_update,
  fingerprint,
  arn,
  tags
FROM awscc.iotwireless.partner_accounts
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ partner_account_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>partner_accounts</code> in a region.
```sql
SELECT
  region,
  partner_account_id
FROM awscc.iotwireless.partner_accounts_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>partner_account</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.iotwireless.partner_accounts (
  Sidewalk,
  PartnerAccountId,
  PartnerType,
  SidewalkResponse,
  AccountLinked,
  SidewalkUpdate,
  Tags,
  region
)
SELECT
  '{{ sidewalk }}',
  '{{ partner_account_id }}',
  '{{ partner_type }}',
  '{{ sidewalk_response }}',
  '{{ account_linked }}',
  '{{ sidewalk_update }}',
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
<TabItem value="all">

```sql
/*+ create */
INSERT INTO awscc.iotwireless.partner_accounts (
  Sidewalk,
  PartnerAccountId,
  PartnerType,
  SidewalkResponse,
  AccountLinked,
  SidewalkUpdate,
  Tags,
  region
)
SELECT
  '{{ sidewalk }}',
  '{{ partner_account_id }}',
  '{{ partner_type }}',
  '{{ sidewalk_response }}',
  '{{ account_linked }}',
  '{{ sidewalk_update }}',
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
  - name: partner_account
    props:
      - name: sidewalk
        value:
          app_server_private_key: '{{ app_server_private_key }}'
      - name: partner_account_id
        value: '{{ partner_account_id }}'
      - name: partner_type
        value: '{{ partner_type }}'
      - name: sidewalk_response
        value:
          amazon_id: '{{ amazon_id }}'
          fingerprint: '{{ fingerprint }}'
          arn: '{{ arn }}'
      - name: account_linked
        value: '{{ account_linked }}'
      - name: sidewalk_update
        value:
          app_server_private_key: '{{ app_server_private_key }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>partner_account</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.iotwireless.partner_accounts
SET PatchDocument = string('{{ {
    "Sidewalk": sidewalk,
    "PartnerType": partner_type,
    "SidewalkResponse": sidewalk_response,
    "AccountLinked": account_linked,
    "SidewalkUpdate": sidewalk_update,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ partner_account_id }}'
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
DELETE FROM awscc.iotwireless.partner_accounts
WHERE
  Identifier = '{{ partner_account_id }}' AND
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

To operate on the <code>partner_accounts</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'List', value: 'list', },
      { label: 'Update', value: 'update', },
      { label: 'Delete', value: 'delete', },
    ]
}>
<TabItem value="create">

```json
iotwireless:AssociateAwsAccountWithPartnerAccount,
iotwireless:TagResource,
iotwireless:GetPartnerAccount
```

</TabItem>
<TabItem value="read">

```json
iotwireless:GetPartnerAccount,
iotwireless:ListTagsForResource
```

</TabItem>
<TabItem value="list">

```json
iotwireless:ListPartnerAccounts,
iotwireless:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
iotwireless:GetPartnerAccount,
iotwireless:AssociateAwsAccountWithPartnerAccount,
iotwireless:UpdatePartnerAccount,
iotwireless:ListTagsForResource,
iotwireless:TagResource,
iotwireless:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
iotwireless:DisassociateAwsAccountFromPartnerAccount
```

</TabItem>
</Tabs>