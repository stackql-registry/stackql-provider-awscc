---
title: load_balancers
hide_title: false
hide_table_of_contents: false
keywords:
  - load_balancers
  - lightsail
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the load_balancers resource in the awscc lightsail service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>load_balancer</code> resource or lists <code>load_balancers</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>load_balancers</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Lightsail::LoadBalancer</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.lightsail.load_balancers" /></td></tr>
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
    "name": "load_balancer_name",
    "type": "string",
    "description": "The name of your load balancer."
  },
  {
    "name": "load_balancer_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "instance_port",
    "type": "integer",
    "description": "The instance port where you're creating your load balancer."
  },
  {
    "name": "ip_address_type",
    "type": "string",
    "description": "The IP address type for the load balancer. The possible values are ipv4 for IPv4 only, and dualstack for IPv4 and IPv6. The default value is dualstack."
  },
  {
    "name": "attached_instances",
    "type": "array",
    "description": "The names of the instances attached to the load balancer."
  },
  {
    "name": "health_check_path",
    "type": "string",
    "description": "The path you provided to perform the load balancer health check. If you didn't specify a health check path, Lightsail uses the root path of your website (e.g., \"/\")."
  },
  {
    "name": "session_stickiness_enabled",
    "type": "boolean",
    "description": "Configuration option to enable session stickiness."
  },
  {
    "name": "session_stickiness_lb_cookie_duration_seconds",
    "type": "string",
    "description": "Configuration option to adjust session stickiness cookie duration parameter."
  },
  {
    "name": "tls_policy_name",
    "type": "string",
    "description": "The name of the TLS policy to apply to the load balancer."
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
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
<TabItem value="list">

<SchemaTable fields={[
  {
    "name": "load_balancer_name",
    "type": "string",
    "description": "The name of your load balancer."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-lightsail-loadbalancer.html"><code>AWS::Lightsail::LoadBalancer</code></a>.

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
    <td><code>load_balancers</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="LoadBalancerName, InstancePort, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>load_balancers</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>load_balancers</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>load_balancers_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>load_balancers</code></td>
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

Gets all properties from an individual <code>load_balancer</code>.
```sql
SELECT
  region,
  load_balancer_name,
  load_balancer_arn,
  instance_port,
  ip_address_type,
  attached_instances,
  health_check_path,
  session_stickiness_enabled,
  session_stickiness_lb_cookie_duration_seconds,
  tls_policy_name,
  tags
FROM awscc.lightsail.load_balancers
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ load_balancer_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>load_balancers</code> in a region.
```sql
SELECT
  region,
  load_balancer_name
FROM awscc.lightsail.load_balancers_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>load_balancer</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.lightsail.load_balancers (
  LoadBalancerName,
  InstancePort,
  region
)
SELECT
  '{{ load_balancer_name }}',
  '{{ instance_port }}',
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
INSERT INTO awscc.lightsail.load_balancers (
  LoadBalancerName,
  InstancePort,
  IpAddressType,
  AttachedInstances,
  HealthCheckPath,
  SessionStickinessEnabled,
  SessionStickinessLBCookieDurationSeconds,
  TlsPolicyName,
  Tags,
  region
)
SELECT
  '{{ load_balancer_name }}',
  '{{ instance_port }}',
  '{{ ip_address_type }}',
  '{{ attached_instances }}',
  '{{ health_check_path }}',
  '{{ session_stickiness_enabled }}',
  '{{ session_stickiness_lb_cookie_duration_seconds }}',
  '{{ tls_policy_name }}',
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
  - name: load_balancer
    props:
      - name: load_balancer_name
        value: '{{ load_balancer_name }}'
      - name: instance_port
        value: '{{ instance_port }}'
      - name: ip_address_type
        value: '{{ ip_address_type }}'
      - name: attached_instances
        value:
          - '{{ attached_instances[0] }}'
      - name: health_check_path
        value: '{{ health_check_path }}'
      - name: session_stickiness_enabled
        value: '{{ session_stickiness_enabled }}'
      - name: session_stickiness_lb_cookie_duration_seconds
        value: '{{ session_stickiness_lb_cookie_duration_seconds }}'
      - name: tls_policy_name
        value: '{{ tls_policy_name }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>load_balancer</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.lightsail.load_balancers
SET PatchDocument = string('{{ {
    "AttachedInstances": attached_instances,
    "HealthCheckPath": health_check_path,
    "SessionStickinessEnabled": session_stickiness_enabled,
    "SessionStickinessLBCookieDurationSeconds": session_stickiness_lb_cookie_duration_seconds,
    "TlsPolicyName": tls_policy_name,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ load_balancer_name }}'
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
DELETE FROM awscc.lightsail.load_balancers
WHERE
  Identifier = '{{ load_balancer_name }}' AND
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

To operate on the <code>load_balancers</code> resource, the following permissions are required:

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
lightsail:CreateLoadBalancer,
lightsail:GetLoadBalancer,
lightsail:GetLoadBalancers,
lightsail:GetInstance,
lightsail:AttachInstancesToLoadBalancer,
lightsail:DetachInstancesFromLoadBalancer,
lightsail:UpdateLoadBalancerAttribute,
lightsail:TagResource,
lightsail:UntagResource
```

</TabItem>
<TabItem value="read">

```json
lightsail:GetLoadBalancer,
lightsail:GetLoadBalancers
```

</TabItem>
<TabItem value="update">

```json
lightsail:GetLoadBalancer,
lightsail:GetLoadBalancers,
lightsail:GetInstance,
lightsail:AttachInstancesToLoadBalancer,
lightsail:DetachInstancesFromLoadBalancer,
lightsail:UpdateLoadBalancerAttribute,
lightsail:TagResource,
lightsail:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
lightsail:DeleteLoadBalancer,
lightsail:GetLoadBalancer,
lightsail:GetLoadBalancers
```

</TabItem>
<TabItem value="list">

```json
lightsail:GetLoadBalancers
```

</TabItem>
</Tabs>