---
title: user_settings
hide_title: false
hide_table_of_contents: false
keywords:
  - user_settings
  - workspacesweb
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the user_settings resource in the awscc workspacesweb service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>user_setting</code> resource or lists <code>user_settings</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>user_settings</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::WorkSpacesWeb::UserSettings Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.workspacesweb.user_settings" /></td></tr>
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
    "name": "additional_encryption_context",
    "type": "object",
    "description": ""
  },
  {
    "name": "associated_portal_arns",
    "type": "array",
    "description": ""
  },
  {
    "name": "cookie_synchronization_configuration",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "allowlist",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "domain",
            "type": "string",
            "description": ""
          },
          {
            "name": "name",
            "type": "string",
            "description": ""
          },
          {
            "name": "path",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "blocklist",
        "type": "array",
        "description": ""
      }
    ]
  },
  {
    "name": "copy_allowed",
    "type": "string",
    "description": ""
  },
  {
    "name": "customer_managed_key",
    "type": "string",
    "description": ""
  },
  {
    "name": "disconnect_timeout_in_minutes",
    "type": "number",
    "description": ""
  },
  {
    "name": "idle_disconnect_timeout_in_minutes",
    "type": "number",
    "description": ""
  },
  {
    "name": "tags",
    "type": "array",
    "description": "",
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
    "name": "toolbar_configuration",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "toolbar_type",
        "type": "string",
        "description": ""
      },
      {
        "name": "visual_mode",
        "type": "string",
        "description": ""
      },
      {
        "name": "hidden_toolbar_items",
        "type": "array",
        "description": ""
      },
      {
        "name": "max_display_resolution",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "user_settings_arn",
    "type": "string",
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
    "name": "user_settings_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-workspacesweb-usersetting.html"><code>AWS::WorkSpacesWeb::UserSettings</code></a>.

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
    <td><code>user_settings</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="CopyAllowed, DownloadAllowed, PasteAllowed, PrintAllowed, UploadAllowed, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>user_settings</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>user_settings</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>user_settings_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>user_settings</code></td>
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

Gets all properties from an individual <code>user_setting</code>.
```sql
SELECT
  region,
  additional_encryption_context,
  associated_portal_arns,
  cookie_synchronization_configuration,
  copy_allowed,
  customer_managed_key,
  disconnect_timeout_in_minutes,
  download_allowed,
  idle_disconnect_timeout_in_minutes,
  paste_allowed,
  print_allowed,
  tags,
  toolbar_configuration,
  upload_allowed,
  user_settings_arn,
  deep_link_allowed
FROM awscc.workspacesweb.user_settings
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ user_settings_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>user_settings</code> in a region.
```sql
SELECT
  region,
  user_settings_arn
FROM awscc.workspacesweb.user_settings_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>user_setting</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.workspacesweb.user_settings (
  CopyAllowed,
  DownloadAllowed,
  PasteAllowed,
  PrintAllowed,
  UploadAllowed,
  region
)
SELECT
  '{{ copy_allowed }}',
  '{{ download_allowed }}',
  '{{ paste_allowed }}',
  '{{ print_allowed }}',
  '{{ upload_allowed }}',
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
INSERT INTO awscc.workspacesweb.user_settings (
  AdditionalEncryptionContext,
  CookieSynchronizationConfiguration,
  CopyAllowed,
  CustomerManagedKey,
  DisconnectTimeoutInMinutes,
  DownloadAllowed,
  IdleDisconnectTimeoutInMinutes,
  PasteAllowed,
  PrintAllowed,
  Tags,
  ToolbarConfiguration,
  UploadAllowed,
  DeepLinkAllowed,
  region
)
SELECT
  '{{ additional_encryption_context }}',
  '{{ cookie_synchronization_configuration }}',
  '{{ copy_allowed }}',
  '{{ customer_managed_key }}',
  '{{ disconnect_timeout_in_minutes }}',
  '{{ download_allowed }}',
  '{{ idle_disconnect_timeout_in_minutes }}',
  '{{ paste_allowed }}',
  '{{ print_allowed }}',
  '{{ tags }}',
  '{{ toolbar_configuration }}',
  '{{ upload_allowed }}',
  '{{ deep_link_allowed }}',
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
  - name: user_setting
    props:
      - name: additional_encryption_context
        value: {}
      - name: cookie_synchronization_configuration
        value:
          allowlist:
            - domain: '{{ domain }}'
              name: '{{ name }}'
              path: '{{ path }}'
          blocklist:
            - null
      - name: copy_allowed
        value: '{{ copy_allowed }}'
      - name: customer_managed_key
        value: '{{ customer_managed_key }}'
      - name: disconnect_timeout_in_minutes
        value: null
      - name: download_allowed
        value: null
      - name: idle_disconnect_timeout_in_minutes
        value: null
      - name: paste_allowed
        value: null
      - name: print_allowed
        value: null
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: toolbar_configuration
        value:
          toolbar_type: '{{ toolbar_type }}'
          visual_mode: '{{ visual_mode }}'
          hidden_toolbar_items:
            - '{{ hidden_toolbar_items[0] }}'
          max_display_resolution: '{{ max_display_resolution }}'
      - name: upload_allowed
        value: null
      - name: deep_link_allowed
        value: null`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>user_setting</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.workspacesweb.user_settings
SET PatchDocument = string('{{ {
    "AdditionalEncryptionContext": additional_encryption_context,
    "CookieSynchronizationConfiguration": cookie_synchronization_configuration,
    "CopyAllowed": copy_allowed,
    "CustomerManagedKey": customer_managed_key,
    "DisconnectTimeoutInMinutes": disconnect_timeout_in_minutes,
    "DownloadAllowed": download_allowed,
    "IdleDisconnectTimeoutInMinutes": idle_disconnect_timeout_in_minutes,
    "PasteAllowed": paste_allowed,
    "PrintAllowed": print_allowed,
    "Tags": tags,
    "ToolbarConfiguration": toolbar_configuration,
    "UploadAllowed": upload_allowed,
    "DeepLinkAllowed": deep_link_allowed
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ user_settings_arn }}'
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
DELETE FROM awscc.workspacesweb.user_settings
WHERE
  Identifier = '{{ user_settings_arn }}' AND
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

To operate on the <code>user_settings</code> resource, the following permissions are required:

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
workspaces-web:CreateUserSettings,
workspaces-web:GetUserSettings,
workspaces-web:ListTagsForResource,
workspaces-web:TagResource,
kms:DescribeKey,
kms:GenerateDataKey,
kms:Decrypt,
kms:GenerateDataKeyWithoutPlaintext,
kms:ReEncryptTo,
kms:ReEncryptFrom
```

</TabItem>
<TabItem value="read">

```json
workspaces-web:GetUserSettings,
workspaces-web:ListTagsForResource,
kms:CreateGrant,
kms:DescribeKey,
kms:GenerateDataKey,
kms:Decrypt
```

</TabItem>
<TabItem value="update">

```json
workspaces-web:UpdateUserSettings,
workspaces-web:TagResource,
workspaces-web:UntagResource,
workspaces-web:GetUserSettings,
workspaces-web:ListTagsForResource,
kms:CreateGrant,
kms:DescribeKey,
kms:GenerateDataKey,
kms:Decrypt
```

</TabItem>
<TabItem value="delete">

```json
workspaces-web:GetUserSettings,
workspaces-web:DeleteUserSettings,
kms:CreateGrant,
kms:DescribeKey,
kms:GenerateDataKey,
kms:Decrypt
```

</TabItem>
<TabItem value="list">

```json
workspaces-web:ListUserSettings,
kms:CreateGrant,
kms:DescribeKey,
kms:GenerateDataKey,
kms:Decrypt
```

</TabItem>
</Tabs>