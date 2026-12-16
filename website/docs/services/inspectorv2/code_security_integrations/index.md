---
title: code_security_integrations
hide_title: false
hide_table_of_contents: false
keywords:
  - code_security_integrations
  - inspectorv2
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the code_security_integrations resource in the awscc inspectorv2 service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>code_security_integration</code> resource or lists <code>code_security_integrations</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>code_security_integrations</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Inspector CodeSecurityIntegration resource schema</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.inspectorv2.code_security_integrations" /></td></tr>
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
    "description": "Code Security Integration name"
  },
  {
    "name": "type",
    "type": "string",
    "description": "Integration Type"
  },
  {
    "name": "create_integration_details",
    "type": "object",
    "description": "Create Integration Details",
    "children": [
      {
        "name": "gitlab_self_managed",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "instance_url",
            "type": "string",
            "description": ""
          },
          {
            "name": "access_token",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "update_integration_details",
    "type": "object",
    "description": "Update Integration Details",
    "children": [
      {
        "name": "gitlab_self_managed",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "auth_code",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "github",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "code",
            "type": "string",
            "description": ""
          },
          {
            "name": "installation_id",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "status",
    "type": "string",
    "description": "Integration Status"
  },
  {
    "name": "status_reason",
    "type": "string",
    "description": "Reason for the current status"
  },
  {
    "name": "arn",
    "type": "string",
    "description": "Code Security Integration ARN"
  },
  {
    "name": "authorization_url",
    "type": "string",
    "description": "Authorization URL for OAuth flow"
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "Creation timestamp"
  },
  {
    "name": "last_updated_at",
    "type": "string",
    "description": "Last update timestamp"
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
    "name": "arn",
    "type": "string",
    "description": "Code Security Integration ARN"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-inspectorv2-codesecurityintegration.html"><code>AWS::InspectorV2::CodeSecurityIntegration</code></a>.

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
    <td><code>code_security_integrations</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>code_security_integrations</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>code_security_integrations</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>code_security_integrations_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>code_security_integrations</code></td>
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

Gets all properties from an individual <code>code_security_integration</code>.
```sql
SELECT
  region,
  name,
  type,
  create_integration_details,
  update_integration_details,
  status,
  status_reason,
  arn,
  authorization_url,
  created_at,
  last_updated_at,
  tags
FROM awscc.inspectorv2.code_security_integrations
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>code_security_integrations</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.inspectorv2.code_security_integrations_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>code_security_integration</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.inspectorv2.code_security_integrations (
  Name,
  Type,
  CreateIntegrationDetails,
  UpdateIntegrationDetails,
  Tags,
  region
)
SELECT
  '{{ name }}',
  '{{ type }}',
  '{{ create_integration_details }}',
  '{{ update_integration_details }}',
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
INSERT INTO awscc.inspectorv2.code_security_integrations (
  Name,
  Type,
  CreateIntegrationDetails,
  UpdateIntegrationDetails,
  Tags,
  region
)
SELECT
  '{{ name }}',
  '{{ type }}',
  '{{ create_integration_details }}',
  '{{ update_integration_details }}',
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
  - name: code_security_integration
    props:
      - name: name
        value: '{{ name }}'
      - name: type
        value: '{{ type }}'
      - name: create_integration_details
        value:
          gitlab_self_managed:
            instance_url: '{{ instance_url }}'
            access_token: '{{ access_token }}'
      - name: update_integration_details
        value:
          gitlab_self_managed:
            auth_code: '{{ auth_code }}'
          github:
            code: '{{ code }}'
            installation_id: '{{ installation_id }}'
      - name: tags
        value: {}`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>code_security_integration</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.inspectorv2.code_security_integrations
SET PatchDocument = string('{{ {
    "Name": name,
    "Type": type,
    "UpdateIntegrationDetails": update_integration_details
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}'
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
DELETE FROM awscc.inspectorv2.code_security_integrations
WHERE
  Identifier = '{{ arn }}' AND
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

To operate on the <code>code_security_integrations</code> resource, the following permissions are required:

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
inspector2:CreateCodeSecurityIntegration,
inspector2:GetCodeSecurityIntegration,
inspector2:TagResource
```

</TabItem>
<TabItem value="read">

```json
inspector2:GetCodeSecurityIntegration,
inspector2:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
inspector2:UpdateCodeSecurityIntegration,
inspector2:GetCodeSecurityIntegration,
inspector2:ListTagsForResource,
inspector2:TagResource,
inspector2:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
inspector2:DeleteCodeSecurityIntegration,
inspector2:GetCodeSecurityIntegration
```

</TabItem>
<TabItem value="list">

```json
inspector2:ListCodeSecurityIntegrations
```

</TabItem>
</Tabs>