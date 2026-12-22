---
title: environment_profiles
hide_title: false
hide_table_of_contents: false
keywords:
  - environment_profiles
  - datazone
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the environment_profiles resource in the awscc datazone service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>environment_profile</code> resource or lists <code>environment_profiles</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>environment_profiles</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>AWS Datazone Environment Profile is pre-configured set of resources and blueprints that provide reusable templates for creating environments.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.datazone.environment_profiles" /></td></tr>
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
    "description": "The AWS region in which this environment profile is created."
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "The timestamp of when this environment profile was created."
  },
  {
    "name": "created_by",
    "type": "string",
    "description": "The Amazon DataZone user who created this environment profile."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of this Amazon DataZone environment profile."
  },
  {
    "name": "domain_id",
    "type": "string",
    "description": "The ID of the Amazon DataZone domain in which this environment profile is created."
  },
  {
    "name": "domain_identifier",
    "type": "string",
    "description": "The ID of the Amazon DataZone domain in which this environment profile is created."
  },
  {
    "name": "environment_blueprint_id",
    "type": "string",
    "description": "The ID of the blueprint with which this environment profile is created."
  },
  {
    "name": "environment_blueprint_identifier",
    "type": "string",
    "description": "The ID of the blueprint with which this environment profile is created."
  },
  {
    "name": "id",
    "type": "string",
    "description": "The ID of this Amazon DataZone environment profile."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of this Amazon DataZone environment profile."
  },
  {
    "name": "project_id",
    "type": "string",
    "description": "The identifier of the project in which to create the environment profile."
  },
  {
    "name": "project_identifier",
    "type": "string",
    "description": "The identifier of the project in which to create the environment profile."
  },
  {
    "name": "updated_at",
    "type": "string",
    "description": "The timestamp of when this environment profile was updated."
  },
  {
    "name": "user_parameters",
    "type": "array",
    "description": "The user parameters of this Amazon DataZone environment profile.",
    "children": [
      {
        "name": "name",
        "type": "string",
        "description": "The name of an environment profile parameter."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value of an environment profile parameter."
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
    "description": "The ID of the Amazon DataZone domain in which this environment profile is created."
  },
  {
    "name": "id",
    "type": "string",
    "description": "The ID of this Amazon DataZone environment profile."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-datazone-environmentprofile.html"><code>AWS::DataZone::EnvironmentProfile</code></a>.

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
    <td><code>environment_profiles</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="EnvironmentBlueprintIdentifier, ProjectIdentifier, DomainIdentifier, AwsAccountId, AwsAccountRegion, Name, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>environment_profiles</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>environment_profiles</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>environment_profiles_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>environment_profiles</code></td>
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

Gets all properties from an individual <code>environment_profile</code>.
```sql
SELECT
  region,
  aws_account_id,
  aws_account_region,
  created_at,
  created_by,
  description,
  domain_id,
  domain_identifier,
  environment_blueprint_id,
  environment_blueprint_identifier,
  id,
  name,
  project_id,
  project_identifier,
  updated_at,
  user_parameters
FROM awscc.datazone.environment_profiles
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ domain_id }}|{{ id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>environment_profiles</code> in a region.
```sql
SELECT
  region,
  domain_id,
  id
FROM awscc.datazone.environment_profiles_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>environment_profile</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.datazone.environment_profiles (
  AwsAccountId,
  AwsAccountRegion,
  DomainIdentifier,
  EnvironmentBlueprintIdentifier,
  Name,
  ProjectIdentifier,
  region
)
SELECT
  '{{ aws_account_id }}',
  '{{ aws_account_region }}',
  '{{ domain_identifier }}',
  '{{ environment_blueprint_identifier }}',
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
INSERT INTO awscc.datazone.environment_profiles (
  AwsAccountId,
  AwsAccountRegion,
  Description,
  DomainIdentifier,
  EnvironmentBlueprintIdentifier,
  Name,
  ProjectIdentifier,
  UserParameters,
  region
)
SELECT
  '{{ aws_account_id }}',
  '{{ aws_account_region }}',
  '{{ description }}',
  '{{ domain_identifier }}',
  '{{ environment_blueprint_identifier }}',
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
  - name: environment_profile
    props:
      - name: aws_account_id
        value: '{{ aws_account_id }}'
      - name: aws_account_region
        value: '{{ aws_account_region }}'
      - name: description
        value: '{{ description }}'
      - name: domain_identifier
        value: '{{ domain_identifier }}'
      - name: environment_blueprint_identifier
        value: '{{ environment_blueprint_identifier }}'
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

Use the following StackQL query and manifest file to update a <code>environment_profile</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.datazone.environment_profiles
SET PatchDocument = string('{{ {
    "AwsAccountId": aws_account_id,
    "AwsAccountRegion": aws_account_region,
    "Description": description,
    "Name": name,
    "UserParameters": user_parameters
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
DELETE FROM awscc.datazone.environment_profiles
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

To operate on the <code>environment_profiles</code> resource, the following permissions are required:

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
datazone:CreateEnvironmentProfile,
datazone:GetEnvironmentProfile
```

</TabItem>
<TabItem value="read">

```json
datazone:GetEnvironmentProfile
```

</TabItem>
<TabItem value="update">

```json
datazone:UpdateEnvironmentProfile,
datazone:GetEnvironmentProfile
```

</TabItem>
<TabItem value="delete">

```json
datazone:DeleteEnvironmentProfile,
datazone:GetEnvironmentProfile
```

</TabItem>
<TabItem value="list">

```json
datazone:ListEnvironmentProfiles
```

</TabItem>
</Tabs>