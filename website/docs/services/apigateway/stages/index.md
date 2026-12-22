---
title: stages
hide_title: false
hide_table_of_contents: false
keywords:
  - stages
  - apigateway
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the stages resource in the awscc apigateway service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>stage</code> resource or lists <code>stages</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>stages</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>The <code>AWS::ApiGateway::Stage</code> resource creates a stage for a deployment.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.apigateway.stages" /></td></tr>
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
    "name": "access_log_setting",
    "type": "object",
    "description": "<details><summary>The <code>AccessLogSetting</code> property type specifies settings for logging access in this stage.</summary><code>AccessLogSetting</code> is a property of the <a href=\"https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-apigateway-stage.html\">AWS::ApiGateway::Stage</a> resource.</details>",
    "children": [
      {
        "name": "destination_arn",
        "type": "string",
        "description": "The Amazon Resource Name (ARN) of the CloudWatch Logs log group or Kinesis Data Firehose delivery stream to receive access logs. If you specify a Kinesis Data Firehose delivery stream, the stream name must begin with <code>amazon-apigateway-</code>. This parameter is required to enable access logging."
      },
      {
        "name": "format",
        "type": "string",
        "description": "A single line format of the access logs of data, as specified by selected <a href=\"https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-mapping-template-reference.html#context-variable-reference\">$context variables</a>. The format must include at least <code>$context.requestId</code>. This parameter is required to enable access logging."
      }
    ]
  },
  {
    "name": "cache_cluster_enabled",
    "type": "boolean",
    "description": ""
  },
  {
    "name": "cache_cluster_size",
    "type": "string",
    "description": ""
  },
  {
    "name": "canary_setting",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "deployment_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "percent_traffic",
        "type": "number",
        "description": ""
      },
      {
        "name": "stage_variable_overrides",
        "type": "object",
        "description": ""
      },
      {
        "name": "use_stage_cache",
        "type": "boolean",
        "description": ""
      }
    ]
  },
  {
    "name": "client_certificate_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "deployment_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "description",
    "type": "string",
    "description": ""
  },
  {
    "name": "documentation_version",
    "type": "string",
    "description": ""
  },
  {
    "name": "method_settings",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "cache_data_encrypted",
        "type": "boolean",
        "description": ""
      },
      {
        "name": "cache_ttl_in_seconds",
        "type": "integer",
        "description": ""
      },
      {
        "name": "caching_enabled",
        "type": "boolean",
        "description": ""
      },
      {
        "name": "data_trace_enabled",
        "type": "boolean",
        "description": ""
      },
      {
        "name": "http_method",
        "type": "string",
        "description": "The HTTP method. To apply settings to multiple resources and methods, specify an asterisk (<code><i></code>) for the <code>HttpMethod</code> and <code>/</i></code> for the <code>ResourcePath</code>. This parameter is required when you specify a <code>MethodSetting</code>."
      },
      {
        "name": "logging_level",
        "type": "string",
        "description": ""
      },
      {
        "name": "metrics_enabled",
        "type": "boolean",
        "description": ""
      },
      {
        "name": "resource_path",
        "type": "string",
        "description": "The resource path for this method. Forward slashes (<code>/</code>) are encoded as <code>~1</code> and the initial slash must include a forward slash. For example, the path value <code>/resource/subresource</code> must be encoded as <code>/~1resource~1subresource</code>. To specify the root path, use only a slash (<code>/</code>). To apply settings to multiple resources and methods, specify an asterisk (<code><i></code>) for the <code>HttpMethod</code> and <code>/</i></code> for the <code>ResourcePath</code>. This parameter is required when you specify a <code>MethodSetting</code>."
      },
      {
        "name": "throttling_burst_limit",
        "type": "integer",
        "description": ""
      },
      {
        "name": "throttling_rate_limit",
        "type": "number",
        "description": ""
      }
    ]
  },
  {
    "name": "rest_api_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "stage_name",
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
        "description": "The key name of the tag. You can specify a value that is 1 to 128 Unicode characters in length and cannot be prefixed with aws:."
      },
      {
        "name": "value",
        "type": "string",
        "description": "The value for the tag. You can specify a value that is 0 to 256 Unicode characters in length and cannot be prefixed with aws:."
      }
    ]
  },
  {
    "name": "tracing_enabled",
    "type": "boolean",
    "description": ""
  },
  {
    "name": "variables",
    "type": "object",
    "description": "A map (string-to-string map) that defines the stage variables, where the variable name is the key and the variable value is the value. Variable names are limited to alphanumeric characters. Values must match the following regular expression: <code>[A-Za-z0-9-._~:/?#&=,]+</code>."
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
    "name": "rest_api_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "stage_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-apigateway-stage.html"><code>AWS::ApiGateway::Stage</code></a>.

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
    <td><code>stages</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="RestApiId, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>stages</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>stages</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>stages_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>stages</code></td>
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

Gets all properties from an individual <code>stage</code>.
```sql
SELECT
  region,
  access_log_setting,
  cache_cluster_enabled,
  cache_cluster_size,
  canary_setting,
  client_certificate_id,
  deployment_id,
  description,
  documentation_version,
  method_settings,
  rest_api_id,
  stage_name,
  tags,
  tracing_enabled,
  variables
FROM awscc.apigateway.stages
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ rest_api_id }}|{{ stage_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>stages</code> in a region.
```sql
SELECT
  region,
  rest_api_id,
  stage_name
FROM awscc.apigateway.stages_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>stage</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.apigateway.stages (
  RestApiId,
  region
)
SELECT
  '{{ rest_api_id }}',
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
INSERT INTO awscc.apigateway.stages (
  AccessLogSetting,
  CacheClusterEnabled,
  CacheClusterSize,
  CanarySetting,
  ClientCertificateId,
  DeploymentId,
  Description,
  DocumentationVersion,
  MethodSettings,
  RestApiId,
  StageName,
  Tags,
  TracingEnabled,
  Variables,
  region
)
SELECT
  '{{ access_log_setting }}',
  '{{ cache_cluster_enabled }}',
  '{{ cache_cluster_size }}',
  '{{ canary_setting }}',
  '{{ client_certificate_id }}',
  '{{ deployment_id }}',
  '{{ description }}',
  '{{ documentation_version }}',
  '{{ method_settings }}',
  '{{ rest_api_id }}',
  '{{ stage_name }}',
  '{{ tags }}',
  '{{ tracing_enabled }}',
  '{{ variables }}',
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
  - name: stage
    props:
      - name: access_log_setting
        value:
          destination_arn: '{{ destination_arn }}'
          format: '{{ format }}'
      - name: cache_cluster_enabled
        value: '{{ cache_cluster_enabled }}'
      - name: cache_cluster_size
        value: '{{ cache_cluster_size }}'
      - name: canary_setting
        value:
          deployment_id: '{{ deployment_id }}'
          percent_traffic: null
          stage_variable_overrides: {}
          use_stage_cache: '{{ use_stage_cache }}'
      - name: client_certificate_id
        value: '{{ client_certificate_id }}'
      - name: deployment_id
        value: '{{ deployment_id }}'
      - name: description
        value: '{{ description }}'
      - name: documentation_version
        value: '{{ documentation_version }}'
      - name: method_settings
        value:
          - cache_data_encrypted: '{{ cache_data_encrypted }}'
            cache_ttl_in_seconds: '{{ cache_ttl_in_seconds }}'
            caching_enabled: '{{ caching_enabled }}'
            data_trace_enabled: '{{ data_trace_enabled }}'
            http_method: '{{ http_method }}'
            logging_level: '{{ logging_level }}'
            metrics_enabled: '{{ metrics_enabled }}'
            resource_path: '{{ resource_path }}'
            throttling_burst_limit: '{{ throttling_burst_limit }}'
            throttling_rate_limit: null
      - name: rest_api_id
        value: '{{ rest_api_id }}'
      - name: stage_name
        value: '{{ stage_name }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'
      - name: tracing_enabled
        value: '{{ tracing_enabled }}'
      - name: variables
        value: {}`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>stage</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.apigateway.stages
SET PatchDocument = string('{{ {
    "AccessLogSetting": access_log_setting,
    "CacheClusterEnabled": cache_cluster_enabled,
    "CacheClusterSize": cache_cluster_size,
    "CanarySetting": canary_setting,
    "ClientCertificateId": client_certificate_id,
    "DeploymentId": deployment_id,
    "Description": description,
    "DocumentationVersion": documentation_version,
    "MethodSettings": method_settings,
    "Tags": tags,
    "TracingEnabled": tracing_enabled,
    "Variables": variables
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ rest_api_id }}|{{ stage_name }}'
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
DELETE FROM awscc.apigateway.stages
WHERE
  Identifier = '{{ rest_api_id }}|{{ stage_name }}' AND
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

To operate on the <code>stages</code> resource, the following permissions are required:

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
apigateway:POST,
apigateway:PATCH,
apigateway:GET,
apigateway:PUT
```

</TabItem>
<TabItem value="read">

```json
apigateway:GET
```

</TabItem>
<TabItem value="update">

```json
apigateway:GET,
apigateway:PATCH,
apigateway:PUT,
apigateway:DELETE
```

</TabItem>
<TabItem value="delete">

```json
apigateway:DELETE
```

</TabItem>
<TabItem value="list">

```json
apigateway:GET
```

</TabItem>
</Tabs>