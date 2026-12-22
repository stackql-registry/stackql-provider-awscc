---
title: verified_access_trust_providers
hide_title: false
hide_table_of_contents: false
keywords:
  - verified_access_trust_providers
  - ec2
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the verified_access_trust_providers resource in the awscc ec2 service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>verified_access_trust_provider</code> resource or lists <code>verified_access_trust_providers</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>verified_access_trust_providers</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The AWS::EC2::VerifiedAccessTrustProvider type describes a verified access trust provider</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.ec2.verified_access_trust_providers" /></td></tr>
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
    "name": "trust_provider_type",
    "type": "string",
    "description": "Type of trust provider. Possible values: user|device"
  },
  {
    "name": "device_trust_provider_type",
    "type": "string",
    "description": "The type of device-based trust provider. Possible values: jamf|crowdstrike"
  },
  {
    "name": "user_trust_provider_type",
    "type": "string",
    "description": "The type of device-based trust provider. Possible values: oidc|iam-identity-center"
  },
  {
    "name": "oidc_options",
    "type": "object",
    "description": "The OpenID Connect details for an oidc -type, user-identity based trust provider.",
    "children": [
      {
        "name": "issuer",
        "type": "string",
        "description": "The OIDC issuer."
      },
      {
        "name": "authorization_endpoint",
        "type": "string",
        "description": "The OIDC authorization endpoint."
      },
      {
        "name": "token_endpoint",
        "type": "string",
        "description": "The OIDC token endpoint."
      },
      {
        "name": "user_info_endpoint",
        "type": "string",
        "description": "The OIDC user info endpoint."
      },
      {
        "name": "client_id",
        "type": "string",
        "description": "The client identifier."
      },
      {
        "name": "client_secret",
        "type": "string",
        "description": "The client secret."
      },
      {
        "name": "scope",
        "type": "string",
        "description": "OpenID Connect (OIDC) scopes are used by an application during authentication to authorize access to details of a user. Each scope returns a specific set of user attributes."
      }
    ]
  },
  {
    "name": "device_options",
    "type": "object",
    "description": "The options for device identity based trust providers.",
    "children": [
      {
        "name": "tenant_id",
        "type": "string",
        "description": "The ID of the tenant application with the device-identity provider."
      },
      {
        "name": "public_signing_key_url",
        "type": "string",
        "description": "URL Verified Access will use to verify authenticity of the device tokens."
      }
    ]
  },
  {
    "name": "policy_reference_name",
    "type": "string",
    "description": "The identifier to be used when working with policy rules."
  },
  {
    "name": "creation_time",
    "type": "string",
    "description": "The creation time."
  },
  {
    "name": "last_updated_time",
    "type": "string",
    "description": "The last updated time."
  },
  {
    "name": "verified_access_trust_provider_id",
    "type": "string",
    "description": "The ID of the Amazon Web Services Verified Access trust provider."
  },
  {
    "name": "description",
    "type": "string",
    "description": "A description for the Amazon Web Services Verified Access trust provider."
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
    "name": "sse_specification",
    "type": "object",
    "description": "The configuration options for customer provided KMS encryption.",
    "children": [
      {
        "name": "kms_key_arn",
        "type": "string",
        "description": "KMS Key Arn used to encrypt the group policy"
      },
      {
        "name": "customer_managed_key_enabled",
        "type": "boolean",
        "description": "Whether to encrypt the policy with the provided key or disable encryption"
      }
    ]
  },
  {
    "name": "native_application_oidc_options",
    "type": "object",
    "description": "The OpenID Connect details for an oidc -type, user-identity based trust provider for L4.",
    "children": [
      {
        "name": "issuer",
        "type": "string",
        "description": "The OIDC issuer."
      },
      {
        "name": "authorization_endpoint",
        "type": "string",
        "description": "The OIDC authorization endpoint."
      },
      {
        "name": "token_endpoint",
        "type": "string",
        "description": "The OIDC token endpoint."
      },
      {
        "name": "user_info_endpoint",
        "type": "string",
        "description": "The OIDC user info endpoint."
      },
      {
        "name": "client_id",
        "type": "string",
        "description": "The client identifier."
      },
      {
        "name": "client_secret",
        "type": "string",
        "description": "The client secret."
      },
      {
        "name": "scope",
        "type": "string",
        "description": "OpenID Connect (OIDC) scopes are used by an application during authentication to authorize access to details of a user. Each scope returns a specific set of user attributes."
      },
      {
        "name": "public_signing_key_endpoint",
        "type": "string",
        "description": "The public signing key for endpoint"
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
    "name": "verified_access_trust_provider_id",
    "type": "string",
    "description": "The ID of the Amazon Web Services Verified Access trust provider."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ec2-verifiedaccesstrustprovider.html"><code>AWS::EC2::VerifiedAccessTrustProvider</code></a>.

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
    <td><code>verified_access_trust_providers</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="TrustProviderType, PolicyReferenceName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>verified_access_trust_providers</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>verified_access_trust_providers</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>verified_access_trust_providers_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>verified_access_trust_providers</code></td>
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

Gets all properties from an individual <code>verified_access_trust_provider</code>.
```sql
SELECT
  region,
  trust_provider_type,
  device_trust_provider_type,
  user_trust_provider_type,
  oidc_options,
  device_options,
  policy_reference_name,
  creation_time,
  last_updated_time,
  verified_access_trust_provider_id,
  description,
  tags,
  sse_specification,
  native_application_oidc_options
FROM awscc.ec2.verified_access_trust_providers
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ verified_access_trust_provider_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>verified_access_trust_providers</code> in a region.
```sql
SELECT
  region,
  verified_access_trust_provider_id
FROM awscc.ec2.verified_access_trust_providers_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>verified_access_trust_provider</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.ec2.verified_access_trust_providers (
  TrustProviderType,
  PolicyReferenceName,
  region
)
SELECT
  '{{ trust_provider_type }}',
  '{{ policy_reference_name }}',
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
INSERT INTO awscc.ec2.verified_access_trust_providers (
  TrustProviderType,
  DeviceTrustProviderType,
  UserTrustProviderType,
  OidcOptions,
  DeviceOptions,
  PolicyReferenceName,
  Description,
  Tags,
  SseSpecification,
  NativeApplicationOidcOptions,
  region
)
SELECT
  '{{ trust_provider_type }}',
  '{{ device_trust_provider_type }}',
  '{{ user_trust_provider_type }}',
  '{{ oidc_options }}',
  '{{ device_options }}',
  '{{ policy_reference_name }}',
  '{{ description }}',
  '{{ tags }}',
  '{{ sse_specification }}',
  '{{ native_application_oidc_options }}',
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
  - name: verified_access_trust_provider
    props:
      - name: trust_provider_type
        value: '{{ trust_provider_type }}'
      - name: device_trust_provider_type
        value: '{{ device_trust_provider_type }}'
      - name: user_trust_provider_type
        value: '{{ user_trust_provider_type }}'
      - name: oidc_options
        value:
          issuer: '{{ issuer }}'
          authorization_endpoint: '{{ authorization_endpoint }}'
          token_endpoint: '{{ token_endpoint }}'
          user_info_endpoint: '{{ user_info_endpoint }}'
          client_id: '{{ client_id }}'
          client_secret: '{{ client_secret }}'
          scope: '{{ scope }}'
      - name: device_options
        value:
          tenant_id: '{{ tenant_id }}'
          public_signing_key_url: '{{ public_signing_key_url }}'
      - name: policy_reference_name
        value: '{{ policy_reference_name }}'
      - name: description
        value: '{{ description }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: sse_specification
        value:
          kms_key_arn: '{{ kms_key_arn }}'
          customer_managed_key_enabled: '{{ customer_managed_key_enabled }}'
      - name: native_application_oidc_options
        value:
          issuer: '{{ issuer }}'
          authorization_endpoint: '{{ authorization_endpoint }}'
          token_endpoint: '{{ token_endpoint }}'
          user_info_endpoint: '{{ user_info_endpoint }}'
          client_id: '{{ client_id }}'
          client_secret: '{{ client_secret }}'
          scope: '{{ scope }}'
          public_signing_key_endpoint: '{{ public_signing_key_endpoint }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>verified_access_trust_provider</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.ec2.verified_access_trust_providers
SET PatchDocument = string('{{ {
    "OidcOptions": oidc_options,
    "Description": description,
    "Tags": tags,
    "SseSpecification": sse_specification,
    "NativeApplicationOidcOptions": native_application_oidc_options
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ verified_access_trust_provider_id }}'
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
DELETE FROM awscc.ec2.verified_access_trust_providers
WHERE
  Identifier = '{{ verified_access_trust_provider_id }}' AND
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

To operate on the <code>verified_access_trust_providers</code> resource, the following permissions are required:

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
ec2:CreateVerifiedAccessTrustProvider,
ec2:DescribeVerifiedAccessTrustProviders,
ec2:CreateTags,
ec2:DescribeTags,
sso:GetSharedSsoConfiguration,
kms:DescribeKey,
kms:RetireGrant,
kms:CreateGrant,
kms:GenerateDataKey,
kms:Decrypt
```

</TabItem>
<TabItem value="read">

```json
ec2:DescribeVerifiedAccessTrustProviders,
ec2:DescribeTags,
kms:DescribeKey,
kms:GenerateDataKey,
kms:Decrypt
```

</TabItem>
<TabItem value="update">

```json
ec2:ModifyVerifiedAccessTrustProvider,
ec2:DescribeVerifiedAccessTrustProviders,
ec2:DescribeTags,
ec2:DeleteTags,
ec2:CreateTags,
kms:DescribeKey,
kms:RetireGrant,
kms:CreateGrant,
kms:GenerateDataKey,
kms:Decrypt
```

</TabItem>
<TabItem value="delete">

```json
ec2:DeleteVerifiedAccessTrustProvider,
ec2:DeleteTags,
ec2:DescribeVerifiedAccessTrustProviders,
ec2:DescribeTags,
kms:DescribeKey,
kms:RetireGrant,
kms:CreateGrant,
kms:GenerateDataKey,
kms:Decrypt
```

</TabItem>
<TabItem value="list">

```json
ec2:DescribeVerifiedAccessTrustProviders,
ec2:DescribeTags,
kms:DescribeKey,
kms:GenerateDataKey,
kms:Decrypt
```

</TabItem>
</Tabs>