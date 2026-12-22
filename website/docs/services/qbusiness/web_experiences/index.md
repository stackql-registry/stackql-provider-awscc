---
title: web_experiences
hide_title: false
hide_table_of_contents: false
keywords:
  - web_experiences
  - qbusiness
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the web_experiences resource in the awscc qbusiness service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>web_experience</code> resource or lists <code>web_experiences</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>web_experiences</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::QBusiness::WebExperience Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.qbusiness.web_experiences" /></td></tr>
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
    "name": "application_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "created_at",
    "type": "string",
    "description": ""
  },
  {
    "name": "default_endpoint",
    "type": "string",
    "description": ""
  },
  {
    "name": "identity_provider_configuration",
    "type": "object",
    "description": ""
  },
  {
    "name": "role_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "sample_prompts_control_mode",
    "type": "string",
    "description": ""
  },
  {
    "name": "status",
    "type": "string",
    "description": ""
  },
  {
    "name": "subtitle",
    "type": "string",
    "description": ""
  },
  {
    "name": "tags",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": ""
      },
      {
        "name": "value",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "title",
    "type": "string",
    "description": ""
  },
  {
    "name": "updated_at",
    "type": "string",
    "description": ""
  },
  {
    "name": "web_experience_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "web_experience_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "welcome_message",
    "type": "string",
    "description": ""
  },
  {
    "name": "origins",
    "type": "array",
    "description": ""
  },
  {
    "name": "customization_configuration",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "custom_cs_surl",
        "type": "string",
        "description": ""
      },
      {
        "name": "logo_url",
        "type": "string",
        "description": ""
      },
      {
        "name": "font_url",
        "type": "string",
        "description": ""
      },
      {
        "name": "favicon_url",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "browser_extension_configuration",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "enabled_browser_extensions",
        "type": "array",
        "description": ""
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
    "name": "application_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "web_experience_id",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-qbusiness-webexperience.html"><code>AWS::QBusiness::WebExperience</code></a>.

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
    <td><code>web_experiences</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="ApplicationId, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>web_experiences</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>web_experiences</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>web_experiences_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>web_experiences</code></td>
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

Gets all properties from an individual <code>web_experience</code>.
```sql
SELECT
  region,
  application_id,
  created_at,
  default_endpoint,
  identity_provider_configuration,
  role_arn,
  sample_prompts_control_mode,
  status,
  subtitle,
  tags,
  title,
  updated_at,
  web_experience_arn,
  web_experience_id,
  welcome_message,
  origins,
  customization_configuration,
  browser_extension_configuration
FROM awscc.qbusiness.web_experiences
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ application_id }}|{{ web_experience_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>web_experiences</code> in a region.
```sql
SELECT
  region,
  application_id,
  web_experience_id
FROM awscc.qbusiness.web_experiences_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>web_experience</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.qbusiness.web_experiences (
  ApplicationId,
  region
)
SELECT
  '{{ application_id }}',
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
INSERT INTO awscc.qbusiness.web_experiences (
  ApplicationId,
  IdentityProviderConfiguration,
  RoleArn,
  SamplePromptsControlMode,
  Subtitle,
  Tags,
  Title,
  WelcomeMessage,
  Origins,
  CustomizationConfiguration,
  BrowserExtensionConfiguration,
  region
)
SELECT
  '{{ application_id }}',
  '{{ identity_provider_configuration }}',
  '{{ role_arn }}',
  '{{ sample_prompts_control_mode }}',
  '{{ subtitle }}',
  '{{ tags }}',
  '{{ title }}',
  '{{ welcome_message }}',
  '{{ origins }}',
  '{{ customization_configuration }}',
  '{{ browser_extension_configuration }}',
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
  - name: web_experience
    props:
      - name: application_id
        value: '{{ application_id }}'
      - name: identity_provider_configuration
        value: null
      - name: role_arn
        value: '{{ role_arn }}'
      - name: sample_prompts_control_mode
        value: '{{ sample_prompts_control_mode }}'
      - name: subtitle
        value: '{{ subtitle }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: title
        value: '{{ title }}'
      - name: welcome_message
        value: '{{ welcome_message }}'
      - name: origins
        value:
          - '{{ origins[0] }}'
      - name: customization_configuration
        value:
          custom_cs_surl: '{{ custom_cs_surl }}'
          logo_url: '{{ logo_url }}'
          font_url: '{{ font_url }}'
          favicon_url: '{{ favicon_url }}'
      - name: browser_extension_configuration
        value:
          enabled_browser_extensions:
            - '{{ enabled_browser_extensions[0] }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>web_experience</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.qbusiness.web_experiences
SET PatchDocument = string('{{ {
    "IdentityProviderConfiguration": identity_provider_configuration,
    "RoleArn": role_arn,
    "SamplePromptsControlMode": sample_prompts_control_mode,
    "Subtitle": subtitle,
    "Tags": tags,
    "Title": title,
    "WelcomeMessage": welcome_message,
    "Origins": origins,
    "CustomizationConfiguration": customization_configuration,
    "BrowserExtensionConfiguration": browser_extension_configuration
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ application_id }}|{{ web_experience_id }}'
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
DELETE FROM awscc.qbusiness.web_experiences
WHERE
  Identifier = '{{ application_id }}|{{ web_experience_id }}' AND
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

To operate on the <code>web_experiences</code> resource, the following permissions are required:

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
iam:PassRole,
qbusiness:CreateWebExperience,
qbusiness:GetWebExperience,
qbusiness:ListTagsForResource,
qbusiness:TagResource,
sso:PutApplicationGrant,
sso:UpdateApplication
```

</TabItem>
<TabItem value="read">

```json
qbusiness:GetWebExperience,
qbusiness:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
iam:PassRole,
qbusiness:GetWebExperience,
qbusiness:ListTagsForResource,
qbusiness:TagResource,
qbusiness:UntagResource,
qbusiness:UpdateWebExperience,
sso:PutApplicationGrant,
sso:UpdateApplication
```

</TabItem>
<TabItem value="delete">

```json
qbusiness:DeleteWebExperience,
qbusiness:GetWebExperience
```

</TabItem>
<TabItem value="list">

```json
qbusiness:ListWebExperiences
```

</TabItem>
</Tabs>