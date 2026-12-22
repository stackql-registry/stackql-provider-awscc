---
title: deployment_configs
hide_title: false
hide_table_of_contents: false
keywords:
  - deployment_configs
  - codedeploy
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the deployment_configs resource in the awscc codedeploy service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>deployment_config</code> resource or lists <code>deployment_configs</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>deployment_configs</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::CodeDeploy::DeploymentConfig</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.codedeploy.deployment_configs" /></td></tr>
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
    "name": "compute_platform",
    "type": "string",
    "description": "The destination platform type for the deployment (Lambda, Server, or ECS)."
  },
  {
    "name": "deployment_config_name",
    "type": "string",
    "description": "A name for the deployment configuration. If you don't specify a name, AWS CloudFormation generates a unique physical ID and uses that ID for the deployment configuration name. For more information, see Name Type."
  },
  {
    "name": "minimum_healthy_hosts",
    "type": "object",
    "description": "The minimum number of healthy instances that should be available at any time during the deployment. There are two parameters expected in the input: type and value.",
    "children": [
      {
        "name": "value",
        "type": "integer",
        "description": ""
      },
      {
        "name": "type",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "zonal_config",
    "type": "object",
    "description": "The zonal deployment config that specifies how the zonal deployment behaves",
    "children": [
      {
        "name": "first_zone_monitor_duration_in_seconds",
        "type": "integer",
        "description": ""
      },
      {
        "name": "monitor_duration_in_seconds",
        "type": "integer",
        "description": ""
      },
      {
        "name": "minimum_healthy_hosts_per_zone",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "value",
            "type": "integer",
            "description": ""
          },
          {
            "name": "type",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "traffic_routing_config",
    "type": "object",
    "description": "The configuration that specifies how the deployment traffic is routed.",
    "children": [
      {
        "name": "type",
        "type": "string",
        "description": ""
      },
      {
        "name": "time_based_linear",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "linear_interval",
            "type": "integer",
            "description": ""
          },
          {
            "name": "linear_percentage",
            "type": "integer",
            "description": ""
          }
        ]
      },
      {
        "name": "time_based_canary",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "canary_percentage",
            "type": "integer",
            "description": ""
          },
          {
            "name": "canary_interval",
            "type": "integer",
            "description": ""
          }
        ]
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
    "name": "deployment_config_name",
    "type": "string",
    "description": "A name for the deployment configuration. If you don't specify a name, AWS CloudFormation generates a unique physical ID and uses that ID for the deployment configuration name. For more information, see Name Type."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-codedeploy-deploymentconfig.html"><code>AWS::CodeDeploy::DeploymentConfig</code></a>.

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
    <td><code>deployment_configs</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>deployment_configs</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>deployment_configs_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>deployment_configs</code></td>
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

Gets all properties from an individual <code>deployment_config</code>.
```sql
SELECT
  region,
  compute_platform,
  deployment_config_name,
  minimum_healthy_hosts,
  zonal_config,
  traffic_routing_config
FROM awscc.codedeploy.deployment_configs
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ deployment_config_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>deployment_configs</code> in a region.
```sql
SELECT
  region,
  deployment_config_name
FROM awscc.codedeploy.deployment_configs_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>deployment_config</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.codedeploy.deployment_configs (
  ComputePlatform,
  DeploymentConfigName,
  MinimumHealthyHosts,
  ZonalConfig,
  TrafficRoutingConfig,
  region
)
SELECT
  '{{ compute_platform }}',
  '{{ deployment_config_name }}',
  '{{ minimum_healthy_hosts }}',
  '{{ zonal_config }}',
  '{{ traffic_routing_config }}',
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
INSERT INTO awscc.codedeploy.deployment_configs (
  ComputePlatform,
  DeploymentConfigName,
  MinimumHealthyHosts,
  ZonalConfig,
  TrafficRoutingConfig,
  region
)
SELECT
  '{{ compute_platform }}',
  '{{ deployment_config_name }}',
  '{{ minimum_healthy_hosts }}',
  '{{ zonal_config }}',
  '{{ traffic_routing_config }}',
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
  - name: deployment_config
    props:
      - name: compute_platform
        value: '{{ compute_platform }}'
      - name: deployment_config_name
        value: '{{ deployment_config_name }}'
      - name: minimum_healthy_hosts
        value:
          value: '{{ value }}'
          type: '{{ type }}'
      - name: zonal_config
        value:
          first_zone_monitor_duration_in_seconds: '{{ first_zone_monitor_duration_in_seconds }}'
          monitor_duration_in_seconds: '{{ monitor_duration_in_seconds }}'
          minimum_healthy_hosts_per_zone:
            value: '{{ value }}'
            type: '{{ type }}'
      - name: traffic_routing_config
        value:
          type: '{{ type }}'
          time_based_linear:
            linear_interval: '{{ linear_interval }}'
            linear_percentage: '{{ linear_percentage }}'
          time_based_canary:
            canary_percentage: '{{ canary_percentage }}'
            canary_interval: '{{ canary_interval }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.codedeploy.deployment_configs
WHERE
  Identifier = '{{ deployment_config_name }}' AND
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

To operate on the <code>deployment_configs</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Delete', value: 'delete', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
codedeploy:CreateDeploymentConfig
```

</TabItem>
<TabItem value="read">

```json
codedeploy:GetDeploymentConfig
```

</TabItem>
<TabItem value="delete">

```json
codedeploy:GetDeploymentConfig,
codedeploy:DeleteDeploymentConfig
```

</TabItem>
<TabItem value="list">

```json
codedeploy:ListDeploymentConfigs
```

</TabItem>
</Tabs>