---
title: detectors
hide_title: false
hide_table_of_contents: false
keywords:
  - detectors
  - frauddetector
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the detectors resource in the awscc frauddetector service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>detector</code> resource or lists <code>detectors</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>detectors</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>A resource schema for a Detector in Amazon Fraud Detector.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.frauddetector.detectors" /></td></tr>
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
    "name": "detector_id",
    "type": "string",
    "description": "The ID of the detector"
  },
  {
    "name": "detector_version_status",
    "type": "string",
    "description": "The desired detector version status for the detector"
  },
  {
    "name": "detector_version_id",
    "type": "string",
    "description": "The active version ID of the detector"
  },
  {
    "name": "rule_execution_mode",
    "type": "string",
    "description": ""
  },
  {
    "name": "tags",
    "type": "array",
    "description": "Tags associated with this detector.",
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
    "name": "description",
    "type": "string",
    "description": "The description of the detector."
  },
  {
    "name": "rules",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "rule_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "rule_version",
        "type": "string",
        "description": ""
      },
      {
        "name": "detector_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "expression",
        "type": "string",
        "description": ""
      },
      {
        "name": "language",
        "type": "string",
        "description": ""
      },
      {
        "name": "outcomes",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "arn",
            "type": "string",
            "description": ""
          },
          {
            "name": "inline",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "name",
            "type": "string",
            "description": ""
          },
          {
            "name": "description",
            "type": "string",
            "description": "The description."
          },
          {
            "name": "tags",
            "type": "array",
            "description": "Tags associated with this outcome."
          },
          {
            "name": "created_time",
            "type": "string",
            "description": "The time when the outcome was created."
          },
          {
            "name": "last_updated_time",
            "type": "string",
            "description": "The time when the outcome was last updated."
          }
        ]
      },
      {
        "name": "arn",
        "type": "string",
        "description": ""
      },
      {
        "name": "description",
        "type": "string",
        "description": "The description."
      },
      {
        "name": "tags",
        "type": "array",
        "description": "Tags associated with this event type."
      },
      {
        "name": "created_time",
        "type": "string",
        "description": "The time when the event type was created."
      },
      {
        "name": "last_updated_time",
        "type": "string",
        "description": "The time when the event type was last updated."
      }
    ]
  },
  {
    "name": "event_type",
    "type": "object",
    "description": "The event type to associate this detector with.",
    "children": [
      {
        "name": "name",
        "type": "string",
        "description": "The name for the event type"
      },
      {
        "name": "inline",
        "type": "boolean",
        "description": ""
      },
      {
        "name": "tags",
        "type": "array",
        "description": "Tags associated with this event type."
      },
      {
        "name": "description",
        "type": "string",
        "description": "The description of the event type."
      },
      {
        "name": "event_variables",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "arn",
            "type": "string",
            "description": ""
          },
          {
            "name": "inline",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "name",
            "type": "string",
            "description": ""
          },
          {
            "name": "data_source",
            "type": "string",
            "description": ""
          },
          {
            "name": "data_type",
            "type": "string",
            "description": ""
          },
          {
            "name": "default_value",
            "type": "string",
            "description": ""
          },
          {
            "name": "variable_type",
            "type": "string",
            "description": ""
          },
          {
            "name": "description",
            "type": "string",
            "description": "The description."
          },
          {
            "name": "tags",
            "type": "array",
            "description": "Tags associated with this event variable."
          },
          {
            "name": "created_time",
            "type": "string",
            "description": "The time when the event variable was created."
          },
          {
            "name": "last_updated_time",
            "type": "string",
            "description": "The time when the event variable was last updated."
          }
        ]
      },
      {
        "name": "labels",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "arn",
            "type": "string",
            "description": ""
          },
          {
            "name": "inline",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "name",
            "type": "string",
            "description": ""
          },
          {
            "name": "description",
            "type": "string",
            "description": "The description."
          },
          {
            "name": "tags",
            "type": "array",
            "description": "Tags associated with this label."
          },
          {
            "name": "created_time",
            "type": "string",
            "description": "The time when the label was created."
          },
          {
            "name": "last_updated_time",
            "type": "string",
            "description": "The time when the label was last updated."
          }
        ]
      },
      {
        "name": "entity_types",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "arn",
            "type": "string",
            "description": ""
          },
          {
            "name": "inline",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "name",
            "type": "string",
            "description": ""
          },
          {
            "name": "description",
            "type": "string",
            "description": "The description."
          },
          {
            "name": "tags",
            "type": "array",
            "description": "Tags associated with this entity type."
          },
          {
            "name": "created_time",
            "type": "string",
            "description": "The time when the entity type was created."
          },
          {
            "name": "last_updated_time",
            "type": "string",
            "description": "The time when the entity type was last updated."
          }
        ]
      },
      {
        "name": "arn",
        "type": "string",
        "description": "The ARN of the event type."
      },
      {
        "name": "created_time",
        "type": "string",
        "description": "The time when the event type was created."
      },
      {
        "name": "last_updated_time",
        "type": "string",
        "description": "The time when the event type was last updated."
      }
    ]
  },
  {
    "name": "arn",
    "type": "string",
    "description": "The ARN of the detector."
  },
  {
    "name": "created_time",
    "type": "string",
    "description": "The time when the detector was created."
  },
  {
    "name": "last_updated_time",
    "type": "string",
    "description": "The time when the detector was last updated."
  },
  {
    "name": "associated_models",
    "type": "array",
    "description": "The models to associate with this detector.",
    "children": [
      {
        "name": "arn",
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
    "name": "arn",
    "type": "string",
    "description": "The ARN of the detector."
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-frauddetector-detector.html"><code>AWS::FraudDetector::Detector</code></a>.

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
    <td><code>detectors</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="DetectorId, EventType, Rules, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>detectors</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>detectors</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>detectors_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>detectors</code></td>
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

Gets all properties from an individual <code>detector</code>.
```sql
SELECT
  region,
  detector_id,
  detector_version_status,
  detector_version_id,
  rule_execution_mode,
  tags,
  description,
  rules,
  event_type,
  arn,
  created_time,
  last_updated_time,
  associated_models
FROM awscc.frauddetector.detectors
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>detectors</code> in a region.
```sql
SELECT
  region,
  arn
FROM awscc.frauddetector.detectors_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>detector</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.frauddetector.detectors (
  DetectorId,
  Rules,
  EventType,
  region
)
SELECT
  '{{ detector_id }}',
  '{{ rules }}',
  '{{ event_type }}',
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
INSERT INTO awscc.frauddetector.detectors (
  DetectorId,
  DetectorVersionStatus,
  RuleExecutionMode,
  Tags,
  Description,
  Rules,
  EventType,
  AssociatedModels,
  region
)
SELECT
  '{{ detector_id }}',
  '{{ detector_version_status }}',
  '{{ rule_execution_mode }}',
  '{{ tags }}',
  '{{ description }}',
  '{{ rules }}',
  '{{ event_type }}',
  '{{ associated_models }}',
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
  - name: detector
    props:
      - name: detector_id
        value: '{{ detector_id }}'
      - name: detector_version_status
        value: '{{ detector_version_status }}'
      - name: rule_execution_mode
        value: '{{ rule_execution_mode }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: description
        value: '{{ description }}'
      - name: rules
        value:
          - rule_id: '{{ rule_id }}'
            rule_version: '{{ rule_version }}'
            detector_id: '{{ detector_id }}'
            expression: '{{ expression }}'
            language: '{{ language }}'
            outcomes:
              - arn: '{{ arn }}'
                inline: '{{ inline }}'
                name: '{{ name }}'
                description: '{{ description }}'
                tags:
                  - null
                created_time: '{{ created_time }}'
                last_updated_time: '{{ last_updated_time }}'
            arn: '{{ arn }}'
            description: '{{ description }}'
            tags:
              - null
            created_time: '{{ created_time }}'
            last_updated_time: '{{ last_updated_time }}'
      - name: event_type
        value:
          name: '{{ name }}'
          inline: '{{ inline }}'
          tags:
            - null
          description: '{{ description }}'
          event_variables:
            - arn: '{{ arn }}'
              inline: '{{ inline }}'
              name: '{{ name }}'
              data_source: '{{ data_source }}'
              data_type: '{{ data_type }}'
              default_value: '{{ default_value }}'
              variable_type: '{{ variable_type }}'
              description: '{{ description }}'
              tags:
                - null
              created_time: '{{ created_time }}'
              last_updated_time: '{{ last_updated_time }}'
          labels:
            - arn: '{{ arn }}'
              inline: '{{ inline }}'
              name: '{{ name }}'
              description: '{{ description }}'
              tags:
                - null
              created_time: '{{ created_time }}'
              last_updated_time: '{{ last_updated_time }}'
          entity_types:
            - arn: '{{ arn }}'
              inline: '{{ inline }}'
              name: '{{ name }}'
              description: '{{ description }}'
              tags:
                - null
              created_time: '{{ created_time }}'
              last_updated_time: '{{ last_updated_time }}'
          arn: '{{ arn }}'
          created_time: '{{ created_time }}'
          last_updated_time: '{{ last_updated_time }}'
      - name: associated_models
        value:
          - arn: '{{ arn }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>detector</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.frauddetector.detectors
SET PatchDocument = string('{{ {
    "DetectorVersionStatus": detector_version_status,
    "RuleExecutionMode": rule_execution_mode,
    "Tags": tags,
    "Description": description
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
DELETE FROM awscc.frauddetector.detectors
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

To operate on the <code>detectors</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Update', value: 'update', },
      { label: 'Delete', value: 'delete', },
      { label: 'Read', value: 'read', },
      { label: 'List', value: 'list', },
    ]
}>
<TabItem value="create">

```json
frauddetector:PutDetector,
frauddetector:CreateDetectorVersion,
frauddetector:UpdateDetectorVersionStatus,
frauddetector:CreateRule,
frauddetector:CreateVariable,
frauddetector:PutLabel,
frauddetector:PutOutcome,
frauddetector:PutEntityType,
frauddetector:PutEventType,
frauddetector:DescribeDetector,
frauddetector:GetDetectors,
frauddetector:GetDetectorVersion,
frauddetector:GetRules,
frauddetector:GetVariables,
frauddetector:GetEventTypes,
frauddetector:GetExternalModels,
frauddetector:GetModelVersion,
frauddetector:GetLabels,
frauddetector:GetOutcomes,
frauddetector:GetEntityTypes,
frauddetector:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
frauddetector:GetDetectors,
frauddetector:GetDetectorVersion,
frauddetector:PutDetector,
frauddetector:UpdateDetectorVersion,
frauddetector:UpdateDetectorVersionStatus,
frauddetector:UpdateDetectorVersionMetadata,
frauddetector:UpdateRuleVersion,
frauddetector:UpdateRuleMetadata,
frauddetector:CreateRule,
frauddetector:CreateVariable,
frauddetector:UpdateVariable,
frauddetector:GetVariables,
frauddetector:PutLabel,
frauddetector:PutOutcome,
frauddetector:PutEntityType,
frauddetector:PutEventType,
frauddetector:GetRules,
frauddetector:GetEventTypes,
frauddetector:GetLabels,
frauddetector:GetOutcomes,
frauddetector:GetEntityTypes,
frauddetector:GetExternalModels,
frauddetector:GetModelVersion,
frauddetector:DeleteEventType,
frauddetector:DeleteVariable,
frauddetector:DeleteLabel,
frauddetector:DeleteEntityType,
frauddetector:ListTagsForResource,
frauddetector:TagResource,
frauddetector:UntagResource
```

</TabItem>
<TabItem value="delete">

```json
frauddetector:GetDetectors,
frauddetector:GetDetectorVersion,
frauddetector:DescribeDetector,
frauddetector:GetRules,
frauddetector:GetVariables,
frauddetector:GetEventTypes,
frauddetector:GetLabels,
frauddetector:GetOutcomes,
frauddetector:GetEntityTypes,
frauddetector:DeleteDetector,
frauddetector:DeleteDetectorVersion,
frauddetector:DeleteRule,
frauddetector:DeleteEventType,
frauddetector:DeleteVariable,
frauddetector:DeleteLabel,
frauddetector:DeleteOutcome,
frauddetector:DeleteEntityType,
frauddetector:ListTagsForResource
```

</TabItem>
<TabItem value="read">

```json
frauddetector:GetDetectors,
frauddetector:GetDetectorVersion,
frauddetector:DescribeDetector,
frauddetector:GetRules,
frauddetector:GetVariables,
frauddetector:GetEventTypes,
frauddetector:GetExternalModels,
frauddetector:GetModelVersion,
frauddetector:GetLabels,
frauddetector:GetOutcomes,
frauddetector:GetEntityTypes,
frauddetector:ListTagsForResource
```

</TabItem>
<TabItem value="list">

```json
frauddetector:GetDetectors,
frauddetector:GetDetectorVersion,
frauddetector:DescribeDetector,
frauddetector:GetRules,
frauddetector:GetVariables,
frauddetector:GetEventTypes,
frauddetector:GetExternalModels,
frauddetector:GetModelVersion,
frauddetector:GetLabels,
frauddetector:GetOutcomes,
frauddetector:GetEntityTypes,
frauddetector:ListTagsForResource
```

</TabItem>
</Tabs>