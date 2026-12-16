---
title: subscription_targets
hide_title: false
hide_table_of_contents: false
keywords:
  - subscription_targets
  - datazone
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the subscription_targets resource in the awscc datazone service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>subscription_target</code> resource or lists <code>subscription_targets</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>subscription_targets</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Subscription targets enables one to access the data to which you have subscribed in your projects.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.datazone.subscription_targets" /></td></tr>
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
    "name": "applicable_asset_types",
    "type": "array",
    "description": "The asset types that can be included in the subscription target."
  },
  {
    "name": "authorized_principals",
    "type": "array",
    "description": "The authorized principals of the subscription target."
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "The timestamp of when the subscription target was created."
  },
  {
    "name": "created_by",
    "type": "string",
    "description": "The Amazon DataZone user who created the subscription target."
  },
  {
    "name": "domain_id",
    "type": "string",
    "description": "The ID of the Amazon DataZone domain in which subscription target is created."
  },
  {
    "name": "domain_identifier",
    "type": "string",
    "description": "The ID of the Amazon DataZone domain in which subscription target would be created."
  },
  {
    "name": "environment_id",
    "type": "string",
    "description": "The ID of the environment in which subscription target is created."
  },
  {
    "name": "environment_identifier",
    "type": "string",
    "description": "The ID of the environment in which subscription target would be created."
  },
  {
    "name": "id",
    "type": "string",
    "description": "The ID of the subscription target."
  },
  {
    "name": "manage_access_role",
    "type": "string",
    "description": "The manage access role that is used to create the subscription target."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of the subscription target."
  },
  {
    "name": "project_id",
    "type": "string",
    "description": "The identifier of the project specified in the subscription target."
  },
  {
    "name": "provider",
    "type": "string",
    "description": "The provider of the subscription target."
  },
  {
    "name": "subscription_target_config",
    "type": "array",
    "description": "The configuration of the subscription target.",
    "children": [
      {
        "name": "form_name",
        "type": "string",
        "description": "The form name included in the subscription target configuration."
      },
      {
        "name": "content",
        "type": "string",
        "description": "The content of the subscription target configuration."
      }
    ]
  },
  {
    "name": "type",
    "type": "string",
    "description": "The type of the subscription target."
  },
  {
    "name": "updated_at",
    "type": "string",
    "description": "The timestamp of when the subscription target was updated."
  },
  {
    "name": "updated_by",
    "type": "string",
    "description": "The Amazon DataZone user who updated the subscription target."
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
    "description": "The ID of the Amazon DataZone domain in which subscription target is created."
  },
  {
    "name": "environment_id",
    "type": "string",
    "description": "The ID of the environment in which subscription target is created."
  },
  {
    "name": "id",
    "type": "string",
    "description": "The ID of the subscription target."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-datazone-subscriptiontarget.html"><code>AWS::DataZone::SubscriptionTarget</code></a>.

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
    <td><code>subscription_targets</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="ApplicableAssetTypes, AuthorizedPrincipals, DomainIdentifier, EnvironmentIdentifier, Name, SubscriptionTargetConfig, Type, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>subscription_targets</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>subscription_targets</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>subscription_targets_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>subscription_targets</code></td>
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

Gets all properties from an individual <code>subscription_target</code>.
```sql
SELECT
  region,
  applicable_asset_types,
  authorized_principals,
  created_at,
  created_by,
  domain_id,
  domain_identifier,
  environment_id,
  environment_identifier,
  id,
  manage_access_role,
  name,
  project_id,
  provider,
  subscription_target_config,
  type,
  updated_at,
  updated_by
FROM awscc.datazone.subscription_targets
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ domain_id }}|{{ environment_id }}|{{ id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>subscription_targets</code> in a region.
```sql
SELECT
  region,
  domain_id,
  environment_id,
  id
FROM awscc.datazone.subscription_targets_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>subscription_target</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.datazone.subscription_targets (
  ApplicableAssetTypes,
  AuthorizedPrincipals,
  DomainIdentifier,
  EnvironmentIdentifier,
  Name,
  SubscriptionTargetConfig,
  Type,
  region
)
SELECT
  '{{ applicable_asset_types }}',
  '{{ authorized_principals }}',
  '{{ domain_identifier }}',
  '{{ environment_identifier }}',
  '{{ name }}',
  '{{ subscription_target_config }}',
  '{{ type }}',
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
INSERT INTO awscc.datazone.subscription_targets (
  ApplicableAssetTypes,
  AuthorizedPrincipals,
  DomainIdentifier,
  EnvironmentIdentifier,
  ManageAccessRole,
  Name,
  Provider,
  SubscriptionTargetConfig,
  Type,
  region
)
SELECT
  '{{ applicable_asset_types }}',
  '{{ authorized_principals }}',
  '{{ domain_identifier }}',
  '{{ environment_identifier }}',
  '{{ manage_access_role }}',
  '{{ name }}',
  '{{ provider }}',
  '{{ subscription_target_config }}',
  '{{ type }}',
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
  - name: subscription_target
    props:
      - name: applicable_asset_types
        value:
          - '{{ applicable_asset_types[0] }}'
      - name: authorized_principals
        value:
          - '{{ authorized_principals[0] }}'
      - name: domain_identifier
        value: '{{ domain_identifier }}'
      - name: environment_identifier
        value: '{{ environment_identifier }}'
      - name: manage_access_role
        value: '{{ manage_access_role }}'
      - name: name
        value: '{{ name }}'
      - name: provider
        value: '{{ provider }}'
      - name: subscription_target_config
        value:
          - form_name: '{{ form_name }}'
            content: '{{ content }}'
      - name: type
        value: '{{ type }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>subscription_target</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.datazone.subscription_targets
SET PatchDocument = string('{{ {
    "ApplicableAssetTypes": applicable_asset_types,
    "AuthorizedPrincipals": authorized_principals,
    "ManageAccessRole": manage_access_role,
    "Name": name,
    "Provider": provider,
    "SubscriptionTargetConfig": subscription_target_config
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ domain_id }}|{{ environment_id }}|{{ id }}'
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
DELETE FROM awscc.datazone.subscription_targets
WHERE
  Identifier = '{{ domain_id }}|{{ environment_id }}|{{ id }}' AND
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

To operate on the <code>subscription_targets</code> resource, the following permissions are required:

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
datazone:CreateSubscriptionTarget,
datazone:GetSubscriptionTarget,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
datazone:GetSubscriptionTarget
```

</TabItem>
<TabItem value="update">

```json
datazone:UpdateSubscriptionTarget,
datazone:GetSubscriptionTarget,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
datazone:DeleteSubscriptionTarget
```

</TabItem>
<TabItem value="list">

```json
datazone:ListSubscriptionTargets
```

</TabItem>
</Tabs>