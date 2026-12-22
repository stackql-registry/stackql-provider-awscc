---
title: repository_creation_templates
hide_title: false
hide_table_of_contents: false
keywords:
  - repository_creation_templates
  - ecr
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the repository_creation_templates resource in the awscc ecr service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>repository_creation_template</code> resource or lists <code>repository_creation_templates</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>repository_creation_templates</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The details of the repository creation template associated with the request.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.ecr.repository_creation_templates" /></td></tr>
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
    "name": "prefix",
    "type": "string",
    "description": "The repository namespace prefix associated with the repository creation template."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description associated with the repository creation template."
  },
  {
    "name": "image_tag_mutability",
    "type": "string",
    "description": "The tag mutability setting for the repository. If this parameter is omitted, the default setting of <code>MUTABLE</code> will be used which will allow image tags to be overwritten. If <code>IMMUTABLE</code> is specified, all image tags within the repository will be immutable which will prevent them from being overwritten."
  },
  {
    "name": "image_tag_mutability_exclusion_filters",
    "type": "array",
    "description": "Defines the image tag mutability exclusion filters to apply when creating repositories from this template. These filters specify which image tags can override the repository's default image tag mutability setting.",
    "children": [
      {
        "name": "image_tag_mutability_exclusion_filter_type",
        "type": "string",
        "description": ""
      },
      {
        "name": "image_tag_mutability_exclusion_filter_value",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "repository_policy",
    "type": "string",
    "description": "The repository policy to apply to repositories created using the template. A repository policy is a permissions policy associated with a repository to control access permissions."
  },
  {
    "name": "lifecycle_policy",
    "type": "string",
    "description": "The lifecycle policy to use for repositories created using the template."
  },
  {
    "name": "encryption_configuration",
    "type": "object",
    "description": "The encryption configuration associated with the repository creation template.",
    "children": [
      {
        "name": "encryption_type",
        "type": "string",
        "description": "<details><summary>The encryption type to use.</summary>If you use the <code>KMS</code> encryption type, the contents of the repository will be encrypted using server-side encryption with KMSlong key stored in KMS. When you use KMS to encrypt your data, you can either use the default AWS managed KMS key for Amazon ECR, or specify your own KMS key, which you already created.<br />If you use the <code>KMS_DSSE</code> encryption type, the contents of the repository will be encrypted with two layers of encryption using server-side encryption with the KMS Management Service key stored in KMS. Similar to the <code>KMS</code> encryption type, you can either use the default AWS managed KMS key for Amazon ECR, or specify your own KMS key, which you've already created.<br />If you use the <code>AES256</code> encryption type, Amazon ECR uses server-side encryption with Amazon S3-managed encryption keys which encrypts the images in the repository using an AES256 encryption algorithm.<br />For more information, see <a href=\"https://docs.aws.amazon.com/AmazonECR/latest/userguide/encryption-at-rest.html\">Amazon ECR encryption at rest</a> in the <i>Amazon Elastic Container Registry User Guide</i>.</details>"
      },
      {
        "name": "kms_key",
        "type": "string",
        "description": "If you use the <code>KMS</code> encryption type, specify the KMS key to use for encryption. The alias, key ID, or full ARN of the KMS key can be specified. The key must exist in the same Region as the repository. If no key is specified, the default AWS managed KMS key for Amazon ECR will be used."
      }
    ]
  },
  {
    "name": "resource_tags",
    "type": "array",
    "description": "The metadata to apply to the repository to help you categorize and organize. Each tag consists of a key and an optional value, both of which you define. Tag keys can have a maximum character length of 128 characters, and tag values can have a maximum length of 256 characters.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "One part of a key-value pair that make up a tag. A <code>key</code> is a general label that acts like a category for more specific tag values."
      },
      {
        "name": "value",
        "type": "string",
        "description": "A <code>value</code> acts as a descriptor within a tag category (key)."
      }
    ]
  },
  {
    "name": "applied_for",
    "type": "array",
    "description": "A list of enumerable Strings representing the repository creation scenarios that this template will apply towards. The two supported scenarios are PULL_THROUGH_CACHE and REPLICATION"
  },
  {
    "name": "custom_role_arn",
    "type": "string",
    "description": "The ARN of the role to be assumed by Amazon ECR. Amazon ECR will assume your supplied role when the customRoleArn is specified. When this field isn't specified, Amazon ECR will use the service-linked role for the repository creation template."
  },
  {
    "name": "created_at",
    "type": "string",
    "description": ""
  },
  {
    "name": "updated_at",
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
    "name": "prefix",
    "type": "string",
    "description": "The repository namespace prefix associated with the repository creation template."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ecr-repositorycreationtemplate.html"><code>AWS::ECR::RepositoryCreationTemplate</code></a>.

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
    <td><code>repository_creation_templates</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Prefix, AppliedFor, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>repository_creation_templates</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>repository_creation_templates</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>repository_creation_templates_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>repository_creation_templates</code></td>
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

Gets all properties from an individual <code>repository_creation_template</code>.
```sql
SELECT
  region,
  prefix,
  description,
  image_tag_mutability,
  image_tag_mutability_exclusion_filters,
  repository_policy,
  lifecycle_policy,
  encryption_configuration,
  resource_tags,
  applied_for,
  custom_role_arn,
  created_at,
  updated_at
FROM awscc.ecr.repository_creation_templates
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ prefix }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>repository_creation_templates</code> in a region.
```sql
SELECT
  region,
  prefix
FROM awscc.ecr.repository_creation_templates_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>repository_creation_template</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.ecr.repository_creation_templates (
  Prefix,
  AppliedFor,
  region
)
SELECT
  '{{ prefix }}',
  '{{ applied_for }}',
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
INSERT INTO awscc.ecr.repository_creation_templates (
  Prefix,
  Description,
  ImageTagMutability,
  ImageTagMutabilityExclusionFilters,
  RepositoryPolicy,
  LifecyclePolicy,
  EncryptionConfiguration,
  ResourceTags,
  AppliedFor,
  CustomRoleArn,
  region
)
SELECT
  '{{ prefix }}',
  '{{ description }}',
  '{{ image_tag_mutability }}',
  '{{ image_tag_mutability_exclusion_filters }}',
  '{{ repository_policy }}',
  '{{ lifecycle_policy }}',
  '{{ encryption_configuration }}',
  '{{ resource_tags }}',
  '{{ applied_for }}',
  '{{ custom_role_arn }}',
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
  - name: repository_creation_template
    props:
      - name: prefix
        value: '{{ prefix }}'
      - name: description
        value: '{{ description }}'
      - name: image_tag_mutability
        value: '{{ image_tag_mutability }}'
      - name: image_tag_mutability_exclusion_filters
        value:
          - image_tag_mutability_exclusion_filter_type: '{{ image_tag_mutability_exclusion_filter_type }}'
            image_tag_mutability_exclusion_filter_value: '{{ image_tag_mutability_exclusion_filter_value }}'
      - name: repository_policy
        value: '{{ repository_policy }}'
      - name: lifecycle_policy
        value: '{{ lifecycle_policy }}'
      - name: encryption_configuration
        value:
          encryption_type: '{{ encryption_type }}'
          kms_key: '{{ kms_key }}'
      - name: resource_tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: applied_for
        value:
          - '{{ applied_for[0] }}'
      - name: custom_role_arn
        value: '{{ custom_role_arn }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>repository_creation_template</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.ecr.repository_creation_templates
SET PatchDocument = string('{{ {
    "Description": description,
    "ImageTagMutability": image_tag_mutability,
    "ImageTagMutabilityExclusionFilters": image_tag_mutability_exclusion_filters,
    "RepositoryPolicy": repository_policy,
    "LifecyclePolicy": lifecycle_policy,
    "EncryptionConfiguration": encryption_configuration,
    "ResourceTags": resource_tags,
    "AppliedFor": applied_for,
    "CustomRoleArn": custom_role_arn
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ prefix }}'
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
DELETE FROM awscc.ecr.repository_creation_templates
WHERE
  Identifier = '{{ prefix }}' AND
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

To operate on the <code>repository_creation_templates</code> resource, the following permissions are required:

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
ecr:CreateRepositoryCreationTemplate,
ecr:PutLifecyclePolicy,
ecr:SetRepositoryPolicy,
ecr:CreateRepository,
iam:CreateServiceLinkedRole,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
ecr:DescribeRepositoryCreationTemplates
```

</TabItem>
<TabItem value="update">

```json
ecr:DescribeRepositoryCreationTemplates,
ecr:UpdateRepositoryCreationTemplate,
ecr:PutLifecyclePolicy,
ecr:SetRepositoryPolicy,
ecr:CreateRepository,
iam:CreateServiceLinkedRole,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
ecr:DeleteRepositoryCreationTemplate
```

</TabItem>
<TabItem value="list">

```json
ecr:DescribeRepositoryCreationTemplates
```

</TabItem>
</Tabs>