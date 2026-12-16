---
title: data_sources
hide_title: false
hide_table_of_contents: false
keywords:
  - data_sources
  - quicksight
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the data_sources resource in the awscc quicksight service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets a <code>data_source</code> resource or lists <code>data_sources</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>data_sources</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of the AWS::QuickSight::DataSource Resource Type.</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.quicksight.data_sources" /></td></tr>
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
    "name": "status",
    "type": "string",
    "description": ""
  },
  {
    "name": "created_time",
    "type": "string",
    "description": "<p>The time that this data source was created.</p>"
  },
  {
    "name": "error_info",
    "type": "object",
    "description": "<p>Error information for the data source creation or update.</p>",
    "children": [
      {
        "name": "type",
        "type": "string",
        "description": ""
      },
      {
        "name": "message",
        "type": "string",
        "description": "<p>Error message.</p>"
      }
    ]
  },
  {
    "name": "last_updated_time",
    "type": "string",
    "description": "<p>The last time that this data source was updated.</p>"
  },
  {
    "name": "folder_arns",
    "type": "array",
    "description": ""
  },
  {
    "name": "name",
    "type": "string",
    "description": ""
  },
  {
    "name": "data_source_parameters",
    "type": "object",
    "description": "<details><summary><p>The parameters that Amazon QuickSight uses to connect to your underlying data source.</summary>This is a variant type structure. For this structure to be valid, only one of the<br />attributes can be non-null.</p></details>",
    "children": [
      {
        "name": "aurora_postgre_sql_parameters",
        "type": "object",
        "description": "<p>Parameters for Amazon Aurora PostgreSQL-Compatible Edition.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>The port that Amazon Aurora PostgreSQL is listening on.</p>"
          },
          {
            "name": "database",
            "type": "string",
            "description": "<p>The Amazon Aurora PostgreSQL database to connect to.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>The Amazon Aurora PostgreSQL-Compatible host to connect to.</p>"
          }
        ]
      },
      {
        "name": "teradata_parameters",
        "type": "object",
        "description": "<p>The parameters for Teradata.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>Port.</p>"
          },
          {
            "name": "database",
            "type": "string",
            "description": "<p>Database.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>Host.</p>"
          }
        ]
      },
      {
        "name": "rds_parameters",
        "type": "object",
        "description": "<p>The parameters for Amazon RDS.</p>",
        "children": [
          {
            "name": "instance_id",
            "type": "string",
            "description": "<p>Instance ID.</p>"
          },
          {
            "name": "database",
            "type": "string",
            "description": "<p>Database.</p>"
          }
        ]
      },
      {
        "name": "athena_parameters",
        "type": "object",
        "description": "<p>Parameters for Amazon Athena.</p>",
        "children": [
          {
            "name": "work_group",
            "type": "string",
            "description": "<p>The workgroup that Amazon Athena uses.</p>"
          },
          {
            "name": "identity_center_configuration",
            "type": "object",
            "description": "<p>The parameters for an IAM Identity Center configuration.</p>",
            "children": [
              {
                "name": "enable_identity_propagation",
                "type": "boolean",
                "description": "<p>A Boolean option that controls whether Trusted Identity Propagation should be used.</p>"
              }
            ]
          },
          {
            "name": "role_arn",
            "type": "string",
            "description": "<p>Use the <code>RoleArn</code> structure to override an account-wide role for a specific Athena data source. For example, say an account administrator has turned off all Athena access with an account-wide role. The administrator can then use <code>RoleArn</code> to bypass the account-wide role and allow Athena access for the single Athena data source that is specified in the structure, even if the account-wide role forbidding Athena access is still active.</p>"
          }
        ]
      },
      {
        "name": "spark_parameters",
        "type": "object",
        "description": "<p>The parameters for Spark.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>Port.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>Host.</p>"
          }
        ]
      },
      {
        "name": "maria_db_parameters",
        "type": "object",
        "description": "<p>The parameters for MariaDB.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>Port.</p>"
          },
          {
            "name": "database",
            "type": "string",
            "description": "<p>Database.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>Host.</p>"
          }
        ]
      },
      {
        "name": "oracle_parameters",
        "type": "object",
        "description": "<p>The parameters for Oracle.</p>",
        "children": [
          {
            "name": "use_service_name",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "port",
            "type": "number",
            "description": "<p>The port.</p>"
          },
          {
            "name": "database",
            "type": "string",
            "description": "<p>The database.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>An Oracle host.</p>"
          }
        ]
      },
      {
        "name": "presto_parameters",
        "type": "object",
        "description": "<p>The parameters for Presto.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>Port.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>Host.</p>"
          },
          {
            "name": "catalog",
            "type": "string",
            "description": "<p>Catalog.</p>"
          }
        ]
      },
      {
        "name": "starburst_parameters",
        "type": "object",
        "description": "<p>The parameters that are required to connect to a Starburst data source.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>The port for the Starburst data source.</p>"
          },
          {
            "name": "database_access_control_role",
            "type": "string",
            "description": ""
          },
          {
            "name": "product_type",
            "type": "string",
            "description": ""
          },
          {
            "name": "oauth_parameters",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "token_provider_url",
                "type": "string",
                "description": ""
              },
              {
                "name": "oauth_scope",
                "type": "string",
                "description": ""
              },
              {
                "name": "identity_provider_vpc_connection_properties",
                "type": "object",
                "description": "<p>VPC connection properties.</p>"
              },
              {
                "name": "identity_provider_resource_uri",
                "type": "string",
                "description": ""
              }
            ]
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>The host name of the Starburst data source.</p>"
          },
          {
            "name": "catalog",
            "type": "string",
            "description": "<p>The catalog name for the Starburst data source.</p>"
          },
          {
            "name": "authentication_type",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "redshift_parameters",
        "type": "object",
        "description": "<details><summary><p>The parameters for Amazon Redshift. The <code>ClusterId</code> field can be blank if</summary><code>Host</code> and <code>Port</code> are both set. The <code>Host</code> and <code>Port</code> fields can be blank if the <code>ClusterId</code> field is set.</p></details>",
        "children": [
          {
            "name": "iam_parameters",
            "type": "object",
            "description": "<details><summary><p>A structure that grants Amazon QuickSight access to your cluster and make a call to the <code>redshift:GetClusterCredentials</code> API. For more information on the <code>redshift:GetClusterCredentials</code> API, see <a href=\"https://docs.aws.amazon.com/redshift/latest/APIReference/API_GetClusterCredentials.html\"></summary><code>GetClusterCredentials</code><br /></a>.</p></details>",
            "children": [
              {
                "name": "auto_create_database_user",
                "type": "boolean",
                "description": "<p>Automatically creates a database user. If your database doesn't have a <code>DatabaseUser</code>, set this parameter to <code>True</code>. If there is no <code>DatabaseUser</code>, Amazon QuickSight can't connect to your cluster. The <code>RoleArn</code> that you use for this operation must grant access to <code>redshift:CreateClusterUser</code> to successfully create the user.</p>"
              },
              {
                "name": "database_user",
                "type": "string",
                "description": "<p>The user whose permissions and group memberships will be used by Amazon QuickSight to access the cluster. If this user already exists in your database, Amazon QuickSight is granted the same permissions that the user has. If the user doesn't exist, set the value of <code>AutoCreateDatabaseUser</code> to <code>True</code> to create a new user with PUBLIC permissions.</p>"
              },
              {
                "name": "role_arn",
                "type": "string",
                "description": "<p>Use the <code>RoleArn</code> structure to allow Amazon QuickSight to call <code>redshift:GetClusterCredentials</code> on your cluster. The calling principal must have <code>iam:PassRole</code> access to pass the role to Amazon QuickSight. The role's trust policy must allow the Amazon QuickSight service principal to assume the role.</p>"
              },
              {
                "name": "database_groups",
                "type": "array",
                "description": "<p>A list of groups whose permissions will be granted to Amazon QuickSight to access the cluster. These permissions are combined with the permissions granted to Amazon QuickSight by the <code>DatabaseUser</code>. If you choose to include this parameter, the <code>RoleArn</code> must grant access to <code>redshift:JoinGroup</code>.</p>"
              }
            ]
          },
          {
            "name": "cluster_id",
            "type": "string",
            "description": "<details><summary><p>Cluster ID. This field can be blank if the <code>Host</code> and <code>Port</code> are</summary>provided.</p></details>"
          },
          {
            "name": "port",
            "type": "number",
            "description": "<p>Port. This field can be blank if the <code>ClusterId</code> is provided.</p>"
          },
          {
            "name": "database",
            "type": "string",
            "description": "<p>Database.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>Host. This field can be blank if <code>ClusterId</code> is provided.</p>"
          },
          {
            "name": "identity_center_configuration",
            "type": "object",
            "description": "<p>The parameters for an IAM Identity Center configuration.</p>",
            "children": [
              {
                "name": "enable_identity_propagation",
                "type": "boolean",
                "description": "<p>A Boolean option that controls whether Trusted Identity Propagation should be used.</p>"
              }
            ]
          }
        ]
      },
      {
        "name": "my_sql_parameters",
        "type": "object",
        "description": "<p>The parameters for MySQL.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>Port.</p>"
          },
          {
            "name": "database",
            "type": "string",
            "description": "<p>Database.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>Host.</p>"
          }
        ]
      },
      {
        "name": "sql_server_parameters",
        "type": "object",
        "description": "<p>The parameters for SQL Server.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>Port.</p>"
          },
          {
            "name": "database",
            "type": "string",
            "description": "<p>Database.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>Host.</p>"
          }
        ]
      },
      {
        "name": "snowflake_parameters",
        "type": "object",
        "description": "<p>The parameters for Snowflake.</p>",
        "children": [
          {
            "name": "warehouse",
            "type": "string",
            "description": "<p>Warehouse.</p>"
          },
          {
            "name": "database_access_control_role",
            "type": "string",
            "description": ""
          },
          {
            "name": "database",
            "type": "string",
            "description": "<p>Database.</p>"
          },
          {
            "name": "oauth_parameters",
            "type": "object",
            "description": "",
            "children": [
              {
                "name": "token_provider_url",
                "type": "string",
                "description": ""
              },
              {
                "name": "oauth_scope",
                "type": "string",
                "description": ""
              },
              {
                "name": "identity_provider_vpc_connection_properties",
                "type": "object",
                "description": "<p>VPC connection properties.</p>"
              },
              {
                "name": "identity_provider_resource_uri",
                "type": "string",
                "description": ""
              }
            ]
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>Host.</p>"
          },
          {
            "name": "authentication_type",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "amazon_elasticsearch_parameters",
        "type": "object",
        "description": "<p>The parameters for OpenSearch.</p>",
        "children": [
          {
            "name": "domain",
            "type": "string",
            "description": "<p>The OpenSearch domain.</p>"
          }
        ]
      },
      {
        "name": "amazon_open_search_parameters",
        "type": "object",
        "description": "<p>The parameters for OpenSearch.</p>",
        "children": [
          {
            "name": "domain",
            "type": "string",
            "description": "<p>The OpenSearch domain.</p>"
          }
        ]
      },
      {
        "name": "postgre_sql_parameters",
        "type": "object",
        "description": "<p>The parameters for PostgreSQL.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>Port.</p>"
          },
          {
            "name": "database",
            "type": "string",
            "description": "<p>Database.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>Host.</p>"
          }
        ]
      },
      {
        "name": "aurora_parameters",
        "type": "object",
        "description": "<p>Parameters for Amazon Aurora.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>Port.</p>"
          },
          {
            "name": "database",
            "type": "string",
            "description": "<p>Database.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>Host.</p>"
          }
        ]
      },
      {
        "name": "s3_parameters",
        "type": "object",
        "description": "<p>The parameters for S3.</p>",
        "children": [
          {
            "name": "manifest_file_location",
            "type": "object",
            "description": "<p>Amazon S3 manifest file location.</p>",
            "children": [
              {
                "name": "bucket",
                "type": "string",
                "description": "<p>Amazon S3 bucket.</p>"
              },
              {
                "name": "key",
                "type": "string",
                "description": "<p>Amazon S3 key that identifies an object.</p>"
              }
            ]
          },
          {
            "name": "role_arn",
            "type": "string",
            "description": "<p>Use the <code>RoleArn</code> structure to override an account-wide role for a specific S3 data source. For example, say an account administrator has turned off all S3 access with an account-wide role. The administrator can then use <code>RoleArn</code> to bypass the account-wide role and allow S3 access for the single S3 data source that is specified in the structure, even if the account-wide role forbidding S3 access is still active.</p>"
          }
        ]
      },
      {
        "name": "trino_parameters",
        "type": "object",
        "description": "<p>The parameters that are required to connect to a Trino data source.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>The port for the Trino data source.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>The host name of the Trino data source.</p>"
          },
          {
            "name": "catalog",
            "type": "string",
            "description": "<p>The catalog name for the Trino data source.</p>"
          }
        ]
      },
      {
        "name": "databricks_parameters",
        "type": "object",
        "description": "<p>The parameters that are required to connect to a Databricks data source.</p>",
        "children": [
          {
            "name": "port",
            "type": "number",
            "description": "<p>The port for the Databricks data source.</p>"
          },
          {
            "name": "host",
            "type": "string",
            "description": "<p>The host name of the Databricks data source.</p>"
          },
          {
            "name": "sql_endpoint_path",
            "type": "string",
            "description": "<p>The HTTP path of the Databricks data source.</p>"
          }
        ]
      }
    ]
  },
  {
    "name": "type",
    "type": "string",
    "description": ""
  },
  {
    "name": "vpc_connection_properties",
    "type": "object",
    "description": "<p>VPC connection properties.</p>",
    "children": [
      {
        "name": "vpc_connection_arn",
        "type": "string",
        "description": "<p>The Amazon Resource Name (ARN) for the VPC connection.</p>"
      }
    ]
  },
  {
    "name": "alternate_data_source_parameters",
    "type": "array",
    "description": "<details><summary><p>A set of alternate data source parameters that you want to share for the credentials</summary>stored with this data source. The credentials are applied in tandem with the data source<br />parameters when you copy a data source by using a create or update request. The API<br />operation compares the <code>DataSourceParameters</code> structure that's in the request<br />with the structures in the <code>AlternateDataSourceParameters</code> allow list. If the<br />structures are an exact match, the request is allowed to use the credentials from this<br />existing data source. If the <code>AlternateDataSourceParameters</code> list is null,<br />the <code>Credentials</code> originally used with this <code>DataSourceParameters</code><br />are automatically allowed.</p></details>"
  },
  {
    "name": "aws_account_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "permissions",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "actions",
        "type": "array",
        "description": "<p>The IAM action to grant or revoke permissions on.</p>"
      },
      {
        "name": "resource",
        "type": "string",
        "description": ""
      },
      {
        "name": "principal",
        "type": "string",
        "description": "<details><summary><p>The Amazon Resource Name (ARN) of the principal. This can be one of the</summary>following:</p><br /><ul><li><br /><p>The ARN of an Amazon QuickSight user or group associated with a data source or dataset. (This is common.)</p><br /></li><br /><li><br /><p>The ARN of an Amazon QuickSight user, group, or namespace associated with an analysis, dashboard, template, or theme. (This is common.)</p><br /></li><br /><li><br /><p>The ARN of an Amazon Web Services account root: This is an IAM ARN rather than a QuickSight<br />ARN. Use this option only to share resources (templates) across Amazon Web Services accounts.<br />(This is less common.) </p><br /></li><br /></ul></details>"
      }
    ]
  },
  {
    "name": "arn",
    "type": "string",
    "description": "<p>The Amazon Resource Name (ARN) of the data source.</p>"
  },
  {
    "name": "ssl_properties",
    "type": "object",
    "description": "<details><summary><p>Secure Socket Layer (SSL) properties that apply when Amazon QuickSight connects to your</summary>underlying data source.</p></details>",
    "children": [
      {
        "name": "disable_ssl",
        "type": "boolean",
        "description": "<p>A Boolean option to control whether SSL should be disabled.</p>"
      }
    ]
  },
  {
    "name": "credentials",
    "type": "object",
    "description": "<details><summary><p>Data source credentials. This is a variant type structure. For this structure to be</summary>valid, only one of the attributes can be non-null.</p></details>",
    "children": [
      {
        "name": "secret_arn",
        "type": "string",
        "description": "<p>The Amazon Resource Name (ARN) of the secret associated with the data source in Amazon Secrets Manager.</p>"
      },
      {
        "name": "copy_source_arn",
        "type": "string",
        "description": "<details><summary><p>The Amazon Resource Name (ARN) of a data source that has the credential pair that you</summary>want to use. When <code>CopySourceArn</code> is not null, the credential pair from the<br />data source in the ARN is used as the credentials for the<br /><code>DataSourceCredentials</code> structure.</p></details>"
      },
      {
        "name": "credential_pair",
        "type": "object",
        "description": "<p>The combination of user name and password that are used as credentials.</p>",
        "children": [
          {
            "name": "alternate_data_source_parameters",
            "type": "array",
            "description": "<details><summary><p>A set of alternate data source parameters that you want to share for these</summary>credentials. The credentials are applied in tandem with the data source parameters when<br />you copy a data source by using a create or update request. The API operation compares<br />the <code>DataSourceParameters</code> structure that's in the request with the<br />structures in the <code>AlternateDataSourceParameters</code> allow list. If the<br />structures are an exact match, the request is allowed to use the new data source with<br />the existing credentials. If the <code>AlternateDataSourceParameters</code> list is<br />null, the <code>DataSourceParameters</code> originally used with these<br /><code>Credentials</code> is automatically allowed.</p></details>"
          },
          {
            "name": "username",
            "type": "string",
            "description": "<p>User name.</p>"
          },
          {
            "name": "password",
            "type": "string",
            "description": "<p>Password.</p>"
          }
        ]
      }
    ]
  },
  {
    "name": "data_source_id",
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
        "description": "<p>Tag key.</p>"
      },
      {
        "name": "value",
        "type": "string",
        "description": "<p>Tag value.</p>"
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
    "name": "aws_account_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "data_source_id",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-quicksight-datasource.html"><code>AWS::QuickSight::DataSource</code></a>.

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
    <td><code>data_sources</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="Name, Type, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>data_sources</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>data_sources</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>data_sources_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>data_sources</code></td>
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

Gets all properties from an individual <code>data_source</code>.
```sql
SELECT
  region,
  status,
  created_time,
  error_info,
  last_updated_time,
  folder_arns,
  name,
  data_source_parameters,
  type,
  vpc_connection_properties,
  alternate_data_source_parameters,
  aws_account_id,
  permissions,
  arn,
  ssl_properties,
  credentials,
  data_source_id,
  tags
FROM awscc.quicksight.data_sources
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ aws_account_id }}|{{ data_source_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>data_sources</code> in a region.
```sql
SELECT
  region,
  aws_account_id,
  data_source_id
FROM awscc.quicksight.data_sources_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>data_source</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.quicksight.data_sources (
  Name,
  Type,
  region
)
SELECT
  '{{ name }}',
  '{{ type }}',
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
INSERT INTO awscc.quicksight.data_sources (
  ErrorInfo,
  FolderArns,
  Name,
  DataSourceParameters,
  Type,
  VpcConnectionProperties,
  AlternateDataSourceParameters,
  AwsAccountId,
  Permissions,
  SslProperties,
  Credentials,
  DataSourceId,
  Tags,
  region
)
SELECT
  '{{ error_info }}',
  '{{ folder_arns }}',
  '{{ name }}',
  '{{ data_source_parameters }}',
  '{{ type }}',
  '{{ vpc_connection_properties }}',
  '{{ alternate_data_source_parameters }}',
  '{{ aws_account_id }}',
  '{{ permissions }}',
  '{{ ssl_properties }}',
  '{{ credentials }}',
  '{{ data_source_id }}',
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
  - name: data_source
    props:
      - name: error_info
        value:
          type: '{{ type }}'
          message: '{{ message }}'
      - name: folder_arns
        value:
          - '{{ folder_arns[0] }}'
      - name: name
        value: '{{ name }}'
      - name: data_source_parameters
        value:
          aurora_postgre_sql_parameters:
            port: null
            database: '{{ database }}'
            host: '{{ host }}'
          teradata_parameters:
            port: null
            database: '{{ database }}'
            host: '{{ host }}'
          rds_parameters:
            instance_id: '{{ instance_id }}'
            database: '{{ database }}'
          athena_parameters:
            work_group: '{{ work_group }}'
            identity_center_configuration:
              enable_identity_propagation: '{{ enable_identity_propagation }}'
            role_arn: '{{ role_arn }}'
          spark_parameters:
            port: null
            host: '{{ host }}'
          maria_db_parameters:
            port: null
            database: '{{ database }}'
            host: '{{ host }}'
          oracle_parameters:
            use_service_name: '{{ use_service_name }}'
            port: null
            database: '{{ database }}'
            host: '{{ host }}'
          presto_parameters:
            port: null
            host: '{{ host }}'
            catalog: '{{ catalog }}'
          starburst_parameters:
            port: null
            database_access_control_role: '{{ database_access_control_role }}'
            product_type: '{{ product_type }}'
            oauth_parameters:
              token_provider_url: '{{ token_provider_url }}'
              oauth_scope: '{{ oauth_scope }}'
              identity_provider_vpc_connection_properties:
                vpc_connection_arn: '{{ vpc_connection_arn }}'
              identity_provider_resource_uri: '{{ identity_provider_resource_uri }}'
            host: '{{ host }}'
            catalog: '{{ catalog }}'
            authentication_type: '{{ authentication_type }}'
          redshift_parameters:
            iam_parameters:
              auto_create_database_user: '{{ auto_create_database_user }}'
              database_user: '{{ database_user }}'
              role_arn: '{{ role_arn }}'
              database_groups:
                - '{{ database_groups[0] }}'
            cluster_id: '{{ cluster_id }}'
            port: null
            database: '{{ database }}'
            host: '{{ host }}'
            identity_center_configuration: null
          my_sql_parameters:
            port: null
            database: '{{ database }}'
            host: '{{ host }}'
          sql_server_parameters:
            port: null
            database: '{{ database }}'
            host: '{{ host }}'
          snowflake_parameters:
            warehouse: '{{ warehouse }}'
            database_access_control_role: '{{ database_access_control_role }}'
            database: '{{ database }}'
            oauth_parameters: null
            host: '{{ host }}'
            authentication_type: null
          amazon_elasticsearch_parameters:
            domain: '{{ domain }}'
          amazon_open_search_parameters:
            domain: '{{ domain }}'
          postgre_sql_parameters:
            port: null
            database: '{{ database }}'
            host: '{{ host }}'
          aurora_parameters:
            port: null
            database: '{{ database }}'
            host: '{{ host }}'
          s3_parameters:
            manifest_file_location:
              bucket: '{{ bucket }}'
              key: '{{ key }}'
            role_arn: '{{ role_arn }}'
          trino_parameters:
            port: null
            host: '{{ host }}'
            catalog: '{{ catalog }}'
          databricks_parameters:
            port: null
            host: '{{ host }}'
            sql_endpoint_path: '{{ sql_endpoint_path }}'
      - name: type
        value: '{{ type }}'
      - name: vpc_connection_properties
        value: null
      - name: alternate_data_source_parameters
        value:
          - null
      - name: aws_account_id
        value: '{{ aws_account_id }}'
      - name: permissions
        value:
          - actions:
              - '{{ actions[0] }}'
            resource: '{{ resource }}'
            principal: '{{ principal }}'
      - name: ssl_properties
        value:
          disable_ssl: '{{ disable_ssl }}'
      - name: credentials
        value:
          secret_arn: '{{ secret_arn }}'
          copy_source_arn: '{{ copy_source_arn }}'
          credential_pair:
            alternate_data_source_parameters:
              - null
            username: '{{ username }}'
            password: '{{ password }}'
      - name: data_source_id
        value: '{{ data_source_id }}'
      - name: tags
        value:
          - key: '{{ key }}'
            value: '{{ value }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>data_source</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.quicksight.data_sources
SET PatchDocument = string('{{ {
    "ErrorInfo": error_info,
    "FolderArns": folder_arns,
    "Name": name,
    "DataSourceParameters": data_source_parameters,
    "VpcConnectionProperties": vpc_connection_properties,
    "AlternateDataSourceParameters": alternate_data_source_parameters,
    "Permissions": permissions,
    "SslProperties": ssl_properties,
    "Credentials": credentials,
    "Tags": tags
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ aws_account_id }}|{{ data_source_id }}'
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
DELETE FROM awscc.quicksight.data_sources
WHERE
  Identifier = '{{ aws_account_id }}|{{ data_source_id }}' AND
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

To operate on the <code>data_sources</code> resource, the following permissions are required:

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
quicksight:DescribeDataSource,
quicksight:DescribeDataSourcePermissions,
quicksight:ListTagsForResource
```

</TabItem>
<TabItem value="create">

```json
quicksight:CreateDataSource,
quicksight:DescribeDataSource,
quicksight:DescribeDataSourcePermissions,
quicksight:TagResource,
quicksight:ListTagsForResource,
quicksight:CreateFolderMembership,
quicksight:DeleteFolderMembership,
quicksight:ListFoldersForResource
```

</TabItem>
<TabItem value="update">

```json
quicksight:DescribeDataSource,
quicksight:DescribeDataSourcePermissions,
quicksight:UpdateDataSource,
quicksight:UpdateDataSourcePermissions,
quicksight:CreateFolderMembership,
quicksight:DeleteFolderMembership,
quicksight:ListFoldersForResource,
quicksight:TagResource,
quicksight:UntagResource,
quicksight:ListTagsForResource
```

</TabItem>
<TabItem value="list">

```json
quicksight:DescribeDataSource,
quicksight:ListDataSources
```

</TabItem>
<TabItem value="delete">

```json
quicksight:DescribeDataSource,
quicksight:DescribeDataSourcePermissions,
quicksight:DeleteDataSource,
quicksight:ListTagsForResource
```

</TabItem>
</Tabs>