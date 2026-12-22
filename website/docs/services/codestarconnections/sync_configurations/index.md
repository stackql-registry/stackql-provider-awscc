---
title: sync_configurations
hide_title: false
hide_table_of_contents: false
keywords:
  - sync_configurations
  - codestarconnections
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the sync_configurations resource in the awscc codestarconnections service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>sync_configuration</code> resource or lists <code>sync_configurations</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>sync_configurations</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Schema for AWS::CodeStarConnections::SyncConfiguration resource which is used to enables an AWS resource to be synchronized from a source-provider.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.codestarconnections.sync_configurations" /></td></tr>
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
    "name": "owner_id",
    "type": "string",
    "description": "the ID of the entity that owns the repository."
  },
  {
    "name": "resource_name",
    "type": "string",
    "description": "The name of the resource that is being synchronized to the repository."
  },
  {
    "name": "repository_name",
    "type": "string",
    "description": "The name of the repository that is being synced to."
  },
  {
    "name": "provider_type",
    "type": "string",
    "description": "The name of the external provider where your third-party code repository is configured."
  },
  {
    "name": "branch",
    "type": "string",
    "description": "The name of the branch of the repository from which resources are to be synchronized,"
  },
  {
    "name": "config_file",
    "type": "string",
    "description": "The source provider repository path of the sync configuration file of the respective SyncType."
  },
  {
    "name": "sync_type",
    "type": "string",
    "description": "The type of resource synchronization service that is to be configured, for example, CFN_STACK_SYNC."
  },
  {
    "name": "role_arn",
    "type": "string",
    "description": "The IAM Role that allows AWS to update CloudFormation stacks based on content in the specified repository."
  },
  {
    "name": "publish_deployment_status",
    "type": "string",
    "description": "Whether to enable or disable publishing of deployment status to source providers."
  },
  {
    "name": "trigger_resource_update_on",
    "type": "string",
    "description": "When to trigger Git sync to begin the stack update."
  },
  {
    "name": "repository_link_id",
    "type": "string",
    "description": "A UUID that uniquely identifies the RepositoryLink that the SyncConfig is associated with."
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
    "name": "resource_name",
    "type": "string",
    "description": "The name of the resource that is being synchronized to the repository."
  },
  {
    "name": "sync_type",
    "type": "string",
    "description": "The type of resource synchronization service that is to be configured, for example, CFN_STACK_SYNC."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-codestarconnections-syncconfiguration.html"><code>AWS::CodeStarConnections::SyncConfiguration</code></a>.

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
    <td><code>sync_configurations</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Branch, ConfigFile, RepositoryLinkId, ResourceName, SyncType, RoleArn, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>sync_configurations</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>sync_configurations</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>sync_configurations_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>sync_configurations</code></td>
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

Gets all properties from an individual <code>sync_configuration</code>.
```sql
SELECT
  region,
  owner_id,
  resource_name,
  repository_name,
  provider_type,
  branch,
  config_file,
  sync_type,
  role_arn,
  publish_deployment_status,
  trigger_resource_update_on,
  repository_link_id
FROM awscc.codestarconnections.sync_configurations
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ resource_name }}|{{ sync_type }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>sync_configurations</code> in a region.
```sql
SELECT
  region,
  resource_name,
  sync_type
FROM awscc.codestarconnections.sync_configurations_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>sync_configuration</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.codestarconnections.sync_configurations (
  ResourceName,
  Branch,
  ConfigFile,
  SyncType,
  RoleArn,
  RepositoryLinkId,
  region
)
SELECT
  '{{ resource_name }}',
  '{{ branch }}',
  '{{ config_file }}',
  '{{ sync_type }}',
  '{{ role_arn }}',
  '{{ repository_link_id }}',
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
INSERT INTO awscc.codestarconnections.sync_configurations (
  ResourceName,
  Branch,
  ConfigFile,
  SyncType,
  RoleArn,
  PublishDeploymentStatus,
  TriggerResourceUpdateOn,
  RepositoryLinkId,
  region
)
SELECT
  '{{ resource_name }}',
  '{{ branch }}',
  '{{ config_file }}',
  '{{ sync_type }}',
  '{{ role_arn }}',
  '{{ publish_deployment_status }}',
  '{{ trigger_resource_update_on }}',
  '{{ repository_link_id }}',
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
  - name: sync_configuration
    props:
      - name: resource_name
        value: '{{ resource_name }}'
      - name: branch
        value: '{{ branch }}'
      - name: config_file
        value: '{{ config_file }}'
      - name: sync_type
        value: '{{ sync_type }}'
      - name: role_arn
        value: '{{ role_arn }}'
      - name: publish_deployment_status
        value: '{{ publish_deployment_status }}'
      - name: trigger_resource_update_on
        value: '{{ trigger_resource_update_on }}'
      - name: repository_link_id
        value: '{{ repository_link_id }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>sync_configuration</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.codestarconnections.sync_configurations
SET PatchDocument = string('{{ {
    "Branch": branch,
    "ConfigFile": config_file,
    "RoleArn": role_arn,
    "PublishDeploymentStatus": publish_deployment_status,
    "TriggerResourceUpdateOn": trigger_resource_update_on,
    "RepositoryLinkId": repository_link_id
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ resource_name }}|{{ sync_type }}'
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
DELETE FROM awscc.codestarconnections.sync_configurations
WHERE
  Identifier = '{{ resource_name }}|{{ sync_type }}' AND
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

To operate on the <code>sync_configurations</code> resource, the following permissions are required:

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
codestar-connections:CreateSyncConfiguration,
codestar-connections:PassRepository,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
codestar-connections:GetSyncConfiguration
```

</TabItem>
<TabItem value="update">

```json
codestar-connections:UpdateSyncConfiguration,
codestar-connections:PassRepository,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
codestar-connections:DeleteSyncConfiguration,
codestar-connections:GetSyncConfiguration
```

</TabItem>
<TabItem value="list">

```json
codestar-connections:ListSyncConfigurations,
codestar-connections:ListRepositoryLinks
```

</TabItem>
</Tabs>