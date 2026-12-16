---
title: domains
hide_title: false
hide_table_of_contents: false
keywords:
  - domains
  - amplify
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the domains resource in the awscc amplify service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>domain</code> resource or lists <code>domains</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>domains</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The AWS::Amplify::Domain resource allows you to connect a custom domain to your app.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.amplify.domains" /></td></tr>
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
    "name": "arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "auto_sub_domain_creation_patterns",
    "type": "array",
    "description": ""
  },
  {
    "name": "auto_sub_domain_iam_role",
    "type": "string",
    "description": ""
  },
  {
    "name": "certificate_record",
    "type": "string",
    "description": ""
  },
  {
    "name": "certificate",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "certificate_type",
        "type": "string",
        "description": ""
      },
      {
        "name": "certificate_arn",
        "type": "string",
        "description": ""
      },
      {
        "name": "certificate_verification_dns_record",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "certificate_settings",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "certificate_type",
        "type": "string",
        "description": ""
      },
      {
        "name": "custom_certificate_arn",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "domain_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "domain_status",
    "type": "string",
    "description": ""
  },
  {
    "name": "update_status",
    "type": "string",
    "description": ""
  },
  {
    "name": "enable_auto_sub_domain",
    "type": "boolean",
    "description": ""
  },
  {
    "name": "status_reason",
    "type": "string",
    "description": ""
  },
  {
    "name": "sub_domain_settings",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "prefix",
        "type": "string",
        "description": ""
      },
      {
        "name": "branch_name",
        "type": "string",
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
    "name": "arn",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-amplify-domain.html"><code>AWS::Amplify::Domain</code></a>.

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
    <td><code>domains</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="AppId, DomainName, SubDomainSettings, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>domains</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>domains</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>domains_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>domains</code></td>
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

Gets all properties from an individual <code>domain</code>.
```sql
SELECT
  region,
  app_id,
  arn,
  auto_sub_domain_creation_patterns,
  auto_sub_domain_iam_role,
  certificate_record,
  certificate,
  certificate_settings,
  domain_name,
  domain_status,
  update_status,
  enable_auto_sub_domain,
  status_reason,
  sub_domain_settings
FROM awscc.amplify.domains
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>domains</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.amplify.domains_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>domain</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.amplify.domains (
  AppId,
  DomainName,
  SubDomainSettings,
  region
)
SELECT
  '{{ app_id }}',
  '{{ domain_name }}',
  '{{ sub_domain_settings }}',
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
INSERT INTO awscc.amplify.domains (
  AppId,
  AutoSubDomainCreationPatterns,
  AutoSubDomainIAMRole,
  CertificateSettings,
  DomainName,
  EnableAutoSubDomain,
  SubDomainSettings,
  region
)
SELECT
  '{{ app_id }}',
  '{{ auto_sub_domain_creation_patterns }}',
  '{{ auto_sub_domain_iam_role }}',
  '{{ certificate_settings }}',
  '{{ domain_name }}',
  '{{ enable_auto_sub_domain }}',
  '{{ sub_domain_settings }}',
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
  - name: domain
    props:
      - name: app_id
        value: '{{ app_id }}'
      - name: auto_sub_domain_creation_patterns
        value:
          - '{{ auto_sub_domain_creation_patterns[0] }}'
      - name: auto_sub_domain_iam_role
        value: '{{ auto_sub_domain_iam_role }}'
      - name: certificate_settings
        value:
          certificate_type: '{{ certificate_type }}'
          custom_certificate_arn: '{{ custom_certificate_arn }}'
      - name: domain_name
        value: '{{ domain_name }}'
      - name: enable_auto_sub_domain
        value: '{{ enable_auto_sub_domain }}'
      - name: sub_domain_settings
        value:
          - prefix: '{{ prefix }}'
            branch_name: '{{ branch_name }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>domain</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.amplify.domains
SET PatchDocument = string('{{ {
    "AutoSubDomainCreationPatterns": auto_sub_domain_creation_patterns,
    "AutoSubDomainIAMRole": auto_sub_domain_iam_role,
    "CertificateSettings": certificate_settings,
    "EnableAutoSubDomain": enable_auto_sub_domain,
    "SubDomainSettings": sub_domain_settings
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}'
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
DELETE FROM awscc.amplify.domains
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

To operate on the <code>domains</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
      { label: 'Read', value: 'read', },
      { label: 'Update', value: 'update', },
    ]
}>
<TabItem value="create">

```json
amplify:GetDomainAssociation,
amplify:CreateDomainAssociation,
route53:ListHostedZones,
route53:ChangeResourceRecordSets,
iam:PassRole,
amplify:TagResource
```

</TabItem>
<TabItem value="delete">

```json
amplify:GetDomainAssociation,
amplify:DeleteDomainAssociation,
route53:ListHostedZones,
iam:PassRole
```

</TabItem>
<TabItem value="list">

```json
amplify:ListDomainAssociations,
iam:PassRole,
amplify:ListTagsForResource
```

</TabItem>
<TabItem value="read">

```json
amplify:GetDomainAssociation,
route53:ListHostedZones,
iam:PassRole,
amplify:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
amplify:GetDomainAssociation,
amplify:UpdateDomainAssociation,
route53:ListHostedZones,
route53:ChangeResourceRecordSets,
iam:PassRole,
amplify:ListTagsForResource,
amplify:TagResource,
amplify:UntagResource
```

</TabItem>
</Tabs>