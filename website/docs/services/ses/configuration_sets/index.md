---
title: configuration_sets
hide_title: false
hide_table_of_contents: false
keywords:
  - configuration_sets
  - ses
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the configuration_sets resource in the awscc ses service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>configuration_set</code> resource or lists <code>configuration_sets</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>configuration_sets</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource schema for AWS::SES::ConfigurationSet.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.ses.configuration_sets" /></td></tr>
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
    "name": "name",
    "type": "string",
    "description": "The name of the configuration set."
  },
  {
    "name": "tracking_options",
    "type": "object",
    "description": "An object that defines the open and click tracking options for emails that you send using the configuration set.",
    "children": [
      {
        "name": "custom_redirect_domain",
        "type": "string",
        "description": "The domain to use for tracking open and click events."
      },
      {
        "name": "https_policy",
        "type": "string",
        "description": "The https policy to use for tracking open and click events."
      }
    ]
  },
  {
    "name": "delivery_options",
    "type": "object",
    "description": "An object that defines the dedicated IP pool that is used to send emails that you send using the configuration set.",
    "children": [
      {
        "name": "tls_policy",
        "type": "string",
        "description": "Specifies whether messages that use the configuration set are required to use Transport Layer Security (TLS). If the value is Require , messages are only delivered if a TLS connection can be established. If the value is Optional , messages can be delivered in plain text if a TLS connection can't be established."
      },
      {
        "name": "sending_pool_name",
        "type": "string",
        "description": "The name of the dedicated IP pool to associate with the configuration set."
      },
      {
        "name": "max_delivery_seconds",
        "type": "number",
        "description": "Specifies the maximum time until which SES will retry sending emails"
      }
    ]
  },
  {
    "name": "reputation_options",
    "type": "object",
    "description": "An object that defines whether or not Amazon SES collects reputation metrics for the emails that you send that use the configuration set.",
    "children": [
      {
        "name": "reputation_metrics_enabled",
        "type": "boolean",
        "description": "If true , tracking of reputation metrics is enabled for the configuration set. If false , tracking of reputation metrics is disabled for the configuration set."
      }
    ]
  },
  {
    "name": "sending_options",
    "type": "object",
    "description": "An object that defines whether or not Amazon SES can send email that you send using the configuration set.",
    "children": [
      {
        "name": "sending_enabled",
        "type": "boolean",
        "description": ""
      }
    ]
  },
  {
    "name": "suppression_options",
    "type": "object",
    "description": "An object that contains information about the suppression list preferences for your account.",
    "children": [
      {
        "name": "suppressed_reasons",
        "type": "array",
        "description": "A list that contains the reasons that email addresses are automatically added to the suppression list for your account."
      }
    ]
  },
  {
    "name": "vdm_options",
    "type": "object",
    "description": "An object that contains Virtual Deliverability Manager (VDM) settings for this configuration set.",
    "children": [
      {
        "name": "dashboard_options",
        "type": "object",
        "description": "Preferences regarding the Dashboard feature.",
        "children": [
          {
            "name": "engagement_metrics",
            "type": "string",
            "description": "Whether emails sent with this configuration set have engagement tracking enabled."
          }
        ]
      },
      {
        "name": "guardian_options",
        "type": "object",
        "description": "Preferences regarding the Guardian feature.",
        "children": [
          {
            "name": "optimized_shared_delivery",
            "type": "string",
            "description": "Whether emails sent with this configuration set have optimized delivery algorithm enabled."
          }
        ]
      }
    ]
  },
  {
    "name": "tags",
    "type": "array",
    "description": "The tags (keys and values) associated with the contact list.",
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
    "name": "name",
    "type": "string",
    "description": "The name of the configuration set."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ses-configurationset.html"><code>AWS::SES::ConfigurationSet</code></a>.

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
    <td><code>configuration_sets</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>configuration_sets</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>configuration_sets</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>configuration_sets_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>configuration_sets</code></td>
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

Gets all properties from an individual <code>configuration_set</code>.
```sql
SELECT
  region,
  name,
  tracking_options,
  delivery_options,
  reputation_options,
  sending_options,
  suppression_options,
  vdm_options,
  tags
FROM awscc.ses.configuration_sets
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>configuration_sets</code> in a region.
```sql
SELECT
  region,
  name
FROM awscc.ses.configuration_sets_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>configuration_set</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.ses.configuration_sets (
  Name,
  TrackingOptions,
  DeliveryOptions,
  ReputationOptions,
  SendingOptions,
  SuppressionOptions,
  VdmOptions,
  Tags,
  region
)
SELECT
  '{{ name }}',
  '{{ tracking_options }}',
  '{{ delivery_options }}',
  '{{ reputation_options }}',
  '{{ sending_options }}',
  '{{ suppression_options }}',
  '{{ vdm_options }}',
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
<TabItem value="all">

```sql
/*+ create */
INSERT INTO awscc.ses.configuration_sets (
  Name,
  TrackingOptions,
  DeliveryOptions,
  ReputationOptions,
  SendingOptions,
  SuppressionOptions,
  VdmOptions,
  Tags,
  region
)
SELECT
  '{{ name }}',
  '{{ tracking_options }}',
  '{{ delivery_options }}',
  '{{ reputation_options }}',
  '{{ sending_options }}',
  '{{ suppression_options }}',
  '{{ vdm_options }}',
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
  - name: configuration_set
    props:
      - name: name
        value: '{{ name }}'
      - name: tracking_options
        value:
          custom_redirect_domain: '{{ custom_redirect_domain }}'
          https_policy: '{{ https_policy }}'
      - name: delivery_options
        value:
          tls_policy: '{{ tls_policy }}'
          sending_pool_name: '{{ sending_pool_name }}'
          max_delivery_seconds: null
      - name: reputation_options
        value:
          reputation_metrics_enabled: '{{ reputation_metrics_enabled }}'
      - name: sending_options
        value:
          sending_enabled: '{{ sending_enabled }}'
      - name: suppression_options
        value:
          suppressed_reasons:
            - '{{ suppressed_reasons[0] }}'
      - name: vdm_options
        value:
          dashboard_options:
            engagement_metrics: '{{ engagement_metrics }}'
          guardian_options:
            optimized_shared_delivery: '{{ optimized_shared_delivery }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>configuration_set</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.ses.configuration_sets
SET PatchDocument = string('{{ {
    "TrackingOptions": tracking_options,
    "DeliveryOptions": delivery_options,
    "ReputationOptions": reputation_options,
    "SendingOptions": sending_options,
    "SuppressionOptions": suppression_options,
    "VdmOptions": vdm_options,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ name }}'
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
DELETE FROM awscc.ses.configuration_sets
WHERE
  Identifier = '{{ name }}' AND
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

To operate on the <code>configuration_sets</code> resource, the following permissions are required:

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
ses:CreateConfigurationSet,
ses:UntagResource,
ses:TagResource,
ses:DescribeConfigurationSet,
ses:GetConfigurationSet
```

</TabItem>
<TabItem value="read">

```json
ses:GetConfigurationSet,
ses:DescribeConfigurationSet
```

</TabItem>
<TabItem value="update">

```json
ses:PutConfigurationSetTrackingOptions,
ses:PutConfigurationSetDeliveryOptions,
ses:PutConfigurationSetReputationOptions,
ses:PutConfigurationSetSendingOptions,
ses:PutConfigurationSetSuppressionOptions,
ses:PutConfigurationSetVdmOptions,
ses:DescribeConfigurationSet,
ses:UntagResource,
ses:TagResource
```

</TabItem>
<TabItem value="delete">

```json
ses:DeleteConfigurationSet
```

</TabItem>
<TabItem value="list">

```json
ses:ListConfigurationSets
```

</TabItem>
</Tabs>