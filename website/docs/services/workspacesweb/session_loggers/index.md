---
title: session_loggers
hide_title: false
hide_table_of_contents: false
keywords:
  - session_loggers
  - workspacesweb
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the session_loggers resource in the awscc workspacesweb service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>session_logger</code> resource or lists <code>session_loggers</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>session_loggers</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::WorkSpacesWeb::SessionLogger Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.workspacesweb.session_loggers" /></td></tr>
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
    "name": "creation_date",
    "type": "string",
    "description": ""
  },
  {
    "name": "customer_managed_key",
    "type": "string",
    "description": ""
  },
  {
    "name": "display_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "event_filter",
    "type": "object",
    "description": ""
  },
  {
    "name": "log_configuration",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "s3",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "bucket",
            "type": "string",
            "description": ""
          },
          {
            "name": "key_prefix",
            "type": "string",
            "description": ""
          },
          {
            "name": "bucket_owner",
            "type": "string",
            "description": ""
          },
          {
            "name": "log_file_format",
            "type": "string",
            "description": ""
          },
          {
            "name": "folder_structure",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "session_logger_arn",
    "type": "string",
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
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
<TabItem value="list">

<SchemaTable fields={[
  {
    "name": "session_logger_arn",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-workspacesweb-sessionlogger.html"><code>AWS::WorkSpacesWeb::SessionLogger</code></a>.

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
    <td><code>session_loggers</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="EventFilter, LogConfiguration, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>session_loggers</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>session_loggers</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>session_loggers_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>session_loggers</code></td>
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

Gets all properties from an individual <code>session_logger</code>.
```sql
SELECT
  region,
  additional_encryption_context,
  associated_portal_arns,
  creation_date,
  customer_managed_key,
  display_name,
  event_filter,
  log_configuration,
  session_logger_arn,
  tags
FROM awscc.workspacesweb.session_loggers
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ session_logger_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>session_loggers</code> in a region.
```sql
SELECT
  region,
  session_logger_arn
FROM awscc.workspacesweb.session_loggers_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>session_logger</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.workspacesweb.session_loggers (
  EventFilter,
  LogConfiguration,
  region
)
SELECT
  '{{ event_filter }}',
  '{{ log_configuration }}',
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
INSERT INTO awscc.workspacesweb.session_loggers (
  AdditionalEncryptionContext,
  CustomerManagedKey,
  DisplayName,
  EventFilter,
  LogConfiguration,
  Tags,
  region
)
SELECT
  '{{ additional_encryption_context }}',
  '{{ customer_managed_key }}',
  '{{ display_name }}',
  '{{ event_filter }}',
  '{{ log_configuration }}',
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
  - name: session_logger
    props:
      - name: additional_encryption_context
        value: {}
      - name: customer_managed_key
        value: '{{ customer_managed_key }}'
      - name: display_name
        value: '{{ display_name }}'
      - name: event_filter
        value: null
      - name: log_configuration
        value:
          s3:
            bucket: '{{ bucket }}'
            key_prefix: '{{ key_prefix }}'
            bucket_owner: '{{ bucket_owner }}'
            log_file_format: '{{ log_file_format }}'
            folder_structure: '{{ folder_structure }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>session_logger</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.workspacesweb.session_loggers
SET PatchDocument = string('{{ {
    "DisplayName": display_name,
    "EventFilter": event_filter,
    "LogConfiguration": log_configuration,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ session_logger_arn }}'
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
DELETE FROM awscc.workspacesweb.session_loggers
WHERE
  Identifier = '{{ session_logger_arn }}' AND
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

To operate on the <code>session_loggers</code> resource, the following permissions are required:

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
workspaces-web:CreateSessionLogger,
workspaces-web:GetSessionLogger,
workspaces-web:ListSessionLoggers,
workspaces-web:ListTagsForResource,
workspaces-web:TagResource,
s3:PutObject,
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
workspaces-web:GetSessionLogger,
workspaces-web:ListTagsForResource,
kms:Decrypt
```

</TabItem>
<TabItem value="update">

```json
workspaces-web:UpdateSessionLogger,
workspaces-web:GetSessionLogger,
workspaces-web:ListSessionLoggers,
workspaces-web:TagResource,
workspaces-web:UntagResource,
workspaces-web:ListTagsForResource,
s3:PutObject,
kms:GenerateDataKey,
kms:Decrypt
```

</TabItem>
<TabItem value="delete">

```json
workspaces-web:GetSessionLogger,
workspaces-web:DeleteSessionLogger,
kms:Decrypt
```

</TabItem>
<TabItem value="list">

```json
workspaces-web:ListSessionLoggers,
kms:Decrypt
```

</TabItem>
</Tabs>