---
title: source_api_associations
hide_title: false
hide_table_of_contents: false
keywords:
  - source_api_associations
  - appsync
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the source_api_associations resource in the awscc appsync service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>source_api_association</code> resource or lists <code>source_api_associations</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>source_api_associations</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::AppSync::SourceApiAssociation</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.appsync.source_api_associations" /></td></tr>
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
    "name": "source_api_identifier",
    "type": "string",
    "description": "Identifier of the Source GraphQLApi to associate. It could be either GraphQLApi ApiId or ARN"
  },
  {
    "name": "merged_api_identifier",
    "type": "string",
    "description": "Identifier of the Merged GraphQLApi to associate. It could be either GraphQLApi ApiId or ARN"
  },
  {
    "name": "description",
    "type": "string",
    "description": "Description of the SourceApiAssociation."
  },
  {
    "name": "source_api_association_config",
    "type": "object",
    "description": "Customized configuration for SourceApiAssociation.",
    "children": [
      {
        "name": "merge_type",
        "type": "string",
        "description": "Configuration of the merged behavior for the association. For example when it could be auto or has to be manual."
      }
    ]
  },
  {
    "name": "association_id",
    "type": "string",
    "description": "Id of the SourceApiAssociation."
  },
  {
    "name": "association_arn",
    "type": "string",
    "description": "ARN of the SourceApiAssociation."
  },
  {
    "name": "source_api_id",
    "type": "string",
    "description": "GraphQLApiId of the source API in the association."
  },
  {
    "name": "source_api_arn",
    "type": "string",
    "description": "ARN of the source API in the association."
  },
  {
    "name": "merged_api_id",
    "type": "string",
    "description": "GraphQLApiId of the Merged API in the association."
  },
  {
    "name": "merged_api_arn",
    "type": "string",
    "description": "ARN of the Merged API in the association."
  },
  {
    "name": "source_api_association_status",
    "type": "string",
    "description": "Current status of SourceApiAssociation."
  },
  {
    "name": "source_api_association_status_detail",
    "type": "string",
    "description": "Current SourceApiAssociation status details."
  },
  {
    "name": "last_successful_merge_date",
    "type": "string",
    "description": "Date of last schema successful merge."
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
    "name": "association_arn",
    "type": "string",
    "description": "ARN of the SourceApiAssociation."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-appsync-sourceapiassociation.html"><code>AWS::AppSync::SourceApiAssociation</code></a>.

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
    <td><code>source_api_associations</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>source_api_associations</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>source_api_associations</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>source_api_associations_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>source_api_associations</code></td>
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

Gets all properties from an individual <code>source_api_association</code>.
```sql
SELECT
  region,
  source_api_identifier,
  merged_api_identifier,
  description,
  source_api_association_config,
  association_id,
  association_arn,
  source_api_id,
  source_api_arn,
  merged_api_id,
  merged_api_arn,
  source_api_association_status,
  source_api_association_status_detail,
  last_successful_merge_date
FROM awscc.appsync.source_api_associations
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ association_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>source_api_associations</code> in a region.
```sql
SELECT
  region,
  association_arn
FROM awscc.appsync.source_api_associations_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>source_api_association</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.appsync.source_api_associations (
  SourceApiIdentifier,
  MergedApiIdentifier,
  Description,
  SourceApiAssociationConfig,
  region
)
SELECT
  '{{ source_api_identifier }}',
  '{{ merged_api_identifier }}',
  '{{ description }}',
  '{{ source_api_association_config }}',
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
INSERT INTO awscc.appsync.source_api_associations (
  SourceApiIdentifier,
  MergedApiIdentifier,
  Description,
  SourceApiAssociationConfig,
  region
)
SELECT
  '{{ source_api_identifier }}',
  '{{ merged_api_identifier }}',
  '{{ description }}',
  '{{ source_api_association_config }}',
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
  - name: source_api_association
    props:
      - name: source_api_identifier
        value: '{{ source_api_identifier }}'
      - name: merged_api_identifier
        value: '{{ merged_api_identifier }}'
      - name: description
        value: '{{ description }}'
      - name: source_api_association_config
        value: null`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>source_api_association</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.appsync.source_api_associations
SET PatchDocument = string('{{ {
    "Description": description,
    "SourceApiAssociationConfig": source_api_association_config
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ association_arn }}'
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
DELETE FROM awscc.appsync.source_api_associations
WHERE
  Identifier = '{{ association_arn }}' AND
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

To operate on the <code>source_api_associations</code> resource, the following permissions are required:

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
appsync:AssociateSourceGraphqlApi,
appsync:AssociateMergedGraphqlApi,
appsync:GetSourceApiAssociation
```

</TabItem>
<TabItem value="read">

```json
appsync:GetSourceApiAssociation,
appsync:ListSourceApiAssociations
```

</TabItem>
<TabItem value="update">

```json
appsync:GetSourceApiAssociation,
appsync:UpdateSourceApiAssociation,
appsync:GetSourceApiAssociation
```

</TabItem>
<TabItem value="delete">

```json
appsync:GetSourceApiAssociation,
appsync:DisassociateSourceGraphqlApi,
appsync:DisassociateMergedGraphqlApi,
appsync:ListSourceApiAssociations
```

</TabItem>
<TabItem value="list">

```json
appsync:ListSourceApiAssociations
```

</TabItem>
</Tabs>