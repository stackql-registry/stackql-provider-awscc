---
title: documents
hide_title: false
hide_table_of_contents: false
keywords:
  - documents
  - ssm
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the documents resource in the awscc ssm service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>document</code> resource or lists <code>documents</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>documents</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The AWS::SSM::Document resource is an SSM document in AWS Systems Manager that defines the actions that Systems Manager performs, which can be used to set up and run commands on your instances.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.ssm.documents" /></td></tr>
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
    "name": "content",
    "type": "object",
    "description": "The content for the Systems Manager document in JSON, YAML or String format."
  },
  {
    "name": "attachments",
    "type": "array",
    "description": "A list of key and value pairs that describe attachments to a version of a document.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key of a key-value pair that identifies the location of an attachment to a document."
      },
      {
        "name": "values",
        "type": "array",
        "description": "The value of a key-value pair that identifies the location of an attachment to a document. The format for Value depends on the type of key you specify."
      },
      {
        "name": "name",
        "type": "string",
        "description": "The name of the document attachment file."
      }
    ]
  },
  {
    "name": "name",
    "type": "string",
    "description": "A name for the Systems Manager document."
  },
  {
    "name": "version_name",
    "type": "string",
    "description": "An optional field specifying the version of the artifact you are creating with the document. This value is unique across all versions of a document, and cannot be changed."
  },
  {
    "name": "document_type",
    "type": "string",
    "description": "The type of document to create."
  },
  {
    "name": "document_format",
    "type": "string",
    "description": "Specify the document format for the request. The document format can be either JSON or YAML. JSON is the default format."
  },
  {
    "name": "target_type",
    "type": "string",
    "description": "Specify a target type to define the kinds of resources the document can run on."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "Optional metadata that you assign to a resource. Tags enable you to categorize a resource in different ways, such as by purpose, owner, or environment.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The name of the tag."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value of the tag."
      }
    ]
  },
  {
    "name": "requires",
    "type": "array",
    "description": "A list of SSM documents required by a document. For example, an ApplicationConfiguration document requires an ApplicationConfigurationSchema document.",
    "children": [
      {
        "name": "name",
        "type": "string",
        "description": "The name of the required SSM document. The name can be an Amazon Resource Name (ARN)."
      },
      {
        "name": "version",
        "type": "string",
        "description": "The document version required by the current document."
      }
    ]
  },
  {
    "name": "update_method",
    "type": "string",
    "description": "Update method - when set to 'Replace', the update will replace the existing document; when set to 'NewVersion', the update will create a new version."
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
    "description": "A name for the Systems Manager document."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ssm-document.html"><code>AWS::SSM::Document</code></a>.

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
    <td><code>documents</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Content, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>documents</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>documents</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>documents_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>documents</code></td>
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

Gets all properties from an individual <code>document</code>.
```sql
SELECT
  region,
  content,
  attachments,
  name,
  version_name,
  document_type,
  document_format,
  target_type,
  tags,
  requires,
  update_method
FROM awscc.ssm.documents
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>documents</code> in a region.
```sql
SELECT
  region,
  name
FROM awscc.ssm.documents_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>document</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.ssm.documents (
  Content,
  region
)
SELECT
  '{{ content }}',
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
INSERT INTO awscc.ssm.documents (
  Content,
  Attachments,
  Name,
  VersionName,
  DocumentType,
  DocumentFormat,
  TargetType,
  Tags,
  Requires,
  UpdateMethod,
  region
)
SELECT
  '{{ content }}',
  '{{ attachments }}',
  '{{ name }}',
  '{{ version_name }}',
  '{{ document_type }}',
  '{{ document_format }}',
  '{{ target_type }}',
  '{{ tags }}',
  '{{ requires }}',
  '{{ update_method }}',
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
  - name: document
    props:
      - name: content
        value: {}
      - name: attachments
        value:
          - key: '{{ key }}'
            values:
              - '{{ values[0] }}'
            name: '{{ name }}'
      - name: name
        value: '{{ name }}'
      - name: version_name
        value: '{{ version_name }}'
      - name: document_type
        value: '{{ document_type }}'
      - name: document_format
        value: '{{ document_format }}'
      - name: target_type
        value: '{{ target_type }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: requires
        value:
          - name: '{{ name }}'
            version: '{{ version }}'
      - name: update_method
        value: '{{ update_method }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>document</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.ssm.documents
SET PatchDocument = string('{{ {
    "Content": content,
    "Attachments": attachments,
    "VersionName": version_name,
    "DocumentFormat": document_format,
    "TargetType": target_type,
    "Tags": tags,
    "Requires": requires,
    "UpdateMethod": update_method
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
DELETE FROM awscc.ssm.documents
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

To operate on the <code>documents</code> resource, the following permissions are required:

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
ssm:CreateDocument,
ssm:GetDocument,
ssm:AddTagsToResource,
ssm:ListTagsForResource,
s3:GetObject,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
ssm:DescribeDocument,
ssm:GetDocument,
ssm:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
ssm:UpdateDocument,
s3:GetObject,
ssm:AddTagsToResource,
ssm:RemoveTagsFromResource,
ssm:ListTagsForResource,
iam:PassRole,
ssm:UpdateDocumentDefaultVersion,
ssm:DescribeDocument
```

</TabItem>
<TabItem value="delete">

```json
ssm:DeleteDocument,
ssm:GetDocument
```

</TabItem>
<TabItem value="list">

```json
ssm:ListDocuments
```

</TabItem>
</Tabs>