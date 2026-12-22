---
title: pull_through_cache_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - pull_through_cache_rules
  - ecr
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the pull_through_cache_rules resource in the awscc ecr service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>pull_through_cache_rule</code> resource or lists <code>pull_through_cache_rules</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>pull_through_cache_rules</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The <code>AWS::ECR::PullThroughCacheRule</code> resource creates or updates a pull through cache rule. A pull through cache rule provides a way to cache images from an upstream registry in your Amazon ECR private registry.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.ecr.pull_through_cache_rules" /></td></tr>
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
    "name": "ecr_repository_prefix",
    "type": "string",
    "description": "The Amazon ECR repository prefix associated with the pull through cache rule."
  },
  {
    "name": "upstream_registry_url",
    "type": "string",
    "description": "The upstream registry URL associated with the pull through cache rule."
  },
  {
    "name": "credential_arn",
    "type": "string",
    "description": "The ARN of the Secrets Manager secret associated with the pull through cache rule."
  },
  {
    "name": "upstream_registry",
    "type": "string",
    "description": "The name of the upstream source registry associated with the pull through cache rule."
  },
  {
    "name": "custom_role_arn",
    "type": "string",
    "description": "The ARN of the IAM role associated with the pull through cache rule."
  },
  {
    "name": "upstream_repository_prefix",
    "type": "string",
    "description": "The upstream repository prefix associated with the pull through cache rule."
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
    "name": "ecr_repository_prefix",
    "type": "string",
    "description": "The Amazon ECR repository prefix associated with the pull through cache rule."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ecr-pullthroughcacherule.html"><code>AWS::ECR::PullThroughCacheRule</code></a>.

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
    <td><code>pull_through_cache_rules</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>pull_through_cache_rules</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>pull_through_cache_rules</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>pull_through_cache_rules_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>pull_through_cache_rules</code></td>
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

Gets all properties from an individual <code>pull_through_cache_rule</code>.
```sql
SELECT
  region,
  ecr_repository_prefix,
  upstream_registry_url,
  credential_arn,
  upstream_registry,
  custom_role_arn,
  upstream_repository_prefix
FROM awscc.ecr.pull_through_cache_rules
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ ecr_repository_prefix }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>pull_through_cache_rules</code> in a region.
```sql
SELECT
  region,
  ecr_repository_prefix
FROM awscc.ecr.pull_through_cache_rules_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>pull_through_cache_rule</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.ecr.pull_through_cache_rules (
  EcrRepositoryPrefix,
  UpstreamRegistryUrl,
  CredentialArn,
  UpstreamRegistry,
  CustomRoleArn,
  UpstreamRepositoryPrefix,
  region
)
SELECT
  '{{ ecr_repository_prefix }}',
  '{{ upstream_registry_url }}',
  '{{ credential_arn }}',
  '{{ upstream_registry }}',
  '{{ custom_role_arn }}',
  '{{ upstream_repository_prefix }}',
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
INSERT INTO awscc.ecr.pull_through_cache_rules (
  EcrRepositoryPrefix,
  UpstreamRegistryUrl,
  CredentialArn,
  UpstreamRegistry,
  CustomRoleArn,
  UpstreamRepositoryPrefix,
  region
)
SELECT
  '{{ ecr_repository_prefix }}',
  '{{ upstream_registry_url }}',
  '{{ credential_arn }}',
  '{{ upstream_registry }}',
  '{{ custom_role_arn }}',
  '{{ upstream_repository_prefix }}',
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
  - name: pull_through_cache_rule
    props:
      - name: ecr_repository_prefix
        value: '{{ ecr_repository_prefix }}'
      - name: upstream_registry_url
        value: '{{ upstream_registry_url }}'
      - name: credential_arn
        value: '{{ credential_arn }}'
      - name: upstream_registry
        value: '{{ upstream_registry }}'
      - name: custom_role_arn
        value: '{{ custom_role_arn }}'
      - name: upstream_repository_prefix
        value: '{{ upstream_repository_prefix }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.ecr.pull_through_cache_rules
WHERE
  Identifier = '{{ ecr_repository_prefix }}' AND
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

To operate on the <code>pull_through_cache_rules</code> resource, the following permissions are required:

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
ecr:DescribePullThroughCacheRules,
ecr:CreatePullThroughCacheRule,
ecr:DeletePullThroughCacheRule,
iam:CreateServiceLinkedRole,
secretsmanager:GetSecretValue,
iam:PassRole
```

</TabItem>
<TabItem value="read">

```json
ecr:DescribePullThroughCacheRules
```

</TabItem>
<TabItem value="update">

```json
ecr:DescribePullThroughCacheRules,
ecr:CreatePullThroughCacheRule,
ecr:DeletePullThroughCacheRule,
iam:CreateServiceLinkedRole,
secretsmanager:GetSecretValue,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
ecr:DescribePullThroughCacheRules,
ecr:DeletePullThroughCacheRule
```

</TabItem>
<TabItem value="list">

```json
ecr:DescribePullThroughCacheRules
```

</TabItem>
</Tabs>