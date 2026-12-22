---
title: deployment_strategies
hide_title: false
hide_table_of_contents: false
keywords:
  - deployment_strategies
  - appconfig
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the deployment_strategies resource in the awscc appconfig service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>deployment_strategy</code> resource or lists <code>deployment_strategies</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>deployment_strategies</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::AppConfig::DeploymentStrategy</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.appconfig.deployment_strategies" /></td></tr>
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
    "name": "deployment_duration_in_minutes",
    "type": "number",
    "description": "Total amount of time for a deployment to last."
  },
  {
    "name": "description",
    "type": "string",
    "description": "A description of the deployment strategy."
  },
  {
    "name": "final_bake_time_in_minutes",
    "type": "number",
    "description": "Specifies the amount of time AWS AppConfig monitors for Amazon CloudWatch alarms after the configuration has been deployed to 100% of its targets, before considering the deployment to be complete. If an alarm is triggered during this time, AWS AppConfig rolls back the deployment. You must configure permissions for AWS AppConfig to roll back based on CloudWatch alarms. For more information, see Configuring permissions for rollback based on Amazon CloudWatch alarms in the AWS AppConfig User Guide."
  },
  {
    "name": "growth_factor",
    "type": "number",
    "description": "The percentage of targets to receive a deployed configuration during each interval."
  },
  {
    "name": "growth_type",
    "type": "string",
    "description": "<details><summary>The algorithm used to define how percentage grows over time. AWS AppConfig supports the following growth types:</summary>Linear: For this type, AWS AppConfig processes the deployment by dividing the total number of targets by the value specified for Step percentage. For example, a linear deployment that uses a Step percentage of 10 deploys the configuration to 10 percent of the hosts. After those deployments are complete, the system deploys the configuration to the next 10 percent. This continues until 100% of the targets have successfully received the configuration.<br />Exponential: For this type, AWS AppConfig processes the deployment exponentially using the following formula: G*(2^N). In this formula, G is the growth factor specified by the user and N is the number of steps until the configuration is deployed to all targets. For example, if you specify a growth factor of 2, then the system rolls out the configuration as follows:<br />2*(2^0)<br />2*(2^1)<br />2*(2^2)<br />Expressed numerically, the deployment rolls out as follows: 2% of the targets, 4% of the targets, 8% of the targets, and continues until the configuration has been deployed to all targets.</details>"
  },
  {
    "name": "name",
    "type": "string",
    "description": "A name for the deployment strategy."
  },
  {
    "name": "replicate_to",
    "type": "string",
    "description": "Save the deployment strategy to a Systems Manager (SSM) document."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "Assigns metadata to an AWS AppConfig resource. Tags help organize and categorize your AWS AppConfig resources. Each tag consists of a key and an optional value, both of which you define. You can specify a maximum of 50 tags for a resource.",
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
    "name": "id",
    "type": "string",
    "description": "The deployment strategy ID."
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
    "name": "id",
    "type": "string",
    "description": "The deployment strategy ID."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-appconfig-deploymentstrategy.html"><code>AWS::AppConfig::DeploymentStrategy</code></a>.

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
    <td><code>deployment_strategies</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="DeploymentDurationInMinutes, GrowthFactor, Name, ReplicateTo, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>deployment_strategies</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>deployment_strategies</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>deployment_strategies_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>deployment_strategies</code></td>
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

Gets all properties from an individual <code>deployment_strategy</code>.
```sql
SELECT
  region,
  deployment_duration_in_minutes,
  description,
  final_bake_time_in_minutes,
  growth_factor,
  growth_type,
  name,
  replicate_to,
  tags,
  id
FROM awscc.appconfig.deployment_strategies
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>deployment_strategies</code> in a region.
```sql
SELECT
  region,
  id
FROM awscc.appconfig.deployment_strategies_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>deployment_strategy</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.appconfig.deployment_strategies (
  DeploymentDurationInMinutes,
  GrowthFactor,
  Name,
  ReplicateTo,
  region
)
SELECT
  '{{ deployment_duration_in_minutes }}',
  '{{ growth_factor }}',
  '{{ name }}',
  '{{ replicate_to }}',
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
INSERT INTO awscc.appconfig.deployment_strategies (
  DeploymentDurationInMinutes,
  Description,
  FinalBakeTimeInMinutes,
  GrowthFactor,
  GrowthType,
  Name,
  ReplicateTo,
  Tags,
  region
)
SELECT
  '{{ deployment_duration_in_minutes }}',
  '{{ description }}',
  '{{ final_bake_time_in_minutes }}',
  '{{ growth_factor }}',
  '{{ growth_type }}',
  '{{ name }}',
  '{{ replicate_to }}',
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
  - name: deployment_strategy
    props:
      - name: deployment_duration_in_minutes
        value: null
      - name: description
        value: '{{ description }}'
      - name: final_bake_time_in_minutes
        value: null
      - name: growth_factor
        value: null
      - name: growth_type
        value: '{{ growth_type }}'
      - name: name
        value: '{{ name }}'
      - name: replicate_to
        value: '{{ replicate_to }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>deployment_strategy</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.appconfig.deployment_strategies
SET PatchDocument = string('{{ {
    "DeploymentDurationInMinutes": deployment_duration_in_minutes,
    "Description": description,
    "FinalBakeTimeInMinutes": final_bake_time_in_minutes,
    "GrowthFactor": growth_factor,
    "GrowthType": growth_type,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ id }}'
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
DELETE FROM awscc.appconfig.deployment_strategies
WHERE
  Identifier = '{{ id }}' AND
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

To operate on the <code>deployment_strategies</code> resource, the following permissions are required:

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
appconfig:CreateDeploymentStrategy,
appconfig:TagResource
```

</TabItem>
<TabItem value="read">

```json
appconfig:GetDeploymentStrategy,
appconfig:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
appconfig:UpdateDeploymentStrategy,
appconfig:TagResource,
appconfig:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
appconfig:DeleteDeploymentStrategy
```

</TabItem>
<TabItem value="list">

```json
appconfig:ListDeploymentStrategies
```

</TabItem>
</Tabs>