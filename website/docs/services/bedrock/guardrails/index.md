---
title: guardrails
hide_title: false
hide_table_of_contents: false
keywords:
  - guardrails
  - bedrock
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the guardrails resource in the awscc bedrock service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>guardrail</code> resource or lists <code>guardrails</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>guardrails</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::Bedrock::Guardrail Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.bedrock.guardrails" /></td></tr>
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
    "name": "blocked_input_messaging",
    "type": "string",
    "description": "Messaging for when violations are detected in text"
  },
  {
    "name": "blocked_outputs_messaging",
    "type": "string",
    "description": "Messaging for when violations are detected in text"
  },
  {
    "name": "content_policy_config",
    "type": "object",
    "description": "Content policy config for a guardrail.",
    "children": [
      {
        "name": "filters_config",
        "type": "array",
        "description": "List of content filter configs in content policy.",
        "children": [
          {
            "name": "type",
            "type": "string",
            "description": "Type of filter in content policy"
          },
          {
            "name": "input_strength",
            "type": "string",
            "description": "Strength for filters"
          },
          {
            "name": "input_modalities",
            "type": "array",
            "description": "List of modalities"
          },
          {
            "name": "output_modalities",
            "type": "array",
            "description": "List of modalities"
          },
          {
            "name": "input_action",
            "type": "string",
            "description": ""
          },
          {
            "name": "input_enabled",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "output_enabled",
            "type": "boolean",
            "description": ""
          }
        ]
      },
      {
        "name": "content_filters_tier_config",
        "type": "object",
        "description": "Guardrail tier config for content policy",
        "children": [
          {
            "name": "tier_name",
            "type": "string",
            "description": "Tier name for tier configuration in content filters policy"
          }
        ]
      }
    ]
  },
  {
    "name": "contextual_grounding_policy_config",
    "type": "object",
    "description": "Contextual grounding policy config for a guardrail.",
    "children": [
      {
        "name": "filters_config",
        "type": "array",
        "description": "List of contextual grounding filter configs.",
        "children": [
          {
            "name": "type",
            "type": "string",
            "description": "Type of contextual grounding filter"
          },
          {
            "name": "threshold",
            "type": "number",
            "description": "The threshold for this filter."
          },
          {
            "name": "action",
            "type": "string",
            "description": ""
          },
          {
            "name": "enabled",
            "type": "boolean",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "created_at",
    "type": "string",
    "description": "Time Stamp"
  },
  {
    "name": "cross_region_config",
    "type": "object",
    "description": "The system-defined guardrail profile that you’re using with your guardrail",
    "children": [
      {
        "name": "guardrail_profile_arn",
        "type": "string",
        "description": "The Amazon Resource Name (ARN) of the guardrail profile"
      }
    ]
  },
  {
    "name": "description",
    "type": "string",
    "description": "Description of the guardrail or its version"
  },
  {
    "name": "failure_recommendations",
    "type": "array",
    "description": "List of failure recommendations"
  },
  {
    "name": "guardrail_arn",
    "type": "string",
    "description": "Arn representation for the guardrail"
  },
  {
    "name": "guardrail_id",
    "type": "string",
    "description": "Unique id for the guardrail"
  },
  {
    "name": "kms_key_arn",
    "type": "string",
    "description": "The KMS key with which the guardrail was encrypted at rest"
  },
  {
    "name": "name",
    "type": "string",
    "description": "Name of the guardrail"
  },
  {
    "name": "sensitive_information_policy_config",
    "type": "object",
    "description": "Sensitive information policy config for a guardrail.",
    "children": [
      {
        "name": "pii_entities_config",
        "type": "array",
        "description": "List of entities.",
        "children": [
          {
            "name": "type",
            "type": "string",
            "description": "The currently supported PII entities"
          },
          {
            "name": "action",
            "type": "string",
            "description": "Options for sensitive information action."
          },
          {
            "name": "input_enabled",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "output_enabled",
            "type": "boolean",
            "description": ""
          }
        ]
      },
      {
        "name": "regexes_config",
        "type": "array",
        "description": "List of regex.",
        "children": [
          {
            "name": "name",
            "type": "string",
            "description": "The regex name."
          },
          {
            "name": "description",
            "type": "string",
            "description": "The regex description."
          },
          {
            "name": "pattern",
            "type": "string",
            "description": "The regex pattern."
          },
          {
            "name": "action",
            "type": "string",
            "description": "Options for sensitive information action."
          },
          {
            "name": "input_enabled",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "output_enabled",
            "type": "boolean",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "status",
    "type": "string",
    "description": "Status of the guardrail"
  },
  {
    "name": "status_reasons",
    "type": "array",
    "description": "List of status reasons"
  },
  {
    "name": "tags",
    "type": "array",
    "description": "List of Tags",
    "children": [
      {
        "name": "key",
        "type": "string",
        "description": "Tag Key"
      },
      {
        "name": "value",
        "type": "string",
        "description": "Tag Value"
      }
    ]
  },
  {
    "name": "topic_policy_config",
    "type": "object",
    "description": "Topic policy config for a guardrail.",
    "children": [
      {
        "name": "topics_config",
        "type": "array",
        "description": "List of topic configs in topic policy.",
        "children": [
          {
            "name": "name",
            "type": "string",
            "description": "Name of topic in topic policy"
          },
          {
            "name": "definition",
            "type": "string",
            "description": "Definition of topic in topic policy"
          },
          {
            "name": "examples",
            "type": "array",
            "description": "List of text examples"
          },
          {
            "name": "type",
            "type": "string",
            "description": "Type of topic in a policy"
          },
          {
            "name": "input_action",
            "type": "string",
            "description": ""
          },
          {
            "name": "input_enabled",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "output_enabled",
            "type": "boolean",
            "description": ""
          }
        ]
      },
      {
        "name": "topics_tier_config",
        "type": "object",
        "description": "Guardrail tier config for topic policy",
        "children": [
          {
            "name": "tier_name",
            "type": "string",
            "description": "Tier name for tier configuration in topic policy"
          }
        ]
      }
    ]
  },
  {
    "name": "updated_at",
    "type": "string",
    "description": "Time Stamp"
  },
  {
    "name": "version",
    "type": "string",
    "description": "Guardrail version"
  },
  {
    "name": "word_policy_config",
    "type": "object",
    "description": "Word policy config for a guardrail.",
    "children": [
      {
        "name": "words_config",
        "type": "array",
        "description": "List of custom word configs.",
        "children": [
          {
            "name": "text",
            "type": "string",
            "description": "The custom word text."
          },
          {
            "name": "input_action",
            "type": "string",
            "description": ""
          },
          {
            "name": "input_enabled",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "output_enabled",
            "type": "boolean",
            "description": ""
          }
        ]
      },
      {
        "name": "managed_word_lists_config",
        "type": "array",
        "description": "A config for the list of managed words.",
        "children": [
          {
            "name": "type",
            "type": "string",
            "description": "Options for managed words."
          },
          {
            "name": "input_action",
            "type": "string",
            "description": ""
          },
          {
            "name": "input_enabled",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "output_enabled",
            "type": "boolean",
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
    "name": "guardrail_arn",
    "type": "string",
    "description": "Arn representation for the guardrail"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-bedrock-guardrail.html"><code>AWS::Bedrock::Guardrail</code></a>.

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
    <td><code>guardrails</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, BlockedInputMessaging, BlockedOutputsMessaging, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>guardrails</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>guardrails</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>guardrails_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>guardrails</code></td>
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

Gets all properties from an individual <code>guardrail</code>.
```sql
SELECT
  region,
  blocked_input_messaging,
  blocked_outputs_messaging,
  content_policy_config,
  contextual_grounding_policy_config,
  created_at,
  cross_region_config,
  description,
  failure_recommendations,
  guardrail_arn,
  guardrail_id,
  kms_key_arn,
  name,
  sensitive_information_policy_config,
  status,
  status_reasons,
  tags,
  topic_policy_config,
  updated_at,
  version,
  word_policy_config
FROM awscc.bedrock.guardrails
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ guardrail_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>guardrails</code> in a region.
```sql
SELECT
  region,
  guardrail_arn
FROM awscc.bedrock.guardrails_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>guardrail</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.bedrock.guardrails (
  BlockedInputMessaging,
  BlockedOutputsMessaging,
  Name,
  region
)
SELECT
  '{{ blocked_input_messaging }}',
  '{{ blocked_outputs_messaging }}',
  '{{ name }}',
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
INSERT INTO awscc.bedrock.guardrails (
  BlockedInputMessaging,
  BlockedOutputsMessaging,
  ContentPolicyConfig,
  ContextualGroundingPolicyConfig,
  CrossRegionConfig,
  Description,
  KmsKeyArn,
  Name,
  SensitiveInformationPolicyConfig,
  Tags,
  TopicPolicyConfig,
  WordPolicyConfig,
  region
)
SELECT
  '{{ blocked_input_messaging }}',
  '{{ blocked_outputs_messaging }}',
  '{{ content_policy_config }}',
  '{{ contextual_grounding_policy_config }}',
  '{{ cross_region_config }}',
  '{{ description }}',
  '{{ kms_key_arn }}',
  '{{ name }}',
  '{{ sensitive_information_policy_config }}',
  '{{ tags }}',
  '{{ topic_policy_config }}',
  '{{ word_policy_config }}',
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
  - name: guardrail
    props:
      - name: blocked_input_messaging
        value: '{{ blocked_input_messaging }}'
      - name: blocked_outputs_messaging
        value: '{{ blocked_outputs_messaging }}'
      - name: content_policy_config
        value:
          filters_config:
            - type: '{{ type }}'
              input_strength: '{{ input_strength }}'
              output_strength: null
              input_modalities:
                - '{{ input_modalities[0] }}'
              output_modalities:
                - null
              input_action: '{{ input_action }}'
              output_action: null
              input_enabled: '{{ input_enabled }}'
              output_enabled: '{{ output_enabled }}'
          content_filters_tier_config:
            tier_name: '{{ tier_name }}'
      - name: contextual_grounding_policy_config
        value:
          filters_config:
            - type: '{{ type }}'
              threshold: null
              action: '{{ action }}'
              enabled: '{{ enabled }}'
      - name: cross_region_config
        value:
          guardrail_profile_arn: '{{ guardrail_profile_arn }}'
      - name: description
        value: '{{ description }}'
      - name: kms_key_arn
        value: '{{ kms_key_arn }}'
      - name: name
        value: '{{ name }}'
      - name: sensitive_information_policy_config
        value:
          pii_entities_config:
            - type: '{{ type }}'
              action: '{{ action }}'
              input_action: null
              output_action: null
              input_enabled: '{{ input_enabled }}'
              output_enabled: '{{ output_enabled }}'
          regexes_config:
            - name: '{{ name }}'
              description: '{{ description }}'
              pattern: '{{ pattern }}'
              action: null
              input_action: null
              output_action: null
              input_enabled: '{{ input_enabled }}'
              output_enabled: '{{ output_enabled }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: topic_policy_config
        value:
          topics_config:
            - name: '{{ name }}'
              definition: '{{ definition }}'
              examples:
                - '{{ examples[0] }}'
              type: '{{ type }}'
              input_action: '{{ input_action }}'
              output_action: null
              input_enabled: '{{ input_enabled }}'
              output_enabled: '{{ output_enabled }}'
          topics_tier_config:
            tier_name: '{{ tier_name }}'
      - name: word_policy_config
        value:
          words_config:
            - text: '{{ text }}'
              input_action: '{{ input_action }}'
              output_action: null
              input_enabled: '{{ input_enabled }}'
              output_enabled: '{{ output_enabled }}'
          managed_word_lists_config:
            - type: '{{ type }}'
              input_action: null
              output_action: null
              input_enabled: '{{ input_enabled }}'
              output_enabled: '{{ output_enabled }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>guardrail</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.bedrock.guardrails
SET PatchDocument = string('{{ {
    "BlockedInputMessaging": blocked_input_messaging,
    "BlockedOutputsMessaging": blocked_outputs_messaging,
    "ContentPolicyConfig": content_policy_config,
    "ContextualGroundingPolicyConfig": contextual_grounding_policy_config,
    "CrossRegionConfig": cross_region_config,
    "Description": description,
    "KmsKeyArn": kms_key_arn,
    "Name": name,
    "SensitiveInformationPolicyConfig": sensitive_information_policy_config,
    "Tags": tags,
    "TopicPolicyConfig": topic_policy_config,
    "WordPolicyConfig": word_policy_config
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ guardrail_arn }}'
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
DELETE FROM awscc.bedrock.guardrails
WHERE
  Identifier = '{{ guardrail_arn }}' AND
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

To operate on the <code>guardrails</code> resource, the following permissions are required:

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
bedrock:CreateGuardrail,
bedrock:GetGuardrail,
kms:DescribeKey,
kms:CreateGrant,
kms:GenerateDataKey,
kms:Decrypt,
bedrock:TagResource,
bedrock:ListTagsForResource
```

</TabItem>
<TabItem value="read">

```json
bedrock:GetGuardrail,
kms:Decrypt,
bedrock:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
bedrock:UpdateGuardrail,
bedrock:GetGuardrail,
bedrock:ListTagsForResource,
bedrock:TagResource,
bedrock:UntagResource,
kms:DescribeKey,
kms:CreateGrant,
kms:GenerateDataKey,
kms:Decrypt
```

</TabItem>
<TabItem value="delete">

```json
bedrock:DeleteGuardrail,
bedrock:GetGuardrail,
kms:Decrypt,
kms:RetireGrant
```

</TabItem>
<TabItem value="list">

```json
bedrock:ListGuardrails
```

</TabItem>
</Tabs>