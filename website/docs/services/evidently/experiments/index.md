---
title: experiments
hide_title: false
hide_table_of_contents: false
keywords:
  - experiments
  - evidently
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiments resource in the awscc evidently service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>experiment</code> resource or lists <code>experiments</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>experiments</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource Type definition for AWS::Evidently::Experiment.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.evidently.experiments" /></td></tr>
</tbody>
</table>

## Fields
<SchemaTable fields={[
  {
    "name": "arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "name",
    "type": "string",
    "description": ""
  },
  {
    "name": "project",
    "type": "string",
    "description": ""
  },
  {
    "name": "description",
    "type": "string",
    "description": ""
  },
  {
    "name": "running_status",
    "type": "object",
    "description": "Start Experiment. Default is False",
    "children": [
      {
        "name": "status",
        "type": "string",
        "description": "Provide START or STOP action to apply on an experiment"
      },
      {
        "name": "analysis_complete_time",
        "type": "string",
        "description": "Provide the analysis Completion time for an experiment"
      },
      {
        "name": "reason",
        "type": "string",
        "description": "Reason is a required input for stopping the experiment"
      },
      {
        "name": "desired_state",
        "type": "string",
        "description": "Provide CANCELLED or COMPLETED desired state when stopping an experiment"
      }
    ]
  },
  {
    "name": "randomization_salt",
    "type": "string",
    "description": ""
  },
  {
    "name": "treatments",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "treatment_name",
        "type": "string",
        "description": ""
      },
      {
        "name": "description",
        "type": "string",
        "description": ""
      },
      {
        "name": "feature",
        "type": "string",
        "description": ""
      },
      {
        "name": "variation",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "metric_goals",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "metric_name",
        "type": "string",
        "description": ""
      },
      {
        "name": "entity_id_key",
        "type": "string",
        "description": "The JSON path to reference the entity id in the event."
      },
      {
        "name": "value_key",
        "type": "string",
        "description": "The JSON path to reference the numerical metric value in the event."
      },
      {
        "name": "event_pattern",
        "type": "string",
        "description": "Event patterns have the same structure as the events they match. Rules use event patterns to select events. An event pattern either matches an event or it doesn't."
      },
      {
        "name": "unit_label",
        "type": "string",
        "description": ""
      },
      {
        "name": "desired_change",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "sampling_rate",
    "type": "integer",
    "description": ""
  },
  {
    "name": "online_ab_config",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "control_treatment_name",
        "type": "string",
        "description": ""
      },
      {
        "name": "treatment_weights",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "treatment",
            "type": "string",
            "description": ""
          },
          {
            "name": "split_weight",
            "type": "integer",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "segment",
    "type": "string",
    "description": ""
  },
  {
    "name": "remove_segment",
    "type": "boolean",
    "description": ""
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-evidently-experiment.html"><code>AWS::Evidently::Experiment</code></a>.

## Methods

<table>
<tbody>
  <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
  </tr>
  <tr>
    <td><CopyableCode code="create_resource" /></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, Project, Treatments, MetricGoals, OnlineAbConfig, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
</tbody>
</table>

## `SELECT` examples

Gets all properties from an individual <code>experiment</code>.
```sql
SELECT
  region,
  arn,
  name,
  project,
  description,
  running_status,
  randomization_salt,
  treatments,
  metric_goals,
  sampling_rate,
  online_ab_config,
  segment,
  remove_segment,
  tags
FROM awscc.evidently.experiments
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ arn }}';
```

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>experiment</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.evidently.experiments (
  Name,
  Project,
  Treatments,
  MetricGoals,
  OnlineAbConfig,
  region
)
SELECT
  '{{ name }}',
  '{{ project }}',
  '{{ treatments }}',
  '{{ metric_goals }}',
  '{{ online_ab_config }}',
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
INSERT INTO awscc.evidently.experiments (
  Name,
  Project,
  Description,
  RunningStatus,
  RandomizationSalt,
  Treatments,
  MetricGoals,
  SamplingRate,
  OnlineAbConfig,
  Segment,
  RemoveSegment,
  Tags,
  region
)
SELECT
  '{{ name }}',
  '{{ project }}',
  '{{ description }}',
  '{{ running_status }}',
  '{{ randomization_salt }}',
  '{{ treatments }}',
  '{{ metric_goals }}',
  '{{ sampling_rate }}',
  '{{ online_ab_config }}',
  '{{ segment }}',
  '{{ remove_segment }}',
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
  - name: experiment
    props:
      - name: name
        value: '{{ name }}'
      - name: project
        value: '{{ project }}'
      - name: description
        value: '{{ description }}'
      - name: running_status
        value:
          status: '{{ status }}'
          analysis_complete_time: '{{ analysis_complete_time }}'
          reason: '{{ reason }}'
          desired_state: '{{ desired_state }}'
      - name: randomization_salt
        value: '{{ randomization_salt }}'
      - name: treatments
        value:
          - treatment_name: '{{ treatment_name }}'
            description: '{{ description }}'
            feature: '{{ feature }}'
            variation: '{{ variation }}'
      - name: metric_goals
        value:
          - metric_name: '{{ metric_name }}'
            entity_id_key: '{{ entity_id_key }}'
            value_key: '{{ value_key }}'
            event_pattern: '{{ event_pattern }}'
            unit_label: '{{ unit_label }}'
            desired_change: '{{ desired_change }}'
      - name: sampling_rate
        value: '{{ sampling_rate }}'
      - name: online_ab_config
        value:
          control_treatment_name: '{{ control_treatment_name }}'
          treatment_weights:
            - treatment: '{{ treatment }}'
              split_weight: '{{ split_weight }}'
      - name: segment
        value: '{{ segment }}'
      - name: remove_segment
        value: '{{ remove_segment }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>experiment</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.evidently.experiments
SET PatchDocument = string('{{ {
    "Description": description,
    "RunningStatus": running_status,
    "RandomizationSalt": randomization_salt,
    "Treatments": treatments,
    "MetricGoals": metric_goals,
    "SamplingRate": sampling_rate,
    "OnlineAbConfig": online_ab_config,
    "Segment": segment,
    "RemoveSegment": remove_segment,
    "Tags": tags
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
DELETE FROM awscc.evidently.experiments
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

To operate on the <code>experiments</code> resource, the following permissions are required:

<Tabs
    defaultValue="create"
    values={[
      { label: 'Create', value: 'create', },
      { label: 'Read', value: 'read', },
      { label: 'Update', value: 'update', },
      { label: 'Delete', value: 'delete', },
    ]
}>
<TabItem value="create">

```json
evidently:CreateExperiment,
evidently:TagResource,
evidently:GetExperiment,
evidently:StartExperiment
```

</TabItem>
<TabItem value="read">

```json
evidently:GetExperiment,
evidently:ListTagsForResource
```

</TabItem>
<TabItem value="update">

```json
evidently:UpdateExperiment,
evidently:TagResource,
evidently:UntagResource,
evidently:GetExperiment,
evidently:StartExperiment,
evidently:StopExperiment
```

</TabItem>
<TabItem value="delete">

```json
evidently:DeleteExperiment,
evidently:UntagResource,
evidently:GetExperiment
```

</TabItem>
</Tabs>