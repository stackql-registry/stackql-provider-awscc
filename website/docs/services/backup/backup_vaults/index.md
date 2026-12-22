---
title: backup_vaults
hide_title: false
hide_table_of_contents: false
keywords:
  - backup_vaults
  - backup
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the backup_vaults resource in the awscc backup service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>backup_vault</code> resource or lists <code>backup_vaults</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>backup_vaults</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Backup::BackupVault</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.backup.backup_vaults" /></td></tr>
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
    "name": "access_policy",
    "type": "object",
    "description": ""
  },
  {
    "name": "backup_vault_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "backup_vault_tags",
    "type": "object",
    "description": ""
  },
  {
    "name": "encryption_key_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "notifications",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "sns_topic_arn",
        "type": "string",
        "description": ""
      },
      {
        "name": "backup_vault_events",
        "type": "array",
        "description": ""
      }
    ]
  },
  {
    "name": "lock_configuration",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "min_retention_days",
        "type": "integer",
        "description": ""
      },
      {
        "name": "max_retention_days",
        "type": "integer",
        "description": ""
      },
      {
        "name": "changeable_for_days",
        "type": "integer",
        "description": ""
      }
    ]
  },
  {
    "name": "backup_vault_arn",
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
    "name": "backup_vault_name",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-backup-backupvault.html"><code>AWS::Backup::BackupVault</code></a>.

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
    <td><code>backup_vaults</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="BackupVaultName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>backup_vaults</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>backup_vaults</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>backup_vaults_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>backup_vaults</code></td>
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

Gets all properties from an individual <code>backup_vault</code>.
```sql
SELECT
  region,
  access_policy,
  backup_vault_name,
  backup_vault_tags,
  encryption_key_arn,
  notifications,
  lock_configuration,
  backup_vault_arn
FROM awscc.backup.backup_vaults
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ backup_vault_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>backup_vaults</code> in a region.
```sql
SELECT
  region,
  backup_vault_name
FROM awscc.backup.backup_vaults_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>backup_vault</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.backup.backup_vaults (
  BackupVaultName,
  region
)
SELECT
  '{{ backup_vault_name }}',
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
INSERT INTO awscc.backup.backup_vaults (
  AccessPolicy,
  BackupVaultName,
  BackupVaultTags,
  EncryptionKeyArn,
  Notifications,
  LockConfiguration,
  region
)
SELECT
  '{{ access_policy }}',
  '{{ backup_vault_name }}',
  '{{ backup_vault_tags }}',
  '{{ encryption_key_arn }}',
  '{{ notifications }}',
  '{{ lock_configuration }}',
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
  - name: backup_vault
    props:
      - name: access_policy
        value: {}
      - name: backup_vault_name
        value: '{{ backup_vault_name }}'
      - name: backup_vault_tags
        value: {}
      - name: encryption_key_arn
        value: '{{ encryption_key_arn }}'
      - name: notifications
        value:
          sns_topic_arn: '{{ sns_topic_arn }}'
          backup_vault_events:
            - '{{ backup_vault_events[0] }}'
      - name: lock_configuration
        value:
          min_retention_days: '{{ min_retention_days }}'
          max_retention_days: '{{ max_retention_days }}'
          changeable_for_days: '{{ changeable_for_days }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>backup_vault</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.backup.backup_vaults
SET PatchDocument = string('{{ {
    "AccessPolicy": access_policy,
    "BackupVaultTags": backup_vault_tags,
    "Notifications": notifications,
    "LockConfiguration": lock_configuration
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ backup_vault_name }}'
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
DELETE FROM awscc.backup.backup_vaults
WHERE
  Identifier = '{{ backup_vault_name }}' AND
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

To operate on the <code>backup_vaults</code> resource, the following permissions are required:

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
backup:TagResource,
backup:CreateBackupVault,
backup:PutBackupVaultAccessPolicy,
backup:PutBackupVaultNotifications,
backup:PutBackupVaultLockConfiguration,
backup-storage:Mount,
backup-storage:MountCapsule,
kms:CreateGrant,
kms:GenerateDataKey,
kms:Decrypt,
kms:RetireGrant,
kms:DescribeKey
```

</TabItem>
<TabItem value="read">

```json
backup:DescribeBackupVault,
backup:GetBackupVaultNotifications,
backup:GetBackupVaultAccessPolicy,
backup:ListTags
```

</TabItem>
<TabItem value="update">

```json
backup:DescribeBackupVault,
backup:DeleteBackupVaultAccessPolicy,
backup:DeleteBackupVaultNotifications,
backup:DeleteBackupVaultLockConfiguration,
backup:ListTags,
backup:TagResource,
backup:UntagResource,
backup:PutBackupVaultAccessPolicy,
backup:PutBackupVaultNotifications,
backup:PutBackupVaultLockConfiguration
```

</TabItem>
<TabItem value="delete">

```json
backup:DeleteBackupVault
```

</TabItem>
<TabItem value="list">

```json
backup:ListBackupVaults
```

</TabItem>
</Tabs>