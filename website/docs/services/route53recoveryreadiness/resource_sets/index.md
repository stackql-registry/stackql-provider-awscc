---
title: resource_sets
hide_title: false
hide_table_of_contents: false
keywords:
  - resource_sets
  - route53recoveryreadiness
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the resource_sets resource in the awscc route53recoveryreadiness service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>resource_set</code> resource or lists <code>resource_sets</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>resource_sets</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Schema for the AWS Route53 Recovery Readiness ResourceSet Resource and API.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.route53recoveryreadiness.resource_sets" /></td></tr>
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
    "name": "resource_set_name",
    "type": "string",
    "description": "The name of the resource set to create."
  },
  {
    "name": "resources",
    "type": "array",
    "description": "A list of resource objects in the resource set.",
    "children": [
      {
        "name": "resource_arn",
        "type": "string",
        "description": "The Amazon Resource Name (ARN) of the AWS resource."
      },
      {
        "name": "component_id",
        "type": "string",
        "description": "The component identifier of the resource, generated when DNS target resource is used."
      },
      {
        "name": "dns_target_resource",
        "type": "object",
        "description": "A component for DNS/routing control readiness checks.",
        "children": [
          {
            "name": "domain_name",
            "type": "string",
            "description": "The domain name that acts as an ingress point to a portion of the customer application."
          },
          {
            "name": "record_set_id",
            "type": "string",
            "description": "The Route 53 record set ID that will uniquely identify a DNS record, given a name and a type."
          },
          {
            "name": "hosted_zone_arn",
            "type": "string",
            "description": "The hosted zone Amazon Resource Name (ARN) that contains the DNS record with the provided name of the target resource."
          },
          {
            "name": "record_type",
            "type": "string",
            "description": "The type of DNS record of the target resource."
          },
          {
            "name": "target_resource",
            "type": "object",
            "description": "The target resource that the Route 53 record points to.",
            "children": [
              {
                "name": "n_lb_resource",
                "type": "object",
                "description": "The Network Load Balancer resource that a DNS target resource points to."
              },
              {
                "name": "r53_resource",
                "type": "object",
                "description": "The Route 53 resource that a DNS target resource record points to."
              }
            ]
          }
        ]
      },
      {
        "name": "readiness_scopes",
        "type": "array",
        "description": "A list of recovery group Amazon Resource Names (ARNs) and cell ARNs that this resource is contained within."
      }
    ]
  },
  {
    "name": "resource_set_arn",
    "type": "string",
    "description": "The Amazon Resource Name (ARN) of the resource set."
  },
  {
    "name": "resource_set_type",
    "type": "string",
    "description": "<details><summary>The resource type of the resources in the resource set. Enter one of the following values for resource type:</summary>AWS: :AutoScaling: :AutoScalingGroup, AWS: :CloudWatch: :Alarm, AWS: :EC2: :CustomerGateway, AWS: :DynamoDB: :Table, AWS: :EC2: :Volume, AWS: :ElasticLoadBalancing: :LoadBalancer, AWS: :ElasticLoadBalancingV2: :LoadBalancer, AWS: :MSK: :Cluster, AWS: :RDS: :DBCluster, AWS: :Route53: :HealthCheck, AWS: :SQS: :Queue, AWS: :SNS: :Topic, AWS: :SNS: :Subscription, AWS: :EC2: :VPC, AWS: :EC2: :VPNConnection, AWS: :EC2: :VPNGateway, AWS::Route53RecoveryReadiness::DNSTargetResource</details>"
  },
  {
    "name": "tags",
    "type": "array",
    "description": "A tag to associate with the parameters for a resource set.",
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
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
<TabItem value="list">

<SchemaTable fields={[
  {
    "name": "resource_set_name",
    "type": "string",
    "description": "The name of the resource set to create."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-route53recoveryreadiness-resourceset.html"><code>AWS::Route53RecoveryReadiness::ResourceSet</code></a>.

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
    <td><code>resource_sets</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="ResourceSetType, Resources, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>resource_sets</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>resource_sets</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>resource_sets_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>resource_sets</code></td>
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

Gets all properties from an individual <code>resource_set</code>.
```sql
SELECT
  region,
  resource_set_name,
  resources,
  resource_set_arn,
  resource_set_type,
  tags
FROM awscc.route53recoveryreadiness.resource_sets
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ resource_set_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>resource_sets</code> in a region.
```sql
SELECT
  region,
  resource_set_name
FROM awscc.route53recoveryreadiness.resource_sets_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>resource_set</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.route53recoveryreadiness.resource_sets (
  Resources,
  ResourceSetType,
  region
)
SELECT
  '{{ resources }}',
  '{{ resource_set_type }}',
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
INSERT INTO awscc.route53recoveryreadiness.resource_sets (
  ResourceSetName,
  Resources,
  ResourceSetType,
  Tags,
  region
)
SELECT
  '{{ resource_set_name }}',
  '{{ resources }}',
  '{{ resource_set_type }}',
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
  - name: resource_set
    props:
      - name: resource_set_name
        value: '{{ resource_set_name }}'
      - name: resources
        value:
          - resource_arn: '{{ resource_arn }}'
            component_id: '{{ component_id }}'
            dns_target_resource:
              domain_name: '{{ domain_name }}'
              record_set_id: '{{ record_set_id }}'
              hosted_zone_arn: '{{ hosted_zone_arn }}'
              record_type: '{{ record_type }}'
              target_resource:
                n_lb_resource:
                  arn: '{{ arn }}'
                r53_resource:
                  domain_name: '{{ domain_name }}'
                  record_set_id: '{{ record_set_id }}'
            readiness_scopes:
              - '{{ readiness_scopes[0] }}'
      - name: resource_set_type
        value: '{{ resource_set_type }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>resource_set</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.route53recoveryreadiness.resource_sets
SET PatchDocument = string('{{ {
    "Resources": resources,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ resource_set_name }}'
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
DELETE FROM awscc.route53recoveryreadiness.resource_sets
WHERE
  Identifier = '{{ resource_set_name }}' AND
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

To operate on the <code>resource_sets</code> resource, the following permissions are required:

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
route53-recovery-readiness:CreateResourceSet,
route53-recovery-readiness:GetResourceSet,
route53-recovery-readiness:GetRecoveryGroup,
route53-recovery-readiness:GetCell,
route53-recovery-readiness:ListTagsForResources,
route53-recovery-readiness:TagResource
```

</TabItem>
<TabItem value="read">

```json
route53-recovery-readiness:GetResourceSet,
route53-recovery-readiness:ListTagsForResources
```

</TabItem>
<TabItem value="update">

```json
route53-recovery-readiness:UpdateResourceSet,
route53-recovery-readiness:GetResourceSet,
route53-recovery-readiness:GetRecoveryGroup,
route53-recovery-readiness:GetCell,
route53-recovery-readiness:ListTagsForResources,
route53-recovery-readiness:TagResource,
route53-recovery-readiness:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
route53-recovery-readiness:DeleteResourceSet,
route53-recovery-readiness:GetResourceSet
```

</TabItem>
<TabItem value="list">

```json
route53-recovery-readiness:ListResourceSets
```

</TabItem>
</Tabs>