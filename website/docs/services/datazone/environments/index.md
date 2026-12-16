---
title: environments
hide_title: false
hide_table_of_contents: false
keywords:
  - environments
  - datazone
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the environments resource in the awscc datazone service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>environment</code> resource or lists <code>environments</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>environments</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::DataZone::Environment Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.datazone.environments" /></td></tr>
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
    "name": "aws_account_id",
    "type": "string",
    "description": "The AWS account in which the Amazon DataZone environment is created."
  },
  {
    "name": "aws_account_region",
    "type": "string",
    "description": "The AWS region in which the Amazon DataZone environment is created."
  },
  {
    "name": "environment_account_identifier",
    "type": "string",
    "description": "The AWS account in which the Amazon DataZone environment is created."
  },
  {
    "name": "environment_account_region",
    "type": "string",
    "description": "The AWS region in which the Amazon DataZone environment is created."
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "The timestamp of when the environment was created."
  },
  {
    "name": "created_by",
    "type": "string",
    "description": "The Amazon DataZone user who created the environment."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of the Amazon DataZone environment."
  },
  {
    "name": "domain_id",
    "type": "string",
    "description": "The identifier of the Amazon DataZone domain in which the environment is created."
  },
  {
    "name": "domain_identifier",
    "type": "string",
    "description": "The identifier of the Amazon DataZone domain in which the environment would be created."
  },
  {
    "name": "environment_blueprint_id",
    "type": "string",
    "description": "The ID of the blueprint with which the Amazon DataZone environment was created."
  },
  {
    "name": "environment_profile_id",
    "type": "string",
    "description": "The ID of the environment profile with which the Amazon DataZone environment was created."
  },
  {
    "name": "environment_profile_identifier",
    "type": "string",
    "description": "The ID of the environment profile with which the Amazon DataZone environment would be created."
  },
  {
    "name": "glossary_terms",
    "type": "array",
    "description": "The glossary terms that can be used in the Amazon DataZone environment."
  },
  {
    "name": "environment_role_arn",
    "type": "string",
    "description": "Environment role arn for custom aws environment permissions"
  },
  {
    "name": "id",
    "type": "string",
    "description": "The ID of the Amazon DataZone environment."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of the environment."
  },
  {
    "name": "project_id",
    "type": "string",
    "description": "The ID of the Amazon DataZone project in which the environment is created."
  },
  {
    "name": "project_identifier",
    "type": "string",
    "description": "The ID of the Amazon DataZone project in which the environment would be created."
  },
  {
    "name": "provider",
    "type": "string",
    "description": "The provider of the Amazon DataZone environment."
  },
  {
    "name": "status",
    "type": "string",
    "description": "The status of the Amazon DataZone environment."
  },
  {
    "name": "updated_at",
    "type": "string",
    "description": "The timestamp of when the environment was updated."
  },
  {
    "name": "user_parameters",
    "type": "array",
    "description": "The user parameters of the Amazon DataZone environment.",
    "children": [
      {
        "name": "name",
        "type": "string",
        "description": "The name of an environment parameter."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value of an environment parameter."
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
    "name": "domain_id",
    "type": "string",
    "description": "The identifier of the Amazon DataZone domain in which the environment is created."
  },
  {
    "name": "id",
    "type": "string",
    "description": "The ID of the Amazon DataZone environment."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-datazone-environment.html"><code>AWS::DataZone::Environment</code></a>.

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
    <td><code>environments</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, ProjectIdentifier, DomainIdentifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>environments</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>environments</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>environments_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>environments</code></td>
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

Gets all properties from an individual <code>environment</code>.
```sql
SELECT
  region,
  aws_account_id,
  aws_account_region,
  environment_account_identifier,
  environment_account_region,
  created_at,
  created_by,
  description,
  domain_id,
  domain_identifier,
  environment_blueprint_id,
  environment_profile_id,
  environment_profile_identifier,
  glossary_terms,
  environment_role_arn,
  id,
  name,
  project_id,
  project_identifier,
  provider,
  status,
  updated_at,
  user_parameters
FROM awscc.datazone.environments
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ domain_id }}|{{ id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>environments</code> in a region.
```sql
SELECT
  region,
  domain_id,
  id
FROM awscc.datazone.environments_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>environment</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.datazone.environments (
  DomainIdentifier,
  Name,
  ProjectIdentifier,
  region
)
SELECT
  '{{ domain_identifier }}',
  '{{ name }}',
  '{{ project_identifier }}',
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
INSERT INTO awscc.datazone.environments (
  EnvironmentAccountIdentifier,
  EnvironmentAccountRegion,
  Description,
  DomainIdentifier,
  EnvironmentProfileIdentifier,
  GlossaryTerms,
  EnvironmentRoleArn,
  Name,
  ProjectIdentifier,
  UserParameters,
  region
)
SELECT
  '{{ environment_account_identifier }}',
  '{{ environment_account_region }}',
  '{{ description }}',
  '{{ domain_identifier }}',
  '{{ environment_profile_identifier }}',
  '{{ glossary_terms }}',
  '{{ environment_role_arn }}',
  '{{ name }}',
  '{{ project_identifier }}',
  '{{ user_parameters }}',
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
  - name: environment
    props:
      - name: environment_account_identifier
        value: '{{ environment_account_identifier }}'
      - name: environment_account_region
        value: '{{ environment_account_region }}'
      - name: description
        value: '{{ description }}'
      - name: domain_identifier
        value: '{{ domain_identifier }}'
      - name: environment_profile_identifier
        value: '{{ environment_profile_identifier }}'
      - name: glossary_terms
        value:
          - '{{ glossary_terms[0] }}'
      - name: environment_role_arn
        value: '{{ environment_role_arn }}'
      - name: name
        value: '{{ name }}'
      - name: project_identifier
        value: '{{ project_identifier }}'
      - name: user_parameters
        value:
          - name: '{{ name }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>environment</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.datazone.environments
SET PatchDocument = string('{{ {
    "Description": description,
    "GlossaryTerms": glossary_terms,
    "EnvironmentRoleArn": environment_role_arn,
    "Name": name
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ domain_id }}|{{ id }}'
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
DELETE FROM awscc.datazone.environments
WHERE
  Identifier = '{{ domain_id }}|{{ id }}' AND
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

To operate on the <code>environments</code> resource, the following permissions are required:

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
datazone:CreateEnvironment,
datazone:GetEnvironment,
datazone:DeleteEnvironment,
datazone:AssociateEnvironmentRole,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
datazone:GetEnvironment
```

</TabItem>
<TabItem value="update">

```json
datazone:UpdateEnvironment,
datazone:GetEnvironment,
datazone:DeleteEnvironment,
datazone:AssociateEnvironmentRole,
datazone:DisassociateEnvironmentRole,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
datazone:DeleteEnvironment,
datazone:GetEnvironment
```

</TabItem>
<TabItem value="list">

```json
datazone:ListEnvironments
```

</TabItem>
</Tabs>