---
title: assessments
hide_title: false
hide_table_of_contents: false
keywords:
  - assessments
  - auditmanager
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the assessments resource in the awscc auditmanager service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>assessment</code> resource or lists <code>assessments</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>assessments</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>An entity that defines the scope of audit evidence collected by AWS Audit Manager.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.auditmanager.assessments" /></td></tr>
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
    "name": "framework_id",
    "type": "string",
    "description": "The identifier for the specified framework."
  },
  {
    "name": "assessment_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "aws_account",
    "type": "object",
    "description": "The AWS account associated with the assessment.",
    "children": [
      {
        "name": "id",
        "type": "string",
        "description": "The identifier for the specified AWS account."
      },
      {
        "name": "email_address",
        "type": "string",
        "description": "The unique identifier for the email account."
      },
      {
        "name": "name",
        "type": "string",
        "description": "The name of the specified AWS account."
      }
    ]
  },
  {
    "name": "arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the assessment."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "The tags associated with the assessment.",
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
    "name": "delegations",
    "type": "array",
    "description": "The list of delegations.",
    "children": [
      {
        "name": "last_updated",
        "type": "number",
        "description": "The sequence of characters that identifies when the event occurred."
      },
      {
        "name": "control_set_id",
        "type": "string",
        "description": "The identifier for the specified control set."
      },
      {
        "name": "created_by",
        "type": "string",
        "description": "The IAM user or role that performed the action."
      },
      {
        "name": "role_arn",
        "type": "string",
        "description": "The Amazon Resource Name (ARN) of the IAM user or role."
      },
      {
        "name": "assessment_name",
        "type": "string",
        "description": "The name of the related assessment."
      },
      {
        "name": "comment",
        "type": "string",
        "description": "The comment related to the delegation."
      },
      {
        "name": "role_type",
        "type": "string",
        "description": "The IAM role type."
      },
      {
        "name": "status",
        "type": "string",
        "description": "The status of the delegation."
      }
    ]
  },
  {
    "name": "roles",
    "type": "array",
    "description": "The list of roles for the specified assessment.",
    "children": [
      {
        "name": "role_arn",
        "type": "string",
        "description": "The Amazon Resource Name (ARN) of the IAM user or role."
      },
      {
        "name": "role_type",
        "type": "string",
        "description": "The IAM role type."
      }
    ]
  },
  {
    "name": "scope",
    "type": "object",
    "description": "The wrapper that contains the AWS accounts and AWS services in scope for the assessment.",
    "children": [
      {
        "name": "aws_accounts",
        "type": "array",
        "description": "The AWS accounts included in scope."
      },
      {
        "name": "aws_services",
        "type": "array",
        "description": "The AWS services included in scope.",
        "children": [
          {
            "name": "service_name",
            "type": "string",
            "description": "The name of the AWS service."
          }
        ]
      }
    ]
  },
  {
    "name": "assessment_reports_destination",
    "type": "object",
    "description": "The destination in which evidence reports are stored for the specified assessment.",
    "children": [
      {
        "name": "destination",
        "type": "string",
        "description": "The URL of the specified Amazon S3 bucket."
      },
      {
        "name": "destination_type",
        "type": "string",
        "description": "The destination type, such as Amazon S3."
      }
    ]
  },
  {
    "name": "status",
    "type": "string",
    "description": "The status of the specified assessment."
  },
  {
    "name": "creation_time",
    "type": "number",
    "description": "The sequence of characters that identifies when the event occurred."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of the related assessment."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of the specified assessment."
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
    "name": "assessment_id",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-auditmanager-assessment.html"><code>AWS::AuditManager::Assessment</code></a>.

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
    <td><code>assessments</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code=", region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>assessments</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>assessments</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>assessments_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>assessments</code></td>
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

Gets all properties from an individual <code>assessment</code>.
```sql
SELECT
  region,
  framework_id,
  assessment_id,
  aws_account,
  arn,
  tags,
  delegations,
  roles,
  scope,
  assessment_reports_destination,
  status,
  creation_time,
  name,
  description
FROM awscc.auditmanager.assessments
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ assessment_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>assessments</code> in a region.
```sql
SELECT
  region,
  assessment_id
FROM awscc.auditmanager.assessments_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>assessment</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.auditmanager.assessments (
  ,
  region
)
SELECT
  '{{  }}',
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
INSERT INTO awscc.auditmanager.assessments (
  FrameworkId,
  AwsAccount,
  Tags,
  Delegations,
  Roles,
  Scope,
  AssessmentReportsDestination,
  Status,
  Name,
  Description,
  region
)
SELECT
  '{{ framework_id }}',
  '{{ aws_account }}',
  '{{ tags }}',
  '{{ delegations }}',
  '{{ roles }}',
  '{{ scope }}',
  '{{ assessment_reports_destination }}',
  '{{ status }}',
  '{{ name }}',
  '{{ description }}',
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
  - name: assessment
    props:
      - name: framework_id
        value: '{{ framework_id }}'
      - name: aws_account
        value:
          id: '{{ id }}'
          email_address: '{{ email_address }}'
          name: '{{ name }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: delegations
        value:
          - last_updated: null
            control_set_id: '{{ control_set_id }}'
            creation_time: null
            created_by: '{{ created_by }}'
            role_arn: '{{ role_arn }}'
            assessment_name: '{{ assessment_name }}'
            comment: '{{ comment }}'
            id: '{{ id }}'
            role_type: '{{ role_type }}'
            assessment_id: null
            status: '{{ status }}'
      - name: roles
        value:
          - role_arn: null
            role_type: null
      - name: scope
        value:
          aws_accounts:
            - null
          aws_services:
            - service_name: '{{ service_name }}'
      - name: assessment_reports_destination
        value:
          destination: '{{ destination }}'
          destination_type: '{{ destination_type }}'
      - name: status
        value: '{{ status }}'
      - name: name
        value: null
      - name: description
        value: '{{ description }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>assessment</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.auditmanager.assessments
SET PatchDocument = string('{{ {
    "Tags": tags,
    "Delegations": delegations,
    "Roles": roles,
    "Scope": scope,
    "AssessmentReportsDestination": assessment_reports_destination,
    "Status": status,
    "Name": name,
    "Description": description
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ assessment_id }}'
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
DELETE FROM awscc.auditmanager.assessments
WHERE
  Identifier = '{{ assessment_id }}' AND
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

To operate on the <code>assessments</code> resource, the following permissions are required:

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
auditmanager:CreateAssessment,
auditmanager:TagResource,
auditmanager:ListTagsForResource,
auditmanager:BatchCreateDelegationByAssessment,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
auditmanager:GetAssessment
```

</TabItem>
<TabItem value="update">

```json
auditmanager:UpdateAssessment,
auditmanager:UpdateAssessmentStatus,
auditmanager:BatchCreateDelegationByAssessment,
auditmanager:BatchDeleteDelegationByAssessment
```

</TabItem>
<TabItem value="delete">

```json
auditmanager:DeleteAssessment,
auditmanager:UntagResource
```

</TabItem>
<TabItem value="list">

```json
auditmanager:ListAssessments,
auditmanager:ListTagsForResource
```

</TabItem>
</Tabs>