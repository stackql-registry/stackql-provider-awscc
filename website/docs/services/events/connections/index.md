---
title: connections
hide_title: false
hide_table_of_contents: false
keywords:
  - connections
  - events
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the connections resource in the awscc events service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>connection</code> resource or lists <code>connections</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>connections</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Events::Connection.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.events.connections" /></td></tr>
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
    "name": "name",
    "type": "string",
    "description": "Name of the connection."
  },
  {
    "name": "arn",
    "type": "string",
    "description": "The arn of the connection resource."
  },
  {
    "name": "arn_for_policy",
    "type": "string",
    "description": "The arn of the connection resource to be used in IAM policies."
  },
  {
    "name": "secret_arn",
    "type": "string",
    "description": "The arn of the secrets manager secret created in the customer account."
  },
  {
    "name": "description",
    "type": "string",
    "description": "Description of the connection."
  },
  {
    "name": "authorization_type",
    "type": "string",
    "description": ""
  },
  {
    "name": "auth_parameters",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "api_key_auth_parameters",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "api_key_name",
            "type": "string",
            "description": ""
          },
          {
            "name": "api_key_value",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "basic_auth_parameters",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "username",
            "type": "string",
            "description": ""
          },
          {
            "name": "password",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "oauth_parameters",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "client_parameters",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "client_id",
                "type": "string",
                "description": ""
              },
              {
                "name": "client_secret",
                "type": "string",
                "description": ""
              }
            ]
          },
          {
            "name": "authorization_endpoint",
            "type": "string",
            "description": ""
          },
          {
            "name": "http_method",
            "type": "string",
            "description": ""
          },
          {
            "name": "oauth_http_parameters",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "header_parameters",
                "type": "array",
                "description": ""
              },
              {
                "name": "query_string_parameters",
                "type": "array",
                "description": ""
              },
              {
                "name": "body_parameters",
                "type": "array",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "invocation_http_parameters",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "header_parameters",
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
              },
              {
                "name": "is_value_secret",
                "type": "boolean",
                "description": ""
              }
            ]
          },
          {
            "name": "query_string_parameters",
            "type": "array",
            "description": ""
          },
          {
            "name": "body_parameters",
            "type": "array",
            "description": ""
          }
        ]
      },
      {
        "name": "connectivity_parameters",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "resource_parameters",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "resource_configuration_arn",
                "type": "string",
                "description": ""
              },
              {
                "name": "resource_association_arn",
                "type": "string",
                "description": ""
              }
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "invocation_connectivity_parameters",
    "type": "object",
    "description": "The private resource the HTTP request will be sent to.",
    "children": [
      {
        "name": "resource_parameters",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "resource_configuration_arn",
            "type": "string",
            "description": ""
          },
          {
            "name": "resource_association_arn",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "kms_key_identifier",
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
    "name": "name",
    "type": "string",
    "description": "Name of the connection."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-events-connection.html"><code>AWS::Events::Connection</code></a>.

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
    <td><code>connections</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>connections</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>connections</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>connections_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>connections</code></td>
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

Gets all properties from an individual <code>connection</code>.
```sql
SELECT
  region,
  name,
  arn,
  arn_for_policy,
  secret_arn,
  description,
  authorization_type,
  auth_parameters,
  invocation_connectivity_parameters,
  kms_key_identifier
FROM awscc.events.connections
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>connections</code> in a region.
```sql
SELECT
  region,
  name
FROM awscc.events.connections_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>connection</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.events.connections (
  Name,
  Description,
  AuthorizationType,
  AuthParameters,
  InvocationConnectivityParameters,
  KmsKeyIdentifier,
  region
)
SELECT
  '{{ name }}',
  '{{ description }}',
  '{{ authorization_type }}',
  '{{ auth_parameters }}',
  '{{ invocation_connectivity_parameters }}',
  '{{ kms_key_identifier }}',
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
INSERT INTO awscc.events.connections (
  Name,
  Description,
  AuthorizationType,
  AuthParameters,
  InvocationConnectivityParameters,
  KmsKeyIdentifier,
  region
)
SELECT
  '{{ name }}',
  '{{ description }}',
  '{{ authorization_type }}',
  '{{ auth_parameters }}',
  '{{ invocation_connectivity_parameters }}',
  '{{ kms_key_identifier }}',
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
  - name: connection
    props:
      - name: name
        value: '{{ name }}'
      - name: description
        value: '{{ description }}'
      - name: authorization_type
        value: '{{ authorization_type }}'
      - name: auth_parameters
        value:
          api_key_auth_parameters:
            api_key_name: '{{ api_key_name }}'
            api_key_value: '{{ api_key_value }}'
          basic_auth_parameters:
            username: '{{ username }}'
            password: '{{ password }}'
          oauth_parameters:
            client_parameters:
              client_id: '{{ client_id }}'
              client_secret: '{{ client_secret }}'
            authorization_endpoint: '{{ authorization_endpoint }}'
            http_method: '{{ http_method }}'
            oauth_http_parameters:
              header_parameters:
                - key: '{{ key }}'
                  value: '{{ value }}'
                  is_value_secret: '{{ is_value_secret }}'
              query_string_parameters:
                - null
              body_parameters:
                - null
          invocation_http_parameters: null
          connectivity_parameters:
            resource_parameters:
              resource_configuration_arn: '{{ resource_configuration_arn }}'
              resource_association_arn: '{{ resource_association_arn }}'
      - name: invocation_connectivity_parameters
        value:
          resource_parameters: null
      - name: kms_key_identifier
        value: '{{ kms_key_identifier }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>connection</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.events.connections
SET PatchDocument = string('{{ {
    "Description": description,
    "AuthorizationType": authorization_type,
    "KmsKeyIdentifier": kms_key_identifier
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ name }}'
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
DELETE FROM awscc.events.connections
WHERE
  Identifier = '{{ name }}' AND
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

To operate on the <code>connections</code> resource, the following permissions are required:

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
events:CreateConnection,
events:DescribeConnection,
secretsmanager:CreateSecret,
secretsmanager:GetSecretValue,
secretsmanager:PutSecretValue,
iam:CreateServiceLinkedRole,
kms:DescribeKey,
kms:GenerateDataKey
```

</TabItem>
<TabItem value="read">

```json
events:DescribeConnection,
kms:Decrypt
```

</TabItem>
<TabItem value="update">

```json
events:UpdateConnection,
events:DescribeConnection,
secretsmanager:CreateSecret,
secretsmanager:UpdateSecret,
secretsmanager:GetSecretValue,
secretsmanager:PutSecretValue,
kms:Decrypt,
kms:DescribeKey,
kms:Encrypt,
kms:GenerateDataKey
```

</TabItem>
<TabItem value="delete">

```json
events:DeleteConnection,
events:DescribeConnection
```

</TabItem>
<TabItem value="list">

```json
events:ListConnections
```

</TabItem>
</Tabs>