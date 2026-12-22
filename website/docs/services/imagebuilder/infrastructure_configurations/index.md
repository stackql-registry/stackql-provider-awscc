---
title: infrastructure_configurations
hide_title: false
hide_table_of_contents: false
keywords:
  - infrastructure_configurations
  - imagebuilder
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the infrastructure_configurations resource in the awscc imagebuilder service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>infrastructure_configuration</code> resource or lists <code>infrastructure_configurations</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>infrastructure_configurations</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource schema for AWS::ImageBuilder::InfrastructureConfiguration</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.imagebuilder.infrastructure_configurations" /></td></tr>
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
    "description": "The Amazon Resource Name (ARN) of the infrastructure configuration."
  },
  {
    "name": "name",
    "type": "string",
    "description": "The name of the infrastructure configuration."
  },
  {
    "name": "description",
    "type": "string",
    "description": "The description of the infrastructure configuration."
  },
  {
    "name": "instance_types",
    "type": "array",
    "description": "The instance types of the infrastructure configuration."
  },
  {
    "name": "security_group_ids",
    "type": "array",
    "description": "The security group IDs of the infrastructure configuration."
  },
  {
    "name": "logging",
    "type": "object",
    "description": "The logging configuration of the infrastructure configuration.",
    "children": [
      {
        "name": "s3_logs",
        "type": "object",
        "description": "The S3 path in which to store the logs.",
        "children": [
          {
            "name": "s3_bucket_name",
            "type": "string",
            "description": "S3BucketName"
          },
          {
            "name": "s3_key_prefix",
            "type": "string",
            "description": "S3KeyPrefix"
          }
        ]
      }
    ]
  },
  {
    "name": "subnet_id",
    "type": "string",
    "description": "The subnet ID of the infrastructure configuration."
  },
  {
    "name": "key_pair",
    "type": "string",
    "description": "The EC2 key pair of the infrastructure configuration.."
  },
  {
    "name": "terminate_instance_on_failure",
    "type": "boolean",
    "description": "The terminate instance on failure configuration of the infrastructure configuration."
  },
  {
    "name": "instance_profile_name",
    "type": "string",
    "description": "The instance profile of the infrastructure configuration."
  },
  {
    "name": "instance_metadata_options",
    "type": "object",
    "description": "The instance metadata option settings for the infrastructure configuration.",
    "children": [
      {
        "name": "http_put_response_hop_limit",
        "type": "integer",
        "description": "Limit the number of hops that an instance metadata request can traverse to reach its destination."
      },
      {
        "name": "http_tokens",
        "type": "string",
        "description": "Indicates whether a signed token header is required for instance metadata retrieval requests. The values affect the response as follows:"
      }
    ]
  },
  {
    "name": "sns_topic_arn",
    "type": "string",
    "description": "The SNS Topic Amazon Resource Name (ARN) of the infrastructure configuration."
  },
  {
    "name": "resource_tags",
    "type": "object",
    "description": "The tags attached to the resource created by Image Builder."
  },
  {
    "name": "tags",
    "type": "object",
    "description": "The tags associated with the component."
  },
  {
    "name": "placement",
    "type": "object",
    "description": "The placement option settings for the infrastructure configuration.",
    "children": [
      {
        "name": "availability_zone",
        "type": "string",
        "description": "AvailabilityZone"
      },
      {
        "name": "tenancy",
        "type": "string",
        "description": "Tenancy"
      },
      {
        "name": "host_id",
        "type": "string",
        "description": "HostId"
      },
      {
        "name": "host_resource_group_arn",
        "type": "string",
        "description": "HostResourceGroupArn"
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
    "description": "The Amazon Resource Name (ARN) of the infrastructure configuration."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-imagebuilder-infrastructureconfiguration.html"><code>AWS::ImageBuilder::InfrastructureConfiguration</code></a>.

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
    <td><code>infrastructure_configurations</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, InstanceProfileName, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>infrastructure_configurations</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>infrastructure_configurations</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>infrastructure_configurations_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>infrastructure_configurations</code></td>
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

Gets all properties from an individual <code>infrastructure_configuration</code>.
```sql
SELECT
  region,
  arn,
  name,
  description,
  instance_types,
  security_group_ids,
  logging,
  subnet_id,
  key_pair,
  terminate_instance_on_failure,
  instance_profile_name,
  instance_metadata_options,
  sns_topic_arn,
  resource_tags,
  tags,
  placement
FROM awscc.imagebuilder.infrastructure_configurations
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>infrastructure_configurations</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.imagebuilder.infrastructure_configurations_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>infrastructure_configuration</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.imagebuilder.infrastructure_configurations (
  Name,
  InstanceProfileName,
  region
)
SELECT
  '{{ name }}',
  '{{ instance_profile_name }}',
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
INSERT INTO awscc.imagebuilder.infrastructure_configurations (
  Name,
  Description,
  InstanceTypes,
  SecurityGroupIds,
  Logging,
  SubnetId,
  KeyPair,
  TerminateInstanceOnFailure,
  InstanceProfileName,
  InstanceMetadataOptions,
  SnsTopicArn,
  ResourceTags,
  Tags,
  Placement,
  region
)
SELECT
  '{{ name }}',
  '{{ description }}',
  '{{ instance_types }}',
  '{{ security_group_ids }}',
  '{{ logging }}',
  '{{ subnet_id }}',
  '{{ key_pair }}',
  '{{ terminate_instance_on_failure }}',
  '{{ instance_profile_name }}',
  '{{ instance_metadata_options }}',
  '{{ sns_topic_arn }}',
  '{{ resource_tags }}',
  '{{ tags }}',
  '{{ placement }}',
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
  - name: infrastructure_configuration
    props:
      - name: name
        value: '{{ name }}'
      - name: description
        value: '{{ description }}'
      - name: instance_types
        value:
          - '{{ instance_types[0] }}'
      - name: security_group_ids
        value:
          - '{{ security_group_ids[0] }}'
      - name: logging
        value:
          s3_logs:
            s3_bucket_name: '{{ s3_bucket_name }}'
            s3_key_prefix: '{{ s3_key_prefix }}'
      - name: subnet_id
        value: '{{ subnet_id }}'
      - name: key_pair
        value: '{{ key_pair }}'
      - name: terminate_instance_on_failure
        value: '{{ terminate_instance_on_failure }}'
      - name: instance_profile_name
        value: '{{ instance_profile_name }}'
      - name: instance_metadata_options
        value:
          http_put_response_hop_limit: '{{ http_put_response_hop_limit }}'
          http_tokens: '{{ http_tokens }}'
      - name: sns_topic_arn
        value: '{{ sns_topic_arn }}'
      - name: resource_tags
        value: {}
      - name: tags
        value: {}
      - name: placement
        value:
          availability_zone: '{{ availability_zone }}'
          tenancy: '{{ tenancy }}'
          host_id: '{{ host_id }}'
          host_resource_group_arn: '{{ host_resource_group_arn }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>infrastructure_configuration</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.imagebuilder.infrastructure_configurations
SET PatchDocument = string('{{ {
    "Description": description,
    "InstanceTypes": instance_types,
    "SecurityGroupIds": security_group_ids,
    "Logging": logging,
    "SubnetId": subnet_id,
    "KeyPair": key_pair,
    "TerminateInstanceOnFailure": terminate_instance_on_failure,
    "InstanceProfileName": instance_profile_name,
    "InstanceMetadataOptions": instance_metadata_options,
    "SnsTopicArn": sns_topic_arn,
    "ResourceTags": resource_tags,
    "Tags": tags,
    "Placement": placement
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
DELETE FROM awscc.imagebuilder.infrastructure_configurations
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

To operate on the <code>infrastructure_configurations</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Update', value: 'update', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
iam:PassRole,
iam:GetRole,
iam:GetInstanceProfile,
iam:CreateServiceLinkedRole,
sns:Publish,
imagebuilder:TagResource,
imagebuilder:GetInfrastructureConfiguration,
imagebuilder:CreateInfrastructureConfiguration
```

</TabItem>
<TabItem value="update">

```json
iam:PassRole,
sns:Publish,
imagebuilder:GetInfrastructureConfiguration,
imagebuilder:UpdateInfrastructureConfiguration,
imagebuilder:TagResource,
imagebuilder:UntagResource
```

</TabItem>
<TabItem value="read">

```json
imagebuilder:GetInfrastructureConfiguration
```

</TabItem>
<TabItem value="delete">

```json
imagebuilder:UntagResource,
imagebuilder:GetInfrastructureConfiguration,
imagebuilder:DeleteInfrastructureConfiguration
```

</TabItem>
<TabItem value="list">

```json
imagebuilder:ListInfrastructureConfigurations
```

</TabItem>
</Tabs>