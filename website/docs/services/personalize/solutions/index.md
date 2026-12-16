---
title: solutions
hide_title: false
hide_table_of_contents: false
keywords:
  - solutions
  - personalize
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the solutions resource in the awscc personalize service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>solution</code> resource or lists <code>solutions</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>solutions</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Resource schema for AWS::Personalize::Solution.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.personalize.solutions" /></td></tr>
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
    "description": "The name for the solution"
  },
  {
    "name": "solution_arn",
    "type": "string",
    "description": "The ARN of the solution"
  },
  {
    "name": "event_type",
    "type": "string",
    "description": "When your have multiple event types (using an EVENT_TYPE schema field), this parameter specifies which event type (for example, 'click' or 'like') is used for training the model. If you do not provide an eventType, Amazon Personalize will use all interactions for training with equal weight regardless of type."
  },
  {
    "name": "dataset_group_arn",
    "type": "string",
    "description": "The ARN of the dataset group that provides the training data."
  },
  {
    "name": "perform_auto_ml",
    "type": "boolean",
    "description": "Whether to perform automated machine learning (AutoML). The default is false. For this case, you must specify recipeArn."
  },
  {
    "name": "perform_hpo",
    "type": "boolean",
    "description": "Whether to perform hyperparameter optimization (HPO) on the specified or selected recipe. The default is false. When performing AutoML, this parameter is always true and you should not set it to false."
  },
  {
    "name": "recipe_arn",
    "type": "string",
    "description": "The ARN of the recipe to use for model training. Only specified when performAutoML is false."
  },
  {
    "name": "solution_config",
    "type": "object",
    "description": "The configuration to use with the solution. When performAutoML is set to true, Amazon Personalize only evaluates the autoMLConfig section of the solution configuration.",
    "children": [
      {
        "name": "algorithm_hyper_parameters",
        "type": "object",
        "description": "Lists the hyperparameter names and ranges."
      },
      {
        "name": "auto_ml_config",
        "type": "object",
        "description": "The AutoMLConfig object containing a list of recipes to search when AutoML is performed.",
        "children": [
          {
            "name": "metric_name",
            "type": "string",
            "description": "The metric to optimize."
          },
          {
            "name": "recipe_list",
            "type": "array",
            "description": "The list of candidate recipes."
          }
        ]
      },
      {
        "name": "event_value_threshold",
        "type": "string",
        "description": "Only events with a value greater than or equal to this threshold are used for training a model."
      },
      {
        "name": "feature_transformation_parameters",
        "type": "object",
        "description": "Lists the feature transformation parameters."
      },
      {
        "name": "hpo_config",
        "type": "object",
        "description": "Describes the properties for hyperparameter optimization (HPO)",
        "children": [
          {
            "name": "algorithm_hyper_parameter_ranges",
            "type": "object",
            "description": "The hyperparameters and their allowable ranges",
            "children": [
              {
                "name": "categorical_hyper_parameter_ranges",
                "type": "array",
                "description": "The categorical hyperparameters and their ranges."
              },
              {
                "name": "continuous_hyper_parameter_ranges",
                "type": "array",
                "description": "The continuous hyperparameters and their ranges."
              },
              {
                "name": "integer_hyper_parameter_ranges",
                "type": "array",
                "description": "The integer hyperparameters and their ranges."
              }
            ]
          },
          {
            "name": "hpo_objective",
            "type": "object",
            "description": "The metric to optimize during HPO.",
            "children": [
              {
                "name": "metric_name",
                "type": "string",
                "description": "The name of the metric"
              },
              {
                "name": "type",
                "type": "string",
                "description": "The type of the metric. Valid values are Maximize and Minimize."
              },
              {
                "name": "metric_regex",
                "type": "string",
                "description": "A regular expression for finding the metric in the training job logs."
              }
            ]
          },
          {
            "name": "hpo_resource_config",
            "type": "object",
            "description": "Describes the resource configuration for hyperparameter optimization (HPO).",
            "children": [
              {
                "name": "max_number_of_training_jobs",
                "type": "string",
                "description": "The maximum number of training jobs when you create a solution version. The maximum value for maxNumberOfTrainingJobs is 40."
              },
              {
                "name": "max_parallel_training_jobs",
                "type": "string",
                "description": "The maximum number of parallel training jobs when you create a solution version. The maximum value for maxParallelTrainingJobs is 10."
              }
            ]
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
    "name": "solution_arn",
    "type": "string",
    "description": "The ARN of the solution"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-personalize-solution.html"><code>AWS::Personalize::Solution</code></a>.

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
    <td><code>solutions</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, DatasetGroupArn, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>solutions</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>solutions_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>solutions</code></td>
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

Gets all properties from an individual <code>solution</code>.
```sql
SELECT
  region,
  name,
  solution_arn,
  event_type,
  dataset_group_arn,
  perform_auto_ml,
  perform_hpo,
  recipe_arn,
  solution_config
FROM awscc.personalize.solutions
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ solution_arn }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>solutions</code> in a region.
```sql
SELECT
  region,
  solution_arn
FROM awscc.personalize.solutions_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>solution</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.personalize.solutions (
  Name,
  DatasetGroupArn,
  region
)
SELECT
  '{{ name }}',
  '{{ dataset_group_arn }}',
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
INSERT INTO awscc.personalize.solutions (
  Name,
  EventType,
  DatasetGroupArn,
  PerformAutoML,
  PerformHPO,
  RecipeArn,
  SolutionConfig,
  region
)
SELECT
  '{{ name }}',
  '{{ event_type }}',
  '{{ dataset_group_arn }}',
  '{{ perform_auto_ml }}',
  '{{ perform_hpo }}',
  '{{ recipe_arn }}',
  '{{ solution_config }}',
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
  - name: solution
    props:
      - name: name
        value: '{{ name }}'
      - name: event_type
        value: '{{ event_type }}'
      - name: dataset_group_arn
        value: '{{ dataset_group_arn }}'
      - name: perform_auto_ml
        value: '{{ perform_auto_ml }}'
      - name: perform_hpo
        value: '{{ perform_hpo }}'
      - name: recipe_arn
        value: '{{ recipe_arn }}'
      - name: solution_config
        value:
          algorithm_hyper_parameters: {}
          auto_ml_config:
            metric_name: '{{ metric_name }}'
            recipe_list:
              - '{{ recipe_list[0] }}'
          event_value_threshold: '{{ event_value_threshold }}'
          feature_transformation_parameters: {}
          hpo_config:
            algorithm_hyper_parameter_ranges:
              categorical_hyper_parameter_ranges:
                - name: '{{ name }}'
                  values:
                    - '{{ values[0] }}'
              continuous_hyper_parameter_ranges:
                - name: '{{ name }}'
                  min_value: null
                  max_value: null
              integer_hyper_parameter_ranges:
                - name: '{{ name }}'
                  min_value: '{{ min_value }}'
                  max_value: '{{ max_value }}'
            hpo_objective:
              metric_name: '{{ metric_name }}'
              type: '{{ type }}'
              metric_regex: '{{ metric_regex }}'
            hpo_resource_config:
              max_number_of_training_jobs: '{{ max_number_of_training_jobs }}'
              max_parallel_training_jobs: '{{ max_parallel_training_jobs }}'`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` example

```sql
/*+ delete */
DELETE FROM awscc.personalize.solutions
WHERE
  Identifier = '{{ solution_arn }}' AND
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

To operate on the <code>solutions</code> resource, the following permissions are required:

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
personalize:CreateSolution,
personalize:DescribeSolution
```

</TabItem>
<TabItem value="read">

```json
personalize:DescribeSolution
```

</TabItem>
<TabItem value="delete">

```json
personalize:DeleteSolution,
personalize:DescribeSolution
```

</TabItem>
<TabItem value="list">

```json
personalize:ListSolutions
```

</TabItem>
</Tabs>