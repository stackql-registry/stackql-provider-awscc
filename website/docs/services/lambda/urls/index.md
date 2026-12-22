---
title: urls
hide_title: false
hide_table_of_contents: false
keywords:
  - urls
  - lambda
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the urls resource in the awscc lambda service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>url</code> resource or lists <code>urls</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>urls</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Lambda::Url</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.lambda.urls" /></td></tr>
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
    "name": "target_function_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the function associated with the Function URL."
  },
  {
    "name": "qualifier",
    "type": "string",
    "description": "The alias qualifier for the target function. If TargetFunctionArn is unqualified then Qualifier must be passed."
  },
  {
    "name": "auth_type",
    "type": "string",
    "description": "Can be either AWS_IAM if the requests are authorized via IAM, or NONE if no authorization is configured on the Function URL."
  },
  {
    "name": "invoke_mode",
    "type": "string",
    "description": "The invocation mode for the function's URL. Set to BUFFERED if you want to buffer responses before returning them to the client. Set to RESPONSE_STREAM if you want to stream responses, allowing faster time to first byte and larger response payload sizes. If not set, defaults to BUFFERED."
  },
  {
    "name": "function_arn",
    "type": "string",
    "description": "The full Amazon Resource Name (ARN) of the function associated with the Function URL."
  },
  {
    "name": "function_url",
    "type": "string",
    "description": "The generated url for this resource."
  },
  {
    "name": "cors",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "allow_credentials",
        "type": "boolean",
        "description": "Specifies whether credentials are included in the CORS request."
      },
      {
        "name": "allow_headers",
        "type": "array",
        "description": "Represents a collection of allowed headers."
      },
      {
        "name": "allow_methods",
        "type": "array",
        "description": "Represents a collection of allowed HTTP methods."
      },
      {
        "name": "allow_origins",
        "type": "array",
        "description": "Represents a collection of allowed origins."
      },
      {
        "name": "expose_headers",
        "type": "array",
        "description": "Represents a collection of exposed headers."
      },
      {
        "name": "max_age",
        "type": "integer",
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
    "name": "function_arn",
    "type": "string",
    "description": "The full Amazon Resource Name (ARN) of the function associated with the Function URL."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-lambda-url.html"><code>AWS::Lambda::Url</code></a>.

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
    <td><code>urls</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="TargetFunctionArn, AuthType, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>urls</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>urls</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>urls_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>urls</code></td>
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

Gets all properties from an individual <code>url</code>.
```sql
SELECT
  region,
  target_function_arn,
  qualifier,
  auth_type,
  invoke_mode,
  function_arn,
  function_url,
  cors
FROM awscc.lambda.urls
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ function_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>urls</code> in a region.
```sql
SELECT
  region,
  function_arn
FROM awscc.lambda.urls_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>url</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.lambda.urls (
  TargetFunctionArn,
  AuthType,
  region
)
SELECT
  '{{ target_function_arn }}',
  '{{ auth_type }}',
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
INSERT INTO awscc.lambda.urls (
  TargetFunctionArn,
  Qualifier,
  AuthType,
  InvokeMode,
  Cors,
  region
)
SELECT
  '{{ target_function_arn }}',
  '{{ qualifier }}',
  '{{ auth_type }}',
  '{{ invoke_mode }}',
  '{{ cors }}',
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
  - name: url
    props:
      - name: target_function_arn
        value: '{{ target_function_arn }}'
      - name: qualifier
        value: '{{ qualifier }}'
      - name: auth_type
        value: '{{ auth_type }}'
      - name: invoke_mode
        value: '{{ invoke_mode }}'
      - name: cors
        value:
          allow_credentials: '{{ allow_credentials }}'
          allow_headers:
            - '{{ allow_headers[0] }}'
          allow_methods:
            - '{{ allow_methods[0] }}'
          allow_origins:
            - '{{ allow_origins[0] }}'
          expose_headers:
            - '{{ expose_headers[0] }}'
          max_age: '{{ max_age }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>url</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.lambda.urls
SET PatchDocument = string('{{ {
    "AuthType": auth_type,
    "InvokeMode": invoke_mode,
    "Cors": cors
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ function_arn }}'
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
DELETE FROM awscc.lambda.urls
WHERE
  Identifier = '{{ function_arn }}' AND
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

To operate on the <code>urls</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Update', value: 'update', },
      { label: 'List', value: 'list', },
      { label: 'Delete', value: 'delete', },
    ]
}>
<TabItem value="create">

```json
lambda:CreateFunctionUrlConfig
```

</TabItem>
<TabItem value="read">

```json
lambda:GetFunctionUrlConfig
```

</TabItem>
<TabItem value="update">

```json
lambda:UpdateFunctionUrlConfig
```

</TabItem>
<TabItem value="list">

```json
lambda:ListFunctionUrlConfigs
```

</TabItem>
<TabItem value="delete">

```json
lambda:DeleteFunctionUrlConfig
```

</TabItem>
</Tabs>