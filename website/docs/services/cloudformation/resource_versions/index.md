---
title: resource_versions
hide_title: false
hide_table_of_contents: false
keywords:
  - resource_versions
  - cloudformation
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the resource_versions resource in the awscc cloudformation service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>resource_version</code> resource or lists <code>resource_versions</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>resource_versions</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>A resource that has been registered in the CloudFormation Registry.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.cloudformation.resource_versions" /></td></tr>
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
    "name": "arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the type, here the ResourceVersion. This is used to uniquely identify a ResourceVersion resource"
  },
  {
    "name": "type_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the type without the versionID."
  },
  {
    "name": "execution_role_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the IAM execution role to use to register the type. If your resource type calls AWS APIs in any of its handlers, you must create an IAM execution role that includes the necessary permissions to call those AWS APIs, and provision that execution role in your account. CloudFormation then assumes that execution role to provide your resource type with the appropriate credentials."
  },
  {
    "name": "is_default_version",
    "type": "boolean",
    "description": "Indicates if this type version is the current default version"
  },
  {
    "name": "logging_config",
    "type": "object",
    "description": "Specifies logging configuration information for a type.",
    "children": [
      {
        "name": "log_group_name",
        "type": "string",
        "description": "The Amazon CloudWatch log group to which CloudFormation sends error logging information when invoking the type's handlers."
      },
      {
        "name": "log_role_arn",
        "type": "string",
        "description": "The ARN of the role that CloudFormation should assume when sending log entries to CloudWatch logs."
      }
    ]
  },
  {
    "name": "provisioning_type",
    "type": "string",
    "description": "The provisioning behavior of the type. AWS CloudFormation determines the provisioning type during registration, based on the types of handlers in the schema handler package submitted."
  },
  {
    "name": "schema_handler_package",
    "type": "string",
    "description": "<details><summary>A url to the S3 bucket containing the schema handler package that contains the schema, event handlers, and associated files for the type you want to register.</summary>For information on generating a schema handler package for the type you want to register, see submit in the CloudFormation CLI User Guide.</details>"
  },
  {
    "name": "type_name",
    "type": "string",
    "description": "<details><summary>The name of the type being registered.</summary>We recommend that type names adhere to the following pattern: company_or_organization::service::type.</details>"
  },
  {
    "name": "version_id",
    "type": "string",
    "description": "The ID of the version of the type represented by this resource instance."
  },
  {
    "name": "visibility",
    "type": "string",
    "description": "<details><summary>The scope at which the type is visible and usable in CloudFormation operations.</summary>Valid values include:<br />PRIVATE: The type is only visible and usable within the account in which it is registered. Currently, AWS CloudFormation marks any types you register as PRIVATE.<br />PUBLIC: The type is publically visible and usable within any Amazon account.</details>"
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
    "name": "arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the type, here the ResourceVersion. This is used to uniquely identify a ResourceVersion resource"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-cloudformation-resourceversion.html"><code>AWS::CloudFormation::ResourceVersion</code></a>.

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
    <td><code>resource_versions</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="SchemaHandlerPackage, TypeName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>resource_versions</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>resource_versions_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>resource_versions</code></td>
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

Gets all properties from an individual <code>resource_version</code>.
```sql
SELECT
  region,
  arn,
  type_arn,
  execution_role_arn,
  is_default_version,
  logging_config,
  provisioning_type,
  schema_handler_package,
  type_name,
  version_id,
  visibility
FROM awscc.cloudformation.resource_versions
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>resource_versions</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.cloudformation.resource_versions_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>resource_version</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.cloudformation.resource_versions (
  SchemaHandlerPackage,
  TypeName,
  region
)
SELECT
  '{{ schema_handler_package }}',
  '{{ type_name }}',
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
INSERT INTO awscc.cloudformation.resource_versions (
  ExecutionRoleArn,
  LoggingConfig,
  SchemaHandlerPackage,
  TypeName,
  region
)
SELECT
  '{{ execution_role_arn }}',
  '{{ logging_config }}',
  '{{ schema_handler_package }}',
  '{{ type_name }}',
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
  - name: resource_version
    props:
      - name: execution_role_arn
        value: '{{ execution_role_arn }}'
      - name: logging_config
        value:
          log_group_name: '{{ log_group_name }}'
          log_role_arn: '{{ log_role_arn }}'
      - name: schema_handler_package
        value: '{{ schema_handler_package }}'
      - name: type_name
        value: '{{ type_name }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.cloudformation.resource_versions
WHERE
  Identifier = '{{ arn }}' AND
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

To operate on the <code>resource_versions</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
cloudformation:DescribeTypeRegistration,
cloudformation:RegisterType,
iam:PassRole,
s3:GetObject,
s3:ListBucket,
kms:Decrypt,
cloudformation:ListTypeVersions,
cloudformation:DeregisterType,
cloudformation:DescribeType
```

</TabItem>
<TabItem value="read">

```json
cloudformation:DescribeType
```

</TabItem>
<TabItem value="delete">

```json
cloudformation:DeregisterType,
cloudformation:DescribeType
```

</TabItem>
<TabItem value="list">

```json
cloudformation:ListTypes
```

</TabItem>
</Tabs>