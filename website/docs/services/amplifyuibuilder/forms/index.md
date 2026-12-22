---
title: forms
hide_title: false
hide_table_of_contents: false
keywords:
  - forms
  - amplifyuibuilder
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the forms resource in the awscc amplifyuibuilder service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>form</code> resource or lists <code>forms</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>forms</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::AmplifyUIBuilder::Form Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.amplifyuibuilder.forms" /></td></tr>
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
    "name": "app_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "cta",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "position",
        "type": "string",
        "description": ""
      },
      {
        "name": "clear",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "excluded",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "children",
            "type": "string",
            "description": ""
          },
          {
            "name": "position",
            "type": "object",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "data_type",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "data_source_type",
        "type": "string",
        "description": ""
      },
      {
        "name": "data_type_name",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "environment_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "fields",
    "type": "object",
    "description": ""
  },
  {
    "name": "form_action_type",
    "type": "string",
    "description": ""
  },
  {
    "name": "id",
    "type": "string",
    "description": ""
  },
  {
    "name": "label_decorator",
    "type": "string",
    "description": ""
  },
  {
    "name": "name",
    "type": "string",
    "description": ""
  },
  {
    "name": "schema_version",
    "type": "string",
    "description": ""
  },
  {
    "name": "sectional_elements",
    "type": "object",
    "description": ""
  },
  {
    "name": "style",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "horizontal_gap",
        "type": "object",
        "description": ""
      }
    ]
  },
  {
    "name": "tags",
    "type": "object",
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
    "name": "app_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "environment_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "id",
    "type": "string",
    "description": ""
  },
  {
    "name": "name",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-amplifyuibuilder-form.html"><code>AWS::AmplifyUIBuilder::Form</code></a>.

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
    <td><code>forms</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>forms</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>forms</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>forms_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>forms</code></td>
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

Gets all properties from an individual <code>form</code>.
```sql
SELECT
  region,
  app_id,
  cta,
  data_type,
  environment_name,
  fields,
  form_action_type,
  id,
  label_decorator,
  name,
  schema_version,
  sectional_elements,
  style,
  tags
FROM awscc.amplifyuibuilder.forms
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ app_id }}|{{ environment_name }}|{{ id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>forms</code> in a region.
```sql
SELECT
  region,
  app_id,
  environment_name,
  id
FROM awscc.amplifyuibuilder.forms_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>form</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.amplifyuibuilder.forms (
  AppId,
  Cta,
  DataType,
  EnvironmentName,
  Fields,
  FormActionType,
  LabelDecorator,
  Name,
  SchemaVersion,
  SectionalElements,
  Style,
  Tags,
  region
)
SELECT
  '{{ app_id }}',
  '{{ cta }}',
  '{{ data_type }}',
  '{{ environment_name }}',
  '{{ fields }}',
  '{{ form_action_type }}',
  '{{ label_decorator }}',
  '{{ name }}',
  '{{ schema_version }}',
  '{{ sectional_elements }}',
  '{{ style }}',
  '{{ tags }}',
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
INSERT INTO awscc.amplifyuibuilder.forms (
  AppId,
  Cta,
  DataType,
  EnvironmentName,
  Fields,
  FormActionType,
  LabelDecorator,
  Name,
  SchemaVersion,
  SectionalElements,
  Style,
  Tags,
  region
)
SELECT
  '{{ app_id }}',
  '{{ cta }}',
  '{{ data_type }}',
  '{{ environment_name }}',
  '{{ fields }}',
  '{{ form_action_type }}',
  '{{ label_decorator }}',
  '{{ name }}',
  '{{ schema_version }}',
  '{{ sectional_elements }}',
  '{{ style }}',
  '{{ tags }}',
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
  - name: form
    props:
      - name: app_id
        value: '{{ app_id }}'
      - name: cta
        value:
          position: '{{ position }}'
          clear:
            excluded: '{{ excluded }}'
            children: '{{ children }}'
            position: null
          cancel: null
          submit: null
      - name: data_type
        value:
          data_source_type: '{{ data_source_type }}'
          data_type_name: '{{ data_type_name }}'
      - name: environment_name
        value: '{{ environment_name }}'
      - name: fields
        value: {}
      - name: form_action_type
        value: '{{ form_action_type }}'
      - name: label_decorator
        value: '{{ label_decorator }}'
      - name: name
        value: '{{ name }}'
      - name: schema_version
        value: '{{ schema_version }}'
      - name: sectional_elements
        value: {}
      - name: style
        value:
          horizontal_gap: null
          vertical_gap: null
          outer_padding: null
      - name: tags
        value: {}`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>form</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.amplifyuibuilder.forms
SET PatchDocument = string('{{ {
    "Cta": cta,
    "DataType": data_type,
    "Fields": fields,
    "FormActionType": form_action_type,
    "LabelDecorator": label_decorator,
    "Name": name,
    "SchemaVersion": schema_version,
    "SectionalElements": sectional_elements,
    "Style": style,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ app_id }}|{{ environment_name }}|{{ id }}'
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
DELETE FROM awscc.amplifyuibuilder.forms
WHERE
  Identifier = '{{ app_id }}|{{ environment_name }}|{{ id }}' AND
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

To operate on the <code>forms</code> resource, the following permissions are required:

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
amplify:GetApp,
amplifyuibuilder:CreateForm,
amplifyuibuilder:GetForm,
amplifyuibuilder:TagResource
```

</TabItem>
<TabItem value="read">

```json
amplify:GetApp,
amplifyuibuilder:GetForm
```

</TabItem>
<TabItem value="update">

```json
amplify:GetApp,
amplifyuibuilder:GetForm,
amplifyuibuilder:TagResource,
amplifyuibuilder:UntagResource,
amplifyuibuilder:UpdateForm
```

</TabItem>
<TabItem value="delete">

```json
amplify:GetApp,
amplifyuibuilder:DeleteForm,
amplifyuibuilder:UntagResource
```

</TabItem>
<TabItem value="list">

```json
amplify:GetApp,
amplifyuibuilder:ListForms
```

</TabItem>
</Tabs>