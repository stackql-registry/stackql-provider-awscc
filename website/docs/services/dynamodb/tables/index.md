---
title: tables
hide_title: false
hide_table_of_contents: false
keywords:
  - tables
  - dynamodb
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the tables resource in the awscc dynamodb service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>table</code> resource or lists <code>tables</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>tables</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td><details><summary>The <code>AWS::DynamoDB::Table</code> resource creates a DDB table. For more information, see <a href="https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_CreateTable.html">CreateTable</a> in the <i>API Reference</i>.</summary>You should be aware of the following behaviors when working with DDB tables:<br />+  CFNlong typically creates DDB tables in parallel. However, if your template includes multiple DDB tables with indexes, you must declare dependencies so that the tables are created sequentially. DDBlong limits the number of tables with secondary indexes that are in the creating state. If you create multiple tables with indexes at the same time, DDB returns an error and the stack operation fails. For an example, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-dynamodb-table.html#aws-resource-dynamodb-table--examples--DynamoDB_Table_with_a_DependsOn_Attribute">DynamoDB Table with a DependsOn Attribute</a>.<br />Our guidance is to use the latest schema documented for your CFNlong templates. This schema supports the provisioning of all table settings below. When using this schema in your CFNlong templates, please ensure that your Identity and Access Management (IAM) policies are updated with appropriate permissions to allow for the authorization of these setting changes.</details></td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.dynamodb.tables" /></td></tr>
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
    "name": "on_demand_throughput",
    "type": "object",
    "description": "Sets the maximum number of read and write units for the specified on-demand table. If you use this property, you must specify <code>MaxReadRequestUnits</code>, <code>MaxWriteRequestUnits</code>, or both.",
    "children": [
      {
        "name": "max_read_request_units",
        "type": "integer",
        "description": "<details><summary>Maximum number of read request units for the specified table.</summary>To specify a maximum <code>OnDemandThroughput</code> on your table, set the value of <code>MaxReadRequestUnits</code> as greater than or equal to 1. To remove the maximum <code>OnDemandThroughput</code> that is currently set on your table, set the value of <code>MaxReadRequestUnits</code> to -1.</details>"
      },
      {
        "name": "max_write_request_units",
        "type": "integer",
        "description": "<details><summary>Maximum number of write request units for the specified table.</summary>To specify a maximum <code>OnDemandThroughput</code> on your table, set the value of <code>MaxWriteRequestUnits</code> as greater than or equal to 1. To remove the maximum <code>OnDemandThroughput</code> that is currently set on your table, set the value of <code>MaxWriteRequestUnits</code> to -1.</details>"
      }
    ]
  },
  {
    "name": "sse_specification",
    "type": "object",
    "description": "Specifies the settings to enable server-side encryption.",
    "children": [
      {
        "name": "sse_enabled",
        "type": "boolean",
        "description": "Indicates whether server-side encryption is done using an AWS managed key or an AWS owned key. If enabled (true), server-side encryption type is set to <code>KMS</code> and an AWS managed key is used (KMS charges apply). If disabled (false) or not specified, server-side encryption is set to AWS owned key."
      },
      {
        "name": "sse_type",
        "type": "string",
        "description": "<details><summary>Server-side encryption type. The only supported value is:</summary>+  <code>KMS</code> - Server-side encryption that uses KMSlong. The key is stored in your account and is managed by KMS (KMS charges apply).</details>"
      },
      {
        "name": "kms_master_key_id",
        "type": "string",
        "description": "The KMS key that should be used for the KMS encryption. To specify a key, use its key ID, Amazon Resource Name (ARN), alias name, or alias ARN. Note that you should only provide this parameter if the key is different from the default DynamoDB key <code>alias/aws/dynamodb</code>."
      }
    ]
  },
  {
    "name": "kinesis_stream_specification",
    "type": "object",
    "description": "The Kinesis Data Streams configuration for the specified table.",
    "children": [
      {
        "name": "approximate_creation_date_time_precision",
        "type": "string",
        "description": "The precision for the time and date that the stream was created."
      },
      {
        "name": "stream_arn",
        "type": "string",
        "description": "<details><summary>The ARN for a specific Kinesis data stream.</summary>Length Constraints: Minimum length of 37. Maximum length of 1024.</details>"
      }
    ]
  },
  {
    "name": "stream_specification",
    "type": "object",
    "description": "The settings for the DDB table stream, which capture changes to items stored in the table.",
    "children": [
      {
        "name": "stream_view_type",
        "type": "string",
        "description": "<details><summary>When an item in the table is modified, <code>StreamViewType</code> determines what information is written to the stream for this table. Valid values for <code>StreamViewType</code> are:</summary>+  <code>KEYS_ONLY</code> - Only the key attributes of the modified item are written to the stream.<br />+  <code>NEW_IMAGE</code> - The entire item, as it appears after it was modified, is written to the stream.<br />+  <code>OLD_IMAGE</code> - The entire item, as it appeared before it was modified, is written to the stream.<br />+  <code>NEW_AND_OLD_IMAGES</code> - Both the new and the old item images of the item are written to the stream.</details>"
      },
      {
        "name": "resource_policy",
        "type": "object",
        "description": "<details><summary>Creates or updates a resource-based policy document that contains the permissions for DDB resources, such as a table's streams. Resource-based policies let you define access permissions by specifying who has access to each resource, and the actions they are allowed to perform on each resource.</summary>In a CFNshort template, you can provide the policy in JSON or YAML format because CFNshort converts YAML to JSON before submitting it to DDB. For more information about resource-based policies, see <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/access-control-resource-based.html\">Using resource-based policies for</a> and <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/rbac-examples.html\">Resource-based policy examples</a>.</details>",
        "children": [
          {
            "name": "policy_document",
            "type": "object",
            "description": "A resource-based policy document that contains permissions to add to the specified DDB table, index, or both. In a CFNshort template, you can provide the policy in JSON or YAML format because CFNshort converts YAML to JSON before submitting it to DDB. For more information about resource-based policies, see <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/access-control-resource-based.html\">Using resource-based policies for</a> and <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/rbac-examples.html\">Resource-based policy examples</a>."
          }
        ]
      }
    ]
  },
  {
    "name": "contributor_insights_specification",
    "type": "object",
    "description": "The settings used to enable or disable CloudWatch Contributor Insights for the specified table.",
    "children": [
      {
        "name": "mode",
        "type": "string",
        "description": ""
      },
      {
        "name": "enabled",
        "type": "boolean",
        "description": "Indicates whether CloudWatch Contributor Insights are to be enabled (true) or disabled (false)."
      }
    ]
  },
  {
    "name": "import_source_specification",
    "type": "object",
    "description": "<details><summary>Specifies the properties of data being imported from the S3 bucket source to the\" table.</summary>If you specify the <code>ImportSourceSpecification</code> property, and also specify either the <code>StreamSpecification</code>, the <code>TableClass</code> property, the <code>DeletionProtectionEnabled</code> property, or the <code>WarmThroughput</code> property, the IAM entity creating/updating stack must have <code>UpdateTable</code> permission.</details>",
    "children": [
      {
        "name": "s3_bucket_source",
        "type": "object",
        "description": "The S3 bucket that provides the source for the import.",
        "children": [
          {
            "name": "s3_bucket",
            "type": "string",
            "description": "The S3 bucket that is being imported from."
          },
          {
            "name": "s3_key_prefix",
            "type": "string",
            "description": "The key prefix shared by all S3 Objects that are being imported."
          },
          {
            "name": "s3_bucket_owner",
            "type": "string",
            "description": "The account number of the S3 bucket that is being imported from. If the bucket is owned by the requester this is optional."
          }
        ]
      },
      {
        "name": "input_format",
        "type": "string",
        "description": "The format of the source data. Valid values for <code>ImportFormat</code> are <code>CSV</code>, <code>DYNAMODB_JSON</code> or <code>ION</code>."
      },
      {
        "name": "input_format_options",
        "type": "object",
        "description": "Additional properties that specify how the input is formatted,",
        "children": [
          {
            "name": "csv",
            "type": "object",
            "description": "The options for imported source files in CSV format. The values are Delimiter and HeaderList.",
            "children": [
              {
                "name": "delimiter",
                "type": "string",
                "description": "The delimiter used for separating items in the CSV file being imported."
              },
              {
                "name": "header_list",
                "type": "array",
                "description": "List of the headers used to specify a common header for all source CSV files being imported. If this field is specified then the first line of each CSV file is treated as data instead of the header. If this field is not specified the the first line of each CSV file is treated as the header."
              }
            ]
          }
        ]
      },
      {
        "name": "input_compression_type",
        "type": "string",
        "description": "Type of compression to be used on the input coming from the imported table."
      }
    ]
  },
  {
    "name": "point_in_time_recovery_specification",
    "type": "object",
    "description": "The settings used to enable point in time recovery.",
    "children": [
      {
        "name": "point_in_time_recovery_enabled",
        "type": "boolean",
        "description": "Indicates whether point in time recovery is enabled (true) or disabled (false) on the table."
      },
      {
        "name": "recovery_period_in_days",
        "type": "integer",
        "description": "The number of preceding days for which continuous backups are taken and maintained. Your table data is only recoverable to any point-in-time from within the configured recovery period. This parameter is optional. If no value is provided, the value will default to 35."
      }
    ]
  },
  {
    "name": "provisioned_throughput",
    "type": "object",
    "description": "<details><summary>Throughput for the specified table, which consists of values for <code>ReadCapacityUnits</code> and <code>WriteCapacityUnits</code>. For more information about the contents of a provisioned throughput structure, see <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_ProvisionedThroughput.html\">Amazon DynamoDB Table ProvisionedThroughput</a>.</summary>If you set <code>BillingMode</code> as <code>PROVISIONED</code>, you must specify this property. If you set <code>BillingMode</code> as <code>PAY_PER_REQUEST</code>, you cannot specify this property.</details>",
    "children": [
      {
        "name": "write_capacity_units",
        "type": "integer",
        "description": "<details><summary>The maximum number of writes consumed per second before DynamoDB returns a <code>ThrottlingException</code>. For more information, see <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ProvisionedThroughput.html\">Specifying Read and Write Requirements</a> in the <i>Amazon DynamoDB Developer Guide</i>.</summary>If read/write capacity mode is <code>PAY_PER_REQUEST</code> the value is set to 0.</details>"
      },
      {
        "name": "read_capacity_units",
        "type": "integer",
        "description": "<details><summary>The maximum number of strongly consistent reads consumed per second before DynamoDB returns a <code>ThrottlingException</code>. For more information, see <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ProvisionedThroughput.html\">Specifying Read and Write Requirements</a> in the <i>Amazon DynamoDB Developer Guide</i>.</summary>If read/write capacity mode is <code>PAY_PER_REQUEST</code> the value is set to 0.</details>"
      }
    ]
  },
  {
    "name": "warm_throughput",
    "type": "object",
    "description": "Represents the warm throughput (in read units per second and write units per second) for creating a table.",
    "children": [
      {
        "name": "read_units_per_second",
        "type": "integer",
        "description": "Represents the number of read operations your base table can instantaneously support."
      },
      {
        "name": "write_units_per_second",
        "type": "integer",
        "description": "Represents the number of write operations your base table can instantaneously support."
      }
    ]
  },
  {
    "name": "table_name",
    "type": "string",
    "description": "<details><summary>A name for the table. If you don't specify a name, CFNlong generates a unique physical ID and uses that ID for the table name. For more information, see <a href=\"https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-name.html\">Name Type</a>.</summary>If you specify a name, you cannot perform updates that require replacement of this resource. You can perform updates that require no or some interruption. If you must replace the resource, specify a new name.</details>"
  },
  {
    "name": "attribute_definitions",
    "type": "array",
    "description": "<details><summary>A list of attributes that describe the key schema for the table and indexes.</summary>This property is required to create a DDB table.<br />Update requires: <a href=\"https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-update-behaviors.html#update-some-interrupt\">Some interruptions</a>. Replacement if you edit an existing AttributeDefinition.</details>",
    "children": [
      {
        "name": "attribute_type",
        "type": "string",
        "description": "<details><summary>The data type for the attribute, where:</summary>+  <code>S</code> - the attribute is of type String<br />+  <code>N</code> - the attribute is of type Number<br />+  <code>B</code> - the attribute is of type Binary</details>"
      },
      {
        "name": "attribute_name",
        "type": "string",
        "description": "A name for the attribute."
      }
    ]
  },
  {
    "name": "billing_mode",
    "type": "string",
    "description": "<details><summary>Specify how you are charged for read and write throughput and how you manage capacity.</summary>Valid values include:<br />+  <code>PAY_PER_REQUEST</code> - We recommend using <code>PAY_PER_REQUEST</code> for most DynamoDB workloads. <code>PAY_PER_REQUEST</code> sets the billing mode to <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html\">On-demand capacity mode</a>.<br />+  <code>PROVISIONED</code> - We recommend using <code>PROVISIONED</code> for steady workloads with predictable growth where capacity requirements can be reliably forecasted. <code>PROVISIONED</code> sets the billing mode to <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/provisioned-capacity-mode.html\">Provisioned capacity mode</a>.<br />If not specified, the default is <code>PROVISIONED</code>.</details>"
  },
  {
    "name": "global_secondary_indexes",
    "type": "array",
    "description": "<details><summary>Global secondary indexes to be created on the table. You can create up to 20 global secondary indexes.</summary>If you update a table to include a new global secondary index, CFNlong initiates the index creation and then proceeds with the stack update. CFNlong doesn't wait for the index to complete creation because the backfilling phase can take a long time, depending on the size of the table. You can't use the index or update the table until the index's status is <code>ACTIVE</code>. You can track its status by using the DynamoDB <a href=\"https://docs.aws.amazon.com/cli/latest/reference/dynamodb/describe-table.html\">DescribeTable</a> command.<br />If you add or delete an index during an update, we recommend that you don't update any other resources. If your stack fails to update and is rolled back while adding a new index, you must manually delete the index.<br />Updates are not supported. The following are exceptions:<br />+  If you update either the contributor insights specification or the provisioned throughput values of global secondary indexes, you can update the table without interruption.<br />+  You can delete or add one global secondary index without interruption. If you do both in the same update (for example, by changing the index's logical ID), the update fails.</details>",
    "children": [
      {
        "name": "index_name",
        "type": "string",
        "description": "The name of the global secondary index. The name must be unique among all other indexes on this table."
      },
      {
        "name": "projection",
        "type": "object",
        "description": "Represents attributes that are copied (projected) from the table into the global secondary index. These are in addition to the primary key attributes and index key attributes, which are automatically projected.",
        "children": [
          {
            "name": "non_key_attributes",
            "type": "array",
            "description": "<details><summary>Represents the non-key attribute names which will be projected into the index.</summary>For global and local secondary indexes, the total count of <code>NonKeyAttributes</code> summed across all of the secondary indexes, must not exceed 100. If you project the same attribute into two different indexes, this counts as two distinct attributes when determining the total. This limit only applies when you specify the ProjectionType of <code>INCLUDE</code>. You still can specify the ProjectionType of <code>ALL</code> to project all attributes from the source table, even if the table has more than 100 attributes.</details>"
          },
          {
            "name": "projection_type",
            "type": "string",
            "description": "<details><summary>The set of attributes that are projected into the index:</summary>+  <code>KEYS_ONLY</code> - Only the index and primary keys are projected into the index.<br />+  <code>INCLUDE</code> - In addition to the attributes described in <code>KEYS_ONLY</code>, the secondary index will include other non-key attributes that you specify.<br />+  <code>ALL</code> - All of the table attributes are projected into the index.<br />When using the DynamoDB console, <code>ALL</code> is selected by default.</details>"
          }
        ]
      },
      {
        "name": "key_schema",
        "type": "array",
        "description": "<details><summary>The complete key schema for a global secondary index, which consists of one or more pairs of attribute names and key types:</summary>+  <code>HASH</code> - partition key<br />+  <code>RANGE</code> - sort key<br />The partition key of an item is also known as its <i>hash attribute</i>. The term \"hash attribute\" derives from DynamoDB's usage of an internal hash function to evenly distribute data items across partitions, based on their partition key values.<br />The sort key of an item is also known as its <i>range attribute</i>. The term \"range attribute\" derives from the way DynamoDB stores items with the same partition key physically close together, in sorted order by the sort key value.</details>",
        "children": [
          {
            "name": "key_type",
            "type": "string",
            "description": "<details><summary>The role that this key attribute will assume:</summary>+  <code>HASH</code> - partition key<br />+  <code>RANGE</code> - sort key<br />The partition key of an item is also known as its <i>hash attribute</i>. The term \"hash attribute\" derives from DynamoDB's usage of an internal hash function to evenly distribute data items across partitions, based on their partition key values.<br />The sort key of an item is also known as its <i>range attribute</i>. The term \"range attribute\" derives from the way DynamoDB stores items with the same partition key physically close together, in sorted order by the sort key value.</details>"
          },
          {
            "name": "attribute_name",
            "type": "string",
            "description": "The name of a key attribute."
          }
        ]
      }
    ]
  },
  {
    "name": "resource_policy",
    "type": "object",
    "description": "<details><summary>An AWS resource-based policy document in JSON format that will be attached to the table.</summary>When you attach a resource-based policy while creating a table, the policy application is <i>strongly consistent</i>.<br />The maximum size supported for a resource-based policy document is 20 KB. DynamoDB counts whitespaces when calculating the size of a policy against this limit. For a full list of all considerations that apply for resource-based policies, see <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/rbac-considerations.html\">Resource-based policy considerations</a>.<br />You need to specify the <code>CreateTable</code> and <code>PutResourcePolicy</code> IAM actions for authorizing a user to create a table with a resource-based policy.</details>",
    "children": [
      {
        "name": "policy_document",
        "type": "object",
        "description": "A resource-based policy document that contains permissions to add to the specified DDB table, index, or both. In a CFNshort template, you can provide the policy in JSON or YAML format because CFNshort converts YAML to JSON before submitting it to DDB. For more information about resource-based policies, see <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/access-control-resource-based.html\">Using resource-based policies for</a> and <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/rbac-examples.html\">Resource-based policy examples</a>."
      }
    ]
  },
  {
    "name": "key_schema",
    "type": "object",
    "description": "Specifies the attributes that make up the primary key for the table. The attributes in the <code>KeySchema</code> property must also be defined in the <code>AttributeDefinitions</code> property."
  },
  {
    "name": "local_secondary_indexes",
    "type": "array",
    "description": "Local secondary indexes to be created on the table. You can create up to 5 local secondary indexes. Each index is scoped to a given hash key value. The size of each hash key can be up to 10 gigabytes.",
    "children": [
      {
        "name": "index_name",
        "type": "string",
        "description": "The name of the local secondary index. The name must be unique among all other indexes on this table."
      },
      {
        "name": "projection",
        "type": "object",
        "description": "Represents attributes that are copied (projected) from the table into the local secondary index. These are in addition to the primary key attributes and index key attributes, which are automatically projected.",
        "children": [
          {
            "name": "non_key_attributes",
            "type": "array",
            "description": "<details><summary>Represents the non-key attribute names which will be projected into the index.</summary>For global and local secondary indexes, the total count of <code>NonKeyAttributes</code> summed across all of the secondary indexes, must not exceed 100. If you project the same attribute into two different indexes, this counts as two distinct attributes when determining the total. This limit only applies when you specify the ProjectionType of <code>INCLUDE</code>. You still can specify the ProjectionType of <code>ALL</code> to project all attributes from the source table, even if the table has more than 100 attributes.</details>"
          },
          {
            "name": "projection_type",
            "type": "string",
            "description": "<details><summary>The set of attributes that are projected into the index:</summary>+  <code>KEYS_ONLY</code> - Only the index and primary keys are projected into the index.<br />+  <code>INCLUDE</code> - In addition to the attributes described in <code>KEYS_ONLY</code>, the secondary index will include other non-key attributes that you specify.<br />+  <code>ALL</code> - All of the table attributes are projected into the index.<br />When using the DynamoDB console, <code>ALL</code> is selected by default.</details>"
          }
        ]
      },
      {
        "name": "key_schema",
        "type": "array",
        "description": "<details><summary>The complete key schema for the local secondary index, consisting of one or more pairs of attribute names and key types:</summary>+  <code>HASH</code> - partition key<br />+  <code>RANGE</code> - sort key<br />The partition key of an item is also known as its <i>hash attribute</i>. The term \"hash attribute\" derives from DynamoDB's usage of an internal hash function to evenly distribute data items across partitions, based on their partition key values.<br />The sort key of an item is also known as its <i>range attribute</i>. The term \"range attribute\" derives from the way DynamoDB stores items with the same partition key physically close together, in sorted order by the sort key value.</details>",
        "children": [
          {
            "name": "key_type",
            "type": "string",
            "description": "<details><summary>The role that this key attribute will assume:</summary>+  <code>HASH</code> - partition key<br />+  <code>RANGE</code> - sort key<br />The partition key of an item is also known as its <i>hash attribute</i>. The term \"hash attribute\" derives from DynamoDB's usage of an internal hash function to evenly distribute data items across partitions, based on their partition key values.<br />The sort key of an item is also known as its <i>range attribute</i>. The term \"range attribute\" derives from the way DynamoDB stores items with the same partition key physically close together, in sorted order by the sort key value.</details>"
          },
          {
            "name": "attribute_name",
            "type": "string",
            "description": "The name of a key attribute."
          }
        ]
      }
    ]
  },
  {
    "name": "arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "stream_arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "deletion_protection_enabled",
    "type": "boolean",
    "description": "Determines if a table is protected from deletion. When enabled, the table cannot be deleted by any user or process. This setting is disabled by default. For more information, see <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithTables.Basics.html#WorkingWithTables.Basics.DeletionProtection\">Using deletion protection</a> in the <i>Developer Guide</i>."
  },
  {
    "name": "table_class",
    "type": "string",
    "description": "The table class of the new table. Valid values are <code>STANDARD</code> and <code>STANDARD_INFREQUENT_ACCESS</code>."
  },
  {
    "name": "tags",
    "type": "array",
    "description": "<details><summary>An array of key-value pairs to apply to this resource.</summary>For more information, see <a href=\"https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-resource-tags.html\">Tag</a>.</details>",
    "children": [
      {
        "name": "value",
        "type": "string",
        "description": "The value of the tag. Tag values are case-sensitive and can be null."
      },
      {
        "name": "key",
        "type": "string",
        "description": "The key of the tag. Tag keys are case sensitive. Each DynamoDB table can only have up to one tag with the same key. If you try to add an existing tag (same key), the existing tag value will be updated to the new value."
      }
    ]
  },
  {
    "name": "time_to_live_specification",
    "type": "object",
    "description": "<details><summary>Specifies the Time to Live (TTL) settings for the table.</summary>For detailed information about the limits in DynamoDB, see <a href=\"https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Limits.html\">Limits in Amazon DynamoDB</a> in the Amazon DynamoDB Developer Guide.</details>",
    "children": [
      {
        "name": "enabled",
        "type": "boolean",
        "description": "Indicates whether TTL is to be enabled (true) or disabled (false) on the table."
      },
      {
        "name": "attribute_name",
        "type": "string",
        "description": "<details><summary>The name of the TTL attribute used to store the expiration time for items in the table.</summary>+  The <code>AttributeName</code> property is required when enabling the TTL, or when TTL is already enabled.<br />+  To update this property, you must first disable TTL and then enable TTL with the new attribute name.</details>"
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
    "name": "table_name",
    "type": "string",
    "description": "<details><summary>A name for the table. If you don't specify a name, CFNlong generates a unique physical ID and uses that ID for the table name. For more information, see <a href=\"https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-name.html\">Name Type</a>.</summary>If you specify a name, you cannot perform updates that require replacement of this resource. You can perform updates that require no or some interruption. If you must replace the resource, specify a new name.</details>"
  },
  {
    "name": "region",
    "type": "string",
    "description": "AWS region."
  }
]} />
</TabItem>
</Tabs>

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-dynamodb-table.html"><code>AWS::DynamoDB::Table</code></a>.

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
    <td><code>tables</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="KeySchema, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>tables</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>tables</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>tables_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>tables</code></td>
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

Gets all properties from an individual <code>table</code>.
```sql
SELECT
  region,
  on_demand_throughput,
  sse_specification,
  kinesis_stream_specification,
  stream_specification,
  contributor_insights_specification,
  import_source_specification,
  point_in_time_recovery_specification,
  provisioned_throughput,
  warm_throughput,
  table_name,
  attribute_definitions,
  billing_mode,
  global_secondary_indexes,
  resource_policy,
  key_schema,
  local_secondary_indexes,
  arn,
  stream_arn,
  deletion_protection_enabled,
  table_class,
  tags,
  time_to_live_specification
FROM awscc.dynamodb.tables
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ table_name }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>tables</code> in a region.
```sql
SELECT
  region,
  table_name
FROM awscc.dynamodb.tables_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>table</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.dynamodb.tables (
  KeySchema,
  region
)
SELECT
  '{{ key_schema }}',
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
INSERT INTO awscc.dynamodb.tables (
  OnDemandThroughput,
  SSESpecification,
  KinesisStreamSpecification,
  StreamSpecification,
  ContributorInsightsSpecification,
  ImportSourceSpecification,
  PointInTimeRecoverySpecification,
  ProvisionedThroughput,
  WarmThroughput,
  TableName,
  AttributeDefinitions,
  BillingMode,
  GlobalSecondaryIndexes,
  ResourcePolicy,
  KeySchema,
  LocalSecondaryIndexes,
  DeletionProtectionEnabled,
  TableClass,
  Tags,
  TimeToLiveSpecification,
  region
)
SELECT
  '{{ on_demand_throughput }}',
  '{{ sse_specification }}',
  '{{ kinesis_stream_specification }}',
  '{{ stream_specification }}',
  '{{ contributor_insights_specification }}',
  '{{ import_source_specification }}',
  '{{ point_in_time_recovery_specification }}',
  '{{ provisioned_throughput }}',
  '{{ warm_throughput }}',
  '{{ table_name }}',
  '{{ attribute_definitions }}',
  '{{ billing_mode }}',
  '{{ global_secondary_indexes }}',
  '{{ resource_policy }}',
  '{{ key_schema }}',
  '{{ local_secondary_indexes }}',
  '{{ deletion_protection_enabled }}',
  '{{ table_class }}',
  '{{ tags }}',
  '{{ time_to_live_specification }}',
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
  - name: table
    props:
      - name: on_demand_throughput
        value:
          max_read_request_units: '{{ max_read_request_units }}'
          max_write_request_units: '{{ max_write_request_units }}'
      - name: sse_specification
        value:
          sse_enabled: '{{ sse_enabled }}'
          sse_type: '{{ sse_type }}'
          kms_master_key_id: '{{ kms_master_key_id }}'
      - name: kinesis_stream_specification
        value:
          approximate_creation_date_time_precision: '{{ approximate_creation_date_time_precision }}'
          stream_arn: '{{ stream_arn }}'
      - name: stream_specification
        value:
          stream_view_type: '{{ stream_view_type }}'
          resource_policy:
            policy_document: {}
      - name: contributor_insights_specification
        value:
          mode: '{{ mode }}'
          enabled: '{{ enabled }}'
      - name: import_source_specification
        value:
          s3_bucket_source:
            s3_bucket: '{{ s3_bucket }}'
            s3_key_prefix: '{{ s3_key_prefix }}'
            s3_bucket_owner: '{{ s3_bucket_owner }}'
          input_format: '{{ input_format }}'
          input_format_options:
            csv:
              delimiter: '{{ delimiter }}'
              header_list:
                - '{{ header_list[0] }}'
          input_compression_type: '{{ input_compression_type }}'
      - name: point_in_time_recovery_specification
        value:
          point_in_time_recovery_enabled: '{{ point_in_time_recovery_enabled }}'
          recovery_period_in_days: '{{ recovery_period_in_days }}'
      - name: provisioned_throughput
        value:
          write_capacity_units: '{{ write_capacity_units }}'
          read_capacity_units: '{{ read_capacity_units }}'
      - name: warm_throughput
        value:
          read_units_per_second: '{{ read_units_per_second }}'
          write_units_per_second: '{{ write_units_per_second }}'
      - name: table_name
        value: '{{ table_name }}'
      - name: attribute_definitions
        value:
          - attribute_type: '{{ attribute_type }}'
            attribute_name: '{{ attribute_name }}'
      - name: billing_mode
        value: '{{ billing_mode }}'
      - name: global_secondary_indexes
        value:
          - index_name: '{{ index_name }}'
            on_demand_throughput: null
            contributor_insights_specification: null
            projection:
              non_key_attributes:
                - '{{ non_key_attributes[0] }}'
              projection_type: '{{ projection_type }}'
            provisioned_throughput: null
            key_schema:
              - key_type: '{{ key_type }}'
                attribute_name: '{{ attribute_name }}'
            warm_throughput: null
      - name: resource_policy
        value: null
      - name: key_schema
        value: null
      - name: local_secondary_indexes
        value:
          - index_name: '{{ index_name }}'
            projection: null
            key_schema:
              - null
      - name: deletion_protection_enabled
        value: '{{ deletion_protection_enabled }}'
      - name: table_class
        value: '{{ table_class }}'
      - name: tags
        value:
          - value: '{{ value }}'
            key: '{{ key }}'
      - name: time_to_live_specification
        value:
          enabled: '{{ enabled }}'
          attribute_name: '{{ attribute_name }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>table</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.dynamodb.tables
SET PatchDocument = string('{{ {
    "OnDemandThroughput": on_demand_throughput,
    "SSESpecification": sse_specification,
    "KinesisStreamSpecification": kinesis_stream_specification,
    "StreamSpecification": stream_specification,
    "ContributorInsightsSpecification": contributor_insights_specification,
    "PointInTimeRecoverySpecification": point_in_time_recovery_specification,
    "ProvisionedThroughput": provisioned_throughput,
    "WarmThroughput": warm_throughput,
    "AttributeDefinitions": attribute_definitions,
    "BillingMode": billing_mode,
    "GlobalSecondaryIndexes": global_secondary_indexes,
    "ResourcePolicy": resource_policy,
    "KeySchema": key_schema,
    "LocalSecondaryIndexes": local_secondary_indexes,
    "DeletionProtectionEnabled": deletion_protection_enabled,
    "TableClass": table_class,
    "Tags": tags,
    "TimeToLiveSpecification": time_to_live_specification
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ table_name }}'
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
DELETE FROM awscc.dynamodb.tables
WHERE
  Identifier = '{{ table_name }}' AND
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

To operate on the <code>tables</code> resource, the following permissions are required:

<Tabs
    defaultValue="read"
    values={[
      { label: 'Read', value: 'read', },
      { label: 'Create', value: 'create', },
      { label: 'Update', value: 'update', },
      { label: 'List', value: 'list', },
      { label: 'Delete', value: 'delete', },
    ]
}>
<TabItem value="read">

```json
dynamodb:DescribeTable,
dynamodb:DescribeContinuousBackups,
dynamodb:DescribeContributorInsights,
dynamodb:DescribeKinesisStreamingDestination,
dynamodb:ListTagsOfResource,
dynamodb:GetResourcePolicy
```

</TabItem>
<TabItem value="create">

```json
dynamodb:CreateTable,
dynamodb:DescribeImport,
dynamodb:DescribeTable,
dynamodb:DescribeTimeToLive,
dynamodb:UpdateTimeToLive,
dynamodb:UpdateContributorInsights,
dynamodb:UpdateContinuousBackups,
dynamodb:DescribeContinuousBackups,
dynamodb:DescribeContributorInsights,
dynamodb:EnableKinesisStreamingDestination,
dynamodb:DisableKinesisStreamingDestination,
dynamodb:DescribeKinesisStreamingDestination,
dynamodb:ImportTable,
dynamodb:ListTagsOfResource,
dynamodb:TagResource,
dynamodb:UpdateTable,
dynamodb:GetResourcePolicy,
dynamodb:PutResourcePolicy,
kinesis:DescribeStream,
kinesis:PutRecords,
iam:CreateServiceLinkedRole,
kms:CreateGrant,
kms:Decrypt,
kms:DescribeKey,
kms:ListAliases,
kms:Encrypt,
kms:RevokeGrant,
logs:CreateLogGroup,
logs:CreateLogStream,
logs:DescribeLogGroups,
logs:DescribeLogStreams,
logs:PutLogEvents,
logs:PutRetentionPolicy,
s3:GetObject,
s3:GetObjectMetadata,
s3:ListBucket
```

</TabItem>
<TabItem value="update">

```json
dynamodb:UpdateTable,
dynamodb:DescribeTable,
dynamodb:DescribeTimeToLive,
dynamodb:UpdateTimeToLive,
dynamodb:UpdateContinuousBackups,
dynamodb:UpdateContributorInsights,
dynamodb:UpdateKinesisStreamingDestination,
dynamodb:DescribeContinuousBackups,
dynamodb:DescribeKinesisStreamingDestination,
dynamodb:ListTagsOfResource,
dynamodb:TagResource,
dynamodb:UntagResource,
dynamodb:DescribeContributorInsights,
dynamodb:EnableKinesisStreamingDestination,
dynamodb:DisableKinesisStreamingDestination,
dynamodb:GetResourcePolicy,
dynamodb:PutResourcePolicy,
dynamodb:DeleteResourcePolicy,
kinesis:DescribeStream,
kinesis:PutRecords,
iam:CreateServiceLinkedRole,
kms:CreateGrant,
kms:DescribeKey,
kms:ListAliases,
kms:RevokeGrant
```

</TabItem>
<TabItem value="list">

```json
dynamodb:ListTables
```

</TabItem>
<TabItem value="delete">

```json
dynamodb:DeleteTable,
dynamodb:DescribeTable
```

</TabItem>
</Tabs>