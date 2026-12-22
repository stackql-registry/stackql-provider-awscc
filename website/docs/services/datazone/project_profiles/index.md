---
title: project_profiles
hide_title: false
hide_table_of_contents: false
keywords:
  - project_profiles
  - datazone
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the project_profiles resource in the awscc datazone service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>project_profile</code> resource or lists <code>project_profiles</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>project_profiles</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::DataZone::ProjectProfile Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.datazone.project_profiles" /></td></tr>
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
    "name": "created_at",
    "type": "string",
    "description": ""
  },
  {
    "name": "created_by",
    "type": "string",
    "description": ""
  },
  {
    "name": "description",
    "type": "string",
    "description": ""
  },
  {
    "name": "domain_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "domain_identifier",
    "type": "string",
    "description": ""
  },
  {
    "name": "domain_unit_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "domain_unit_identifier",
    "type": "string",
    "description": ""
  },
  {
    "name": "environment_configurations",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "name",
        "type": "string",
        "description": ""
      },
      {
        "name": "id",
        "type": "string",
        "description": ""
      },
      {
        "name": "environment_blueprint_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "description",
        "type": "string",
        "description": ""
      },
      {
        "name": "deployment_mode",
        "type": "string",
        "description": ""
      },
      {
        "name": "configuration_parameters",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "ssm_path",
            "type": "string",
            "description": ""
          },
          {
            "name": "parameter_overrides",
            "type": "array",
            "description": "",
            "children": [
              {
                "name": "name",
                "type": "string",
                "description": ""
              },
              {
                "name": "value",
                "type": "string",
                "description": ""
              },
              {
                "name": "is_editable",
                "type": "boolean",
                "description": ""
              }
            ]
          },
          {
            "name": "resolved_parameters",
            "type": "array",
            "description": ""
          }
        ]
      },
      {
        "name": "aws_account",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "aws_account_id",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "aws_region",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "region_name",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "deployment_order",
        "type": "number",
        "description": ""
      }
    ]
  },
  {
    "name": "id",
    "type": "string",
    "description": ""
  },
  {
    "name": "identifier",
    "type": "string",
    "description": ""
  },
  {
    "name": "last_updated_at",
    "type": "string",
    "description": ""
  },
  {
    "name": "name",
    "type": "string",
    "description": ""
  },
  {
    "name": "status",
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
    "name": "domain_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "domain_identifier",
    "type": "string",
    "description": ""
  },
  {
    "name": "id",
    "type": "string",
    "description": ""
  },
  {
    "name": "identifier",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-datazone-projectprofile.html"><code>AWS::DataZone::ProjectProfile</code></a>.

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
    <td><code>project_profiles</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>project_profiles</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>project_profiles</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>project_profiles_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>project_profiles</code></td>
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

Gets all properties from an individual <code>project_profile</code>.
```sql
SELECT
  region,
  created_at,
  created_by,
  description,
  domain_id,
  domain_identifier,
  domain_unit_id,
  domain_unit_identifier,
  environment_configurations,
  id,
  identifier,
  last_updated_at,
  name,
  status
FROM awscc.datazone.project_profiles
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ domain_identifier }}|{{ identifier }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>project_profiles</code> in a region.
```sql
SELECT
  region,
  domain_identifier,
  identifier
FROM awscc.datazone.project_profiles_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>project_profile</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.datazone.project_profiles (
  Name,
  region
)
SELECT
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
INSERT INTO awscc.datazone.project_profiles (
  Description,
  DomainIdentifier,
  DomainUnitIdentifier,
  EnvironmentConfigurations,
  Name,
  Status,
  region
)
SELECT
  '{{ description }}',
  '{{ domain_identifier }}',
  '{{ domain_unit_identifier }}',
  '{{ environment_configurations }}',
  '{{ name }}',
  '{{ status }}',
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
  - name: project_profile
    props:
      - name: description
        value: '{{ description }}'
      - name: domain_identifier
        value: '{{ domain_identifier }}'
      - name: domain_unit_identifier
        value: '{{ domain_unit_identifier }}'
      - name: environment_configurations
        value:
          - name: '{{ name }}'
            id: '{{ id }}'
            environment_blueprint_id: '{{ environment_blueprint_id }}'
            description: '{{ description }}'
            deployment_mode: '{{ deployment_mode }}'
            configuration_parameters:
              ssm_path: '{{ ssm_path }}'
              parameter_overrides:
                - name: '{{ name }}'
                  value: '{{ value }}'
                  is_editable: '{{ is_editable }}'
              resolved_parameters:
                - null
            aws_account:
              aws_account_id: '{{ aws_account_id }}'
            aws_region:
              region_name: '{{ region_name }}'
            deployment_order: null
      - name: name
        value: '{{ name }}'
      - name: status
        value: '{{ status }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>project_profile</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.datazone.project_profiles
SET PatchDocument = string('{{ {
    "Description": description,
    "DomainUnitIdentifier": domain_unit_identifier,
    "Name": name,
    "Status": status
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ domain_identifier }}|{{ identifier }}'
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
DELETE FROM awscc.datazone.project_profiles
WHERE
  Identifier = '{{ domain_identifier }}|{{ identifier }}' AND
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

To operate on the <code>project_profiles</code> resource, the following permissions are required:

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
datazone:CreateProjectProfile,
datazone:GetProjectProfile,
ssm:GetParameter
```

</TabItem>
<TabItem value="read">

```json
datazone:GetProjectProfile,
ssm:GetParameter
```

</TabItem>
<TabItem value="update">

```json
datazone:UpdateProjectProfile,
datazone:GetProjectProfile,
ssm:GetParameter
```

</TabItem>
<TabItem value="delete">

```json
datazone:DeleteProjectProfile,
datazone:GetProjectProfile
```

</TabItem>
<TabItem value="list">

```json
datazone:ListProjectProfiles
```

</TabItem>
</Tabs>