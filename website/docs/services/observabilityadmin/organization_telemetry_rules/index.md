---
title: organization_telemetry_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - organization_telemetry_rules
  - observabilityadmin
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the organization_telemetry_rules resource in the awscc observabilityadmin service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>organization_telemetry_rule</code> resource or lists <code>organization_telemetry_rules</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>organization_telemetry_rules</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The AWS::ObservabilityAdmin::OrganizationTelemetryRule resource defines a CloudWatch Observability Admin Organization Telemetry Rule.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.observabilityadmin.organization_telemetry_rules" /></td></tr>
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
    "name": "rule_name",
    "type": "string",
    "description": "The name of the organization telemetry rule"
  },
  {
    "name": "rule",
    "type": "object",
    "description": "The telemetry rule",
    "children": [
      {
        "name": "resource_type",
        "type": "string",
        "description": "Resource Type associated with the Organization Telemetry Rule"
      },
      {
        "name": "telemetry_type",
        "type": "string",
        "description": "Telemetry Type associated with the Organization Telemetry Rule"
      },
      {
        "name": "destination_configuration",
        "type": "object",
        "description": "The destination configuration for telemetry data",
        "children": [
          {
            "name": "destination_type",
            "type": "string",
            "description": "Type of telemetry destination"
          },
          {
            "name": "destination_pattern",
            "type": "string",
            "description": "Pattern for telemetry data destination"
          },
          {
            "name": "retention_in_days",
            "type": "integer",
            "description": "Number of days to retain the telemetry data in the specified destination"
          },
          {
            "name": "vpc_flow_log_parameters",
            "type": "object",
            "description": "Telemetry parameters for VPC Flow logs",
            "children": [
              {
                "name": "log_format",
                "type": "string",
                "description": "The fields to include in the flow log record. If you omit this parameter, the flow log is created using the default format."
              },
              {
                "name": "traffic_type",
                "type": "string",
                "description": "The type of traffic captured for the flow log. Default is ALL"
              },
              {
                "name": "max_aggregation_interval",
                "type": "integer",
                "description": "The maximum interval of time, in seconds, during which a flow of packets is captured and aggregated into a flow log record. Default is 600s."
              }
            ]
          }
        ]
      },
      {
        "name": "scope",
        "type": "string",
        "description": "Selection Criteria on scope level for rule application"
      },
      {
        "name": "selection_criteria",
        "type": "string",
        "description": "Selection Criteria on resource level for rule application"
      }
    ]
  },
  {
    "name": "rule_arn",
    "type": "string",
    "description": "The arn of the organization telemetry rule"
  },
  {
    "name": "tags",
    "type": "array",
    "description": "An array of key-value pairs to apply to this resource",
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
    "name": "rule",
    "type": "object",
    "description": "The telemetry rule",
    "children": [
      {
        "name": "resource_type",
        "type": "string",
        "description": "Resource Type associated with the Organization Telemetry Rule"
      },
      {
        "name": "telemetry_type",
        "type": "string",
        "description": "Telemetry Type associated with the Organization Telemetry Rule"
      },
      {
        "name": "destination_configuration",
        "type": "object",
        "description": "The destination configuration for telemetry data",
        "children": [
          {
            "name": "destination_type",
            "type": "string",
            "description": "Type of telemetry destination"
          },
          {
            "name": "destination_pattern",
            "type": "string",
            "description": "Pattern for telemetry data destination"
          },
          {
            "name": "retention_in_days",
            "type": "integer",
            "description": "Number of days to retain the telemetry data in the specified destination"
          },
          {
            "name": "vpc_flow_log_parameters",
            "type": "object",
            "description": "Telemetry parameters for VPC Flow logs",
            "children": [
              {
                "name": "log_format",
                "type": "string",
                "description": "The fields to include in the flow log record. If you omit this parameter, the flow log is created using the default format."
              },
              {
                "name": "traffic_type",
                "type": "string",
                "description": "The type of traffic captured for the flow log. Default is ALL"
              },
              {
                "name": "max_aggregation_interval",
                "type": "integer",
                "description": "The maximum interval of time, in seconds, during which a flow of packets is captured and aggregated into a flow log record. Default is 600s."
              }
            ]
          }
        ]
      },
      {
        "name": "scope",
        "type": "string",
        "description": "Selection Criteria on scope level for rule application"
      },
      {
        "name": "selection_criteria",
        "type": "string",
        "description": "Selection Criteria on resource level for rule application"
      }
    ]
  },
  {
    "name": "rule_arn",
    "type": "string",
    "description": "The arn of the organization telemetry rule"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-observabilityadmin-organizationtelemetryrule.html"><code>AWS::ObservabilityAdmin::OrganizationTelemetryRule</code></a>.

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
    <td><code>organization_telemetry_rules</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="RuleName, Rule, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>organization_telemetry_rules</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>organization_telemetry_rules</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>organization_telemetry_rules_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>organization_telemetry_rules</code></td>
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

Gets all properties from an individual <code>organization_telemetry_rule</code>.
```sql
SELECT
  region,
  rule_name,
  rule,
  rule_arn,
  tags
FROM awscc.observabilityadmin.organization_telemetry_rules
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ rule_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>organization_telemetry_rules</code> in a region.
```sql
SELECT
  region,
  rule_arn
FROM awscc.observabilityadmin.organization_telemetry_rules_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>organization_telemetry_rule</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.observabilityadmin.organization_telemetry_rules (
  RuleName,
  Rule,
  region
)
SELECT
  '{{ rule_name }}',
  '{{ rule }}',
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
INSERT INTO awscc.observabilityadmin.organization_telemetry_rules (
  RuleName,
  Rule,
  Tags,
  region
)
SELECT
  '{{ rule_name }}',
  '{{ rule }}',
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
  - name: organization_telemetry_rule
    props:
      - name: rule_name
        value: '{{ rule_name }}'
      - name: rule
        value:
          resource_type: '{{ resource_type }}'
          telemetry_type: '{{ telemetry_type }}'
          destination_configuration:
            destination_type: '{{ destination_type }}'
            destination_pattern: '{{ destination_pattern }}'
            retention_in_days: '{{ retention_in_days }}'
            vpc_flow_log_parameters:
              log_format: '{{ log_format }}'
              traffic_type: '{{ traffic_type }}'
              max_aggregation_interval: '{{ max_aggregation_interval }}'
          scope: '{{ scope }}'
          selection_criteria: '{{ selection_criteria }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>organization_telemetry_rule</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.observabilityadmin.organization_telemetry_rules
SET PatchDocument = string('{{ {
    "Rule": rule,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ rule_arn }}'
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
DELETE FROM awscc.observabilityadmin.organization_telemetry_rules
WHERE
  Identifier = '{{ rule_arn }}' AND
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

To operate on the <code>organization_telemetry_rules</code> resource, the following permissions are required:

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
observabilityadmin:CreateTelemetryRuleForOrganization,
observabilityadmin:GetTelemetryRuleForOrganization,
observabilityadmin:TagResource,
observabilityadmin:ListTagsForResource,
observabilityadmin:GetTelemetryEvaluationStatusForOrganization,
organizations:ListDelegatedAdministrators,
iam:CreateServiceLinkedRole
```

</TabItem>
<TabItem value="read">

```json
observabilityadmin:GetTelemetryRuleForOrganization,
observabilityadmin:ListTagsForResource,
observabilityadmin:GetTelemetryEvaluationStatusForOrganization,
organizations:ListDelegatedAdministrators
```

</TabItem>
<TabItem value="update">

```json
observabilityadmin:UpdateTelemetryRuleForOrganization,
observabilityadmin:GetTelemetryRuleForOrganization,
observabilityadmin:TagResource,
observabilityadmin:UntagResource,
observabilityadmin:ListTagsForResource,
observabilityadmin:GetTelemetryEvaluationStatusForOrganization,
organizations:ListDelegatedAdministrators
```

</TabItem>
<TabItem value="delete">

```json
observabilityadmin:DeleteTelemetryRuleForOrganization,
observabilityadmin:GetTelemetryEvaluationStatusForOrganization,
organizations:ListDelegatedAdministrators
```

</TabItem>
<TabItem value="list">

```json
observabilityadmin:ListTelemetryRulesForOrganization,
observabilityadmin:GetTelemetryEvaluationStatusForOrganization,
organizations:ListDelegatedAdministrators
```

</TabItem>
</Tabs>