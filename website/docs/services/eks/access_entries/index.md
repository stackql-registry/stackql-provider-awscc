---
title: access_entries
hide_title: false
hide_table_of_contents: false
keywords:
  - access_entries
  - eks
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the access_entries resource in the awscc eks service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>access_entry</code> resource or lists <code>access_entries</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>access_entries</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>An object representing an Amazon EKS AccessEntry.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.eks.access_entries" /></td></tr>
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
    "name": "cluster_name",
    "type": "string",
    "description": "The cluster that the access entry is created for."
  },
  {
    "name": "principal_arn",
    "type": "string",
    "description": "The principal ARN that the access entry is created for."
  },
  {
    "name": "username",
    "type": "string",
    "description": "The Kubernetes user that the access entry is associated with."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource.",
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
    "name": "access_entry_arn",
    "type": "string",
    "description": "The ARN of the access entry."
  },
  {
    "name": "kubernetes_groups",
    "type": "array",
    "description": "The Kubernetes groups that the access entry is associated with."
  },
  {
    "name": "access_policies",
    "type": "array",
    "description": "An array of access policies that are associated with the access entry.",
    "children": [
      {
        "name": "policy_arn",
        "type": "string",
        "description": "The ARN of the access policy to add to the access entry."
      },
      {
        "name": "access_scope",
        "type": "object",
        "description": "The access scope of the access policy.",
        "children": [
          {
            "name": "type",
            "type": "string",
            "description": "The type of the access scope."
          },
          {
            "name": "namespaces",
            "type": "array",
            "description": "The namespaces to associate with the access scope. Only specify if Type is set to 'namespace'."
          }
        ]
      }
    ]
  },
  {
    "name": "type",
    "type": "string",
    "description": "The node type to associate with the access entry."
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
    "name": "cluster_name",
    "type": "string",
    "description": "The cluster that the access entry is created for."
  },
  {
    "name": "principal_arn",
    "type": "string",
    "description": "The principal ARN that the access entry is created for."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-eks-accessentry.html"><code>AWS::EKS::AccessEntry</code></a>.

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
    <td><code>access_entries</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="PrincipalArn, ClusterName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>access_entries</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>access_entries</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>access_entries_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>access_entries</code></td>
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

Gets all properties from an individual <code>access_entry</code>.
```sql
SELECT
  region,
  cluster_name,
  principal_arn,
  username,
  tags,
  access_entry_arn,
  kubernetes_groups,
  access_policies,
  type
FROM awscc.eks.access_entries
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ principal_arn }}|{{ cluster_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>access_entries</code> in a region.
```sql
SELECT
  region,
  principal_arn,
  cluster_name
FROM awscc.eks.access_entries_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>access_entry</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.eks.access_entries (
  ClusterName,
  PrincipalArn,
  region
)
SELECT
  '{{ cluster_name }}',
  '{{ principal_arn }}',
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
INSERT INTO awscc.eks.access_entries (
  ClusterName,
  PrincipalArn,
  Username,
  Tags,
  KubernetesGroups,
  AccessPolicies,
  Type,
  region
)
SELECT
  '{{ cluster_name }}',
  '{{ principal_arn }}',
  '{{ username }}',
  '{{ tags }}',
  '{{ kubernetes_groups }}',
  '{{ access_policies }}',
  '{{ type }}',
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
  - name: access_entry
    props:
      - name: cluster_name
        value: '{{ cluster_name }}'
      - name: principal_arn
        value: '{{ principal_arn }}'
      - name: username
        value: '{{ username }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: kubernetes_groups
        value:
          - '{{ kubernetes_groups[0] }}'
      - name: access_policies
        value:
          - policy_arn: '{{ policy_arn }}'
            access_scope:
              type: '{{ type }}'
              namespaces:
                - '{{ namespaces[0] }}'
      - name: type
        value: '{{ type }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>access_entry</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.eks.access_entries
SET PatchDocument = string('{{ {
    "Username": username,
    "Tags": tags,
    "KubernetesGroups": kubernetes_groups,
    "AccessPolicies": access_policies
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ principal_arn }}|{{ cluster_name }}'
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
DELETE FROM awscc.eks.access_entries
WHERE
  Identifier = '{{ principal_arn }}|{{ cluster_name }}' AND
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

To operate on the <code>access_entries</code> resource, the following permissions are required:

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
eks:CreateAccessEntry,
eks:DescribeAccessEntry,
eks:AssociateAccessPolicy,
eks:TagResource,
eks:ListAssociatedAccessPolicies
```

</TabItem>
<TabItem value="read">

```json
eks:DescribeAccessEntry,
eks:ListAssociatedAccessPolicies
```

</TabItem>
<TabItem value="update">

```json
eks:DescribeAccessEntry,
eks:ListAssociatedAccessPolicies,
eks:UpdateAccessEntry,
eks:AssociateAccessPolicy,
eks:DisassociateAccessPolicy,
eks:TagResource,
eks:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
eks:DeleteAccessEntry,
eks:DescribeAccessEntry
```

</TabItem>
<TabItem value="list">

```json
eks:ListAccessEntries
```

</TabItem>
</Tabs>