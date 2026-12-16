---
title: certificates
hide_title: false
hide_table_of_contents: false
keywords:
  - certificates
  - transfer
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the certificates resource in the awscc transfer service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>certificate</code> resource or lists <code>certificates</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>certificates</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Transfer::Certificate</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.transfer.certificates" /></td></tr>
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
    "name": "usage",
    "type": "string",
    "description": "Specifies the usage type for the certificate."
  },
  {
    "name": "certificate",
    "type": "string",
    "description": "Specifies the certificate body to be imported."
  },
  {
    "name": "certificate_chain",
    "type": "string",
    "description": "Specifies the certificate chain to be imported."
  },
  {
    "name": "private_key",
    "type": "string",
    "description": "Specifies the private key for the certificate."
  },
  {
    "name": "active_date",
    "type": "string",
    "description": "Specifies the active date for the certificate."
  },
  {
    "name": "inactive_date",
    "type": "string",
    "description": "Specifies the inactive date for the certificate."
  },
  {
    "name": "description",
    "type": "string",
    "description": "A textual description for the certificate."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "Key-value pairs that can be used to group and search for certificates. Tags are metadata attached to certificates for any purpose.",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "The key name of the tag. You can specify a value that is 1 to 128 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for the tag. You can specify a value that is 0 to 256 Unicode characters in length and cannot be prefixed with aws:. You can use any of the following characters: the set of Unicode letters, digits, whitespace, _, ., /, =, +, and -."
      }
    ]
  },
  {
    "name": "arn",
    "type": "string",
    "description": "Specifies the unique Amazon Resource Name (ARN) for the agreement."
  },
  {
    "name": "certificate_id",
    "type": "string",
    "description": "A unique identifier for the certificate."
  },
  {
    "name": "status",
    "type": "string",
    "description": "A status description for the certificate."
  },
  {
    "name": "type",
    "type": "string",
    "description": "Describing the type of certificate. With or without a private key."
  },
  {
    "name": "serial",
    "type": "string",
    "description": "Specifies Certificate's serial."
  },
  {
    "name": "not_before_date",
    "type": "string",
    "description": "Specifies the not before date for the certificate."
  },
  {
    "name": "not_after_date",
    "type": "string",
    "description": "Specifies the not after date for the certificate."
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
    "name": "certificate",
    "type": "string",
    "description": "Specifies the certificate body to be imported."
  },
  {
    "name": "certificate_id",
    "type": "string",
    "description": "A unique identifier for the certificate."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-transfer-certificate.html"><code>AWS::Transfer::Certificate</code></a>.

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
    <td><code>certificates</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Certificate, Usage, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>certificates</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>certificates</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>certificates_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>certificates</code></td>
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

Gets all properties from an individual <code>certificate</code>.
```sql
SELECT
  region,
  usage,
  certificate,
  certificate_chain,
  private_key,
  active_date,
  inactive_date,
  description,
  tags,
  arn,
  certificate_id,
  status,
  type,
  serial,
  not_before_date,
  not_after_date
FROM awscc.transfer.certificates
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ certificate_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>certificates</code> in a region.
```sql
SELECT
  region,
  certificate_id
FROM awscc.transfer.certificates_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>certificate</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.transfer.certificates (
  Usage,
  Certificate,
  region
)
SELECT
  '{{ usage }}',
  '{{ certificate }}',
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
INSERT INTO awscc.transfer.certificates (
  Usage,
  Certificate,
  CertificateChain,
  PrivateKey,
  ActiveDate,
  InactiveDate,
  Description,
  Tags,
  region
)
SELECT
  '{{ usage }}',
  '{{ certificate }}',
  '{{ certificate_chain }}',
  '{{ private_key }}',
  '{{ active_date }}',
  '{{ inactive_date }}',
  '{{ description }}',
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
  - name: certificate
    props:
      - name: usage
        value: '{{ usage }}'
      - name: certificate
        value: '{{ certificate }}'
      - name: certificate_chain
        value: '{{ certificate_chain }}'
      - name: private_key
        value: '{{ private_key }}'
      - name: active_date
        value: '{{ active_date }}'
      - name: inactive_date
        value: '{{ inactive_date }}'
      - name: description
        value: '{{ description }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>certificate</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.transfer.certificates
SET PatchDocument = string('{{ {
    "Usage": usage,
    "ActiveDate": active_date,
    "InactiveDate": inactive_date,
    "Description": description,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ certificate_id }}'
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
DELETE FROM awscc.transfer.certificates
WHERE
  Identifier = '{{ certificate_id }}' AND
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

To operate on the <code>certificates</code> resource, the following permissions are required:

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
transfer:ImportCertificate,
transfer:TagResource
```

</TabItem>
<TabItem value="read">

```json
transfer:DescribeCertificate
```

</TabItem>
<TabItem value="update">

```json
transfer:UpdateCertificate,
transfer:UnTagResource,
transfer:TagResource
```

</TabItem>
<TabItem value="delete">

```json
transfer:DeleteCertificate
```

</TabItem>
<TabItem value="list">

```json
transfer:ListCertificates
```

</TabItem>
</Tabs>