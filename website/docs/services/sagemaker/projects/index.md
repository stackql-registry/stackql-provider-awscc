---
title: projects
hide_title: false
hide_table_of_contents: false
keywords:
  - projects
  - sagemaker
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the projects resource in the awscc sagemaker service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>project</code> resource or lists <code>projects</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>projects</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::SageMaker::Project</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.sagemaker.projects" /></td></tr>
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
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key name of the tag. You can specify a value that is 1 to 127 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for the tag. You can specify a value that is 1 to 255 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      }
    ]
  },
  {
    "name": "project_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the Project."
  },
  {
    "name": "project_id",
    "type": "string",
    "description": "Project Id."
  },
  {
    "name": "project_name",
    "type": "string",
    "description": "The name of the project."
  },
  {
    "name": "project_description",
    "type": "string",
    "description": "The description of the project."
  },
  {
    "name": "creation_time",
    "type": "string",
    "description": "The time at which the project was created."
  },
  {
    "name": "service_catalog_provisioning_details",
    "type": "object",
    "description": "Input ServiceCatalog Provisioning Details",
    "children": [
      {
        "name": "product_id",
        "type": "string",
        "description": "Service Catalog product identifier."
      },
      {
        "name": "provisioning_artifact_id",
        "type": "string",
        "description": "The identifier of the provisioning artifact (also known as a version)."
      },
      {
        "name": "path_id",
        "type": "string",
        "description": "The path identifier of the product."
      },
      {
        "name": "provisioning_parameters",
        "type": "array",
        "description": "Parameters specified by the administrator that are required for provisioning the product.",
        "children": [
          {
            "name": "key",
            "type": "string",
            "description": "The parameter key."
          },
          {
            "name": "value",
            "type": "string",
            "description": "The parameter value."
          }
        ]
      }
    ]
  },
  {
    "name": "service_catalog_provisioned_product_details",
    "type": "object",
    "description": "Provisioned ServiceCatalog  Details",
    "children": [
      {
        "name": "provisioned_product_id",
        "type": "string",
        "description": "The identifier of the provisioning artifact (also known as a version)."
      },
      {
        "name": "provisioned_product_status_message",
        "type": "string",
        "description": "Provisioned Product Status Message"
      }
    ]
  },
  {
    "name": "template_provider_details",
    "type": "array",
    "description": "An array of template providers associated with the project.",
    "children": [
      {
        "name": "cfn_template_provider_detail",
        "type": "object",
        "description": "CloudFormation template provider details for a SageMaker project.",
        "children": [
          {
            "name": "parameters",
            "type": "array",
            "description": "A list of parameters used in the CloudFormation template.",
            "children": [
              {
                "name": "key",
                "type": "string",
                "description": "The key of the parameter."
              },
              {
                "name": "value",
                "type": "string",
                "description": "The value of the parameter."
              }
            ]
          },
          {
            "name": "role_arn",
            "type": "string",
            "description": "The Amazon Resource Name (ARN) of the IAM role used by the template provider."
          },
          {
            "name": "template_name",
            "type": "string",
            "description": "The name of the template used for the project."
          },
          {
            "name": "template_url",
            "type": "string",
            "description": "The URL of the CloudFormation template."
          }
        ]
      }
    ]
  },
  {
    "name": "project_status",
    "type": "string",
    "description": "The status of a project."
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
    "name": "project_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the Project."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-sagemaker-project.html"><code>AWS::SageMaker::Project</code></a>.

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
    <td><code>projects</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="ProjectName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>projects</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>projects</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>projects_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>projects</code></td>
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

Gets all properties from an individual <code>project</code>.
```sql
SELECT
  region,
  tags,
  project_arn,
  project_id,
  project_name,
  project_description,
  creation_time,
  service_catalog_provisioning_details,
  service_catalog_provisioned_product_details,
  template_provider_details,
  project_status
FROM awscc.sagemaker.projects
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ project_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>projects</code> in a region.
```sql
SELECT
  region,
  project_arn
FROM awscc.sagemaker.projects_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>project</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.sagemaker.projects (
  ProjectName,
  region
)
SELECT
  '{{ project_name }}',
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
INSERT INTO awscc.sagemaker.projects (
  Tags,
  ProjectName,
  ProjectDescription,
  ServiceCatalogProvisioningDetails,
  ServiceCatalogProvisionedProductDetails,
  TemplateProviderDetails,
  region
)
SELECT
  '{{ tags }}',
  '{{ project_name }}',
  '{{ project_description }}',
  '{{ service_catalog_provisioning_details }}',
  '{{ service_catalog_provisioned_product_details }}',
  '{{ template_provider_details }}',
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
  - name: project
    props:
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: project_name
        value: '{{ project_name }}'
      - name: project_description
        value: '{{ project_description }}'
      - name: service_catalog_provisioning_details
        value:
          product_id: '{{ product_id }}'
          provisioning_artifact_id: '{{ provisioning_artifact_id }}'
          path_id: '{{ path_id }}'
          provisioning_parameters:
            - key: '{{ key }}'
              value: '{{ value }}'
      - name: service_catalog_provisioned_product_details
        value:
          provisioned_product_id: null
          provisioned_product_status_message: '{{ provisioned_product_status_message }}'
      - name: template_provider_details
        value:
          - cfn_template_provider_detail:
              parameters:
                - key: '{{ key }}'
                  value: '{{ value }}'
              role_arn: '{{ role_arn }}'
              template_name: '{{ template_name }}'
              template_url: '{{ template_url }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>project</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.sagemaker.projects
SET PatchDocument = string('{{ {
    "ServiceCatalogProvisionedProductDetails": service_catalog_provisioned_product_details
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ project_arn }}'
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
DELETE FROM awscc.sagemaker.projects
WHERE
  Identifier = '{{ project_arn }}' AND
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

To operate on the <code>projects</code> resource, the following permissions are required:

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
sagemaker:AddTags,
sagemaker:CreateProject,
sagemaker:DescribeProject,
sagemaker:ListTags,
servicecatalog:DescribeProduct,
servicecatalog:DescribeProvisioningArtifact,
servicecatalog:ProvisionProduct,
servicecatalog:DescribeProvisionedProduct,
servicecatalog:TerminateProvisionedProduct,
cloudformation:DescribeStacks,
cloudformation:CreateStack,
iam:PassRole,
s3:GetObject
```

</TabItem>
<TabItem value="read">

```json
sagemaker:DescribeProject,
sagemaker:ListTags
```

</TabItem>
<TabItem value="update">

```json
sagemaker:DescribeProject,
sagemaker:ListTags,
sagemaker:AddTags,
sagemaker:DeleteTags
```

</TabItem>
<TabItem value="delete">

```json
sagemaker:DeleteProject,
sagemaker:DescribeProject,
servicecatalog:TerminateProvisionedProduct,
servicecatalog:DescribeRecord,
cloudformation:DescribeStacks,
cloudformation:DeleteStack
```

</TabItem>
<TabItem value="list">

```json
sagemaker:ListProjects
```

</TabItem>
</Tabs>