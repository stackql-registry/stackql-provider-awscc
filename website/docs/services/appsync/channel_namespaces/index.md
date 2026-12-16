---
title: channel_namespaces
hide_title: false
hide_table_of_contents: false
keywords:
  - channel_namespaces
  - appsync
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the channel_namespaces resource in the awscc appsync service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>channel_namespace</code> resource or lists <code>channel_namespaces</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>channel_namespaces</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource schema for AppSync ChannelNamespace</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.appsync.channel_namespaces" /></td></tr>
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
    "name": "api_id",
    "type": "string",
    "description": "AppSync Api Id that this Channel Namespace belongs to."
  },
  {
    "name": "name",
    "type": "string",
    "description": "Namespace indentifier."
  },
  {
    "name": "subscribe_auth_modes",
    "type": "array",
    "description": "List of AuthModes supported for Subscribe operations.",
    "children": [
      {
        "name": "auth_type",
        "type": "string",
        "description": "Security configuration for your AppSync API."
      }
    ]
  },
  {
    "name": "code_handlers",
    "type": "string",
    "description": "String of APPSYNC_JS code to be used by the handlers."
  },
  {
    "name": "code_s3_location",
    "type": "string",
    "description": "The Amazon S3 endpoint where the code is located."
  },
  {
    "name": "channel_namespace_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) for the Channel Namespace."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An arbitrary set of tags (key-value pairs) for this AppSync API.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "A string used to identify this tag. You can specify a maximum of 128 characters for a tag key."
      },
      {
        "name": "value",
        "type": "string",
        "description": "A string containing the value for this tag. You can specify a maximum of 256 characters for a tag value."
      }
    ]
  },
  {
    "name": "handler_configs",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "on_publish",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "behavior",
            "type": "string",
            "description": "Integration behavior for a handler configuration."
          },
          {
            "name": "integration",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "data_source_name",
                "type": "string",
                "description": "Data source to invoke for this integration."
              },
              {
                "name": "lambda_config",
                "type": "object",
                "description": ""
              }
            ]
          }
        ]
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
    "name": "name",
    "type": "string",
    "description": "Namespace indentifier."
  },
  {
    "name": "channel_namespace_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) for the Channel Namespace."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-appsync-channelnamespace.html"><code>AWS::AppSync::ChannelNamespace</code></a>.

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
    <td><code>channel_namespaces</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="ApiId, Name, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>channel_namespaces</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>channel_namespaces</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>channel_namespaces_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>channel_namespaces</code></td>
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

Gets all properties from an individual <code>channel_namespace</code>.
```sql
SELECT
  region,
  api_id,
  name,
  subscribe_auth_modes,
  publish_auth_modes,
  code_handlers,
  code_s3_location,
  channel_namespace_arn,
  tags,
  handler_configs
FROM awscc.appsync.channel_namespaces
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ channel_namespace_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>channel_namespaces</code> in a region.
```sql
SELECT
  region,
  channel_namespace_arn
FROM awscc.appsync.channel_namespaces_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>channel_namespace</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.appsync.channel_namespaces (
  ApiId,
  Name,
  region
)
SELECT
  '{{ api_id }}',
  '{{ name }}',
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
INSERT INTO awscc.appsync.channel_namespaces (
  ApiId,
  Name,
  SubscribeAuthModes,
  PublishAuthModes,
  CodeHandlers,
  CodeS3Location,
  Tags,
  HandlerConfigs,
  region
)
SELECT
  '{{ api_id }}',
  '{{ name }}',
  '{{ subscribe_auth_modes }}',
  '{{ publish_auth_modes }}',
  '{{ code_handlers }}',
  '{{ code_s3_location }}',
  '{{ tags }}',
  '{{ handler_configs }}',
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
  - name: channel_namespace
    props:
      - name: api_id
        value: '{{ api_id }}'
      - name: name
        value: '{{ name }}'
      - name: subscribe_auth_modes
        value:
          - auth_type: '{{ auth_type }}'
      - name: publish_auth_modes
        value: null
      - name: code_handlers
        value: '{{ code_handlers }}'
      - name: code_s3_location
        value: '{{ code_s3_location }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: handler_configs
        value:
          on_publish:
            behavior: '{{ behavior }}'
            integration:
              data_source_name: '{{ data_source_name }}'
              lambda_config:
                invoke_type: '{{ invoke_type }}'
          on_subscribe: null`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>channel_namespace</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.appsync.channel_namespaces
SET PatchDocument = string('{{ {
    "SubscribeAuthModes": subscribe_auth_modes,
    "PublishAuthModes": publish_auth_modes,
    "CodeHandlers": code_handlers,
    "CodeS3Location": code_s3_location,
    "Tags": tags,
    "HandlerConfigs": handler_configs
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ channel_namespace_arn }}'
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
DELETE FROM awscc.appsync.channel_namespaces
WHERE
  Identifier = '{{ channel_namespace_arn }}' AND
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

To operate on the <code>channel_namespaces</code> resource, the following permissions are required:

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
appsync:CreateChannelNamespace,
appsync:TagResource,
appsync:GetChannelNamespace,
s3:GetObject
```

</TabItem>
<TabItem value="read">

```json
appsync:GetChannelNamespace,
appsync:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
appsync:UpdateChannelNamespace,
appsync:TagResource,
appsync:UntagResource,
appsync:GetChannelNamespace,
s3:GetObject
```

</TabItem>
<TabItem value="delete">

```json
appsync:DeleteChannelNamespace,
appsync:UntagResource
```

</TabItem>
<TabItem value="list">

```json
appsync:ListChannelNamespaces
```

</TabItem>
</Tabs>