---
title: firewall_policies
hide_title: false
hide_table_of_contents: false
keywords:
  - firewall_policies
  - networkfirewall
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the firewall_policies resource in the awscc networkfirewall service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>firewall_policy</code> resource or lists <code>firewall_policies</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>firewall_policies</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource type definition for AWS::NetworkFirewall::FirewallPolicy</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.networkfirewall.firewall_policies" /></td></tr>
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
    "name": "firewall_policy_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "firewall_policy_arn",
    "type": "string",
    "description": "A resource ARN."
  },
  {
    "name": "firewall_policy",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "stateless_default_actions",
        "type": "array",
        "description": ""
      },
      {
        "name": "stateless_fragment_default_actions",
        "type": "array",
        "description": ""
      },
      {
        "name": "stateless_custom_actions",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "action_name",
            "type": "string",
            "description": ""
          },
          {
            "name": "action_definition",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "publish_metric_action",
                "type": "object",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "stateless_rule_group_references",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "priority",
            "type": "integer",
            "description": ""
          }
        ]
      },
      {
        "name": "stateful_rule_group_references",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "priority",
            "type": "integer",
            "description": ""
          },
          {
            "name": "override",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "action",
                "type": "string",
                "description": ""
              }
            ]
          },
          {
            "name": "deep_threat_inspection",
            "type": "boolean",
            "description": ""
          }
        ]
      },
      {
        "name": "stateful_default_actions",
        "type": "array",
        "description": ""
      },
      {
        "name": "stateful_engine_options",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "rule_order",
            "type": "string",
            "description": ""
          },
          {
            "name": "stream_exception_policy",
            "type": "string",
            "description": ""
          },
          {
            "name": "flow_timeouts",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "tcp_idle_timeout_seconds",
                "type": "integer",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "policy_variables",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "rule_variables",
            "type": "object",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "firewall_policy_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "description",
    "type": "string",
    "description": ""
  },
  {
    "name": "tags",
    "type": "array",
    "description": "",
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
    "name": "firewall_policy_arn",
    "type": "string",
    "description": "A resource ARN."
  },
  {
    "name": "firewall_policy",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "stateless_default_actions",
        "type": "array",
        "description": ""
      },
      {
        "name": "stateless_fragment_default_actions",
        "type": "array",
        "description": ""
      },
      {
        "name": "stateless_custom_actions",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "action_name",
            "type": "string",
            "description": ""
          },
          {
            "name": "action_definition",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "publish_metric_action",
                "type": "object",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "stateless_rule_group_references",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "priority",
            "type": "integer",
            "description": ""
          }
        ]
      },
      {
        "name": "stateful_rule_group_references",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "priority",
            "type": "integer",
            "description": ""
          },
          {
            "name": "override",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "action",
                "type": "string",
                "description": ""
              }
            ]
          },
          {
            "name": "deep_threat_inspection",
            "type": "boolean",
            "description": ""
          }
        ]
      },
      {
        "name": "stateful_default_actions",
        "type": "array",
        "description": ""
      },
      {
        "name": "stateful_engine_options",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "rule_order",
            "type": "string",
            "description": ""
          },
          {
            "name": "stream_exception_policy",
            "type": "string",
            "description": ""
          },
          {
            "name": "flow_timeouts",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "tcp_idle_timeout_seconds",
                "type": "integer",
                "description": ""
              }
            ]
          }
        ]
      },
      {
        "name": "policy_variables",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "rule_variables",
            "type": "object",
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
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-networkfirewall-firewallpolicy.html"><code>AWS::NetworkFirewall::FirewallPolicy</code></a>.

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
    <td><code>firewall_policies</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="FirewallPolicyName, FirewallPolicy, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>firewall_policies</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>firewall_policies</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>firewall_policies_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>firewall_policies</code></td>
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

Gets all properties from an individual <code>firewall_policy</code>.
```sql
SELECT
  region,
  firewall_policy_name,
  firewall_policy_arn,
  firewall_policy,
  firewall_policy_id,
  description,
  tags
FROM awscc.networkfirewall.firewall_policies
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ firewall_policy_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>firewall_policies</code> in a region.
```sql
SELECT
  region,
  firewall_policy_arn
FROM awscc.networkfirewall.firewall_policies_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>firewall_policy</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.networkfirewall.firewall_policies (
  FirewallPolicyName,
  FirewallPolicy,
  region
)
SELECT
  '{{ firewall_policy_name }}',
  '{{ firewall_policy }}',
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
INSERT INTO awscc.networkfirewall.firewall_policies (
  FirewallPolicyName,
  FirewallPolicy,
  Description,
  Tags,
  region
)
SELECT
  '{{ firewall_policy_name }}',
  '{{ firewall_policy }}',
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
  - name: firewall_policy
    props:
      - name: firewall_policy_name
        value: '{{ firewall_policy_name }}'
      - name: firewall_policy
        value:
          stateless_default_actions:
            - '{{ stateless_default_actions[0] }}'
          stateless_fragment_default_actions:
            - '{{ stateless_fragment_default_actions[0] }}'
          stateless_custom_actions:
            - action_name: '{{ action_name }}'
              action_definition:
                publish_metric_action:
                  dimensions:
                    - value: '{{ value }}'
          stateless_rule_group_references:
            - resource_arn: '{{ resource_arn }}'
              priority: '{{ priority }}'
          stateful_rule_group_references:
            - resource_arn: null
              priority: null
              override:
                action: '{{ action }}'
              deep_threat_inspection: '{{ deep_threat_inspection }}'
          stateful_default_actions:
            - '{{ stateful_default_actions[0] }}'
          stateful_engine_options:
            rule_order: '{{ rule_order }}'
            stream_exception_policy: '{{ stream_exception_policy }}'
            flow_timeouts:
              tcp_idle_timeout_seconds: '{{ tcp_idle_timeout_seconds }}'
          policy_variables:
            rule_variables: {}
          tls_inspection_configuration_arn: null
      - name: description
        value: '{{ description }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>firewall_policy</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.networkfirewall.firewall_policies
SET PatchDocument = string('{{ {
    "FirewallPolicy": firewall_policy,
    "Description": description,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ firewall_policy_arn }}'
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
DELETE FROM awscc.networkfirewall.firewall_policies
WHERE
  Identifier = '{{ firewall_policy_arn }}' AND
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

To operate on the <code>firewall_policies</code> resource, the following permissions are required:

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
network-firewall:CreateFirewallPolicy,
network-firewall:DescribeFirewallPolicy,
network-firewall:ListTLSInspectionConfigurations,
network-firewall:TagResource,
network-firewall:ListRuleGroups
```

</TabItem>
<TabItem value="read">

```json
network-firewall:DescribeFirewallPolicy,
network-firewall:ListTagsForResources
```

</TabItem>
<TabItem value="update">

```json
network-firewall:UpdateFirewallPolicy,
network-firewall:DescribeFirewallPolicy,
network-firewall:TagResource,
network-firewall:UntagResource,
network-firewall:ListRuleGroups,
network-firewall:ListTLSInspectionConfigurations
```

</TabItem>
<TabItem value="delete">

```json
network-firewall:DeleteFirewallPolicy,
network-firewall:DescribeFirewallPolicy,
network-firewall:UntagResource
```

</TabItem>
<TabItem value="list">

```json
network-firewall:ListFirewallPolicies
```

</TabItem>
</Tabs>