---
title: user_pools
hide_title: false
hide_table_of_contents: false
keywords:
  - user_pools
  - cognito
  - aws
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the user_pools resource in the awscc cognito service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CodeBlock from '@theme/CodeBlock';
import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes or gets an <code>user_pool</code> resource or lists <code>user_pools</code> in a region

## Overview
<table>
<tbody>
<tr><td><b>Name</b></td><td><code>user_pools</code></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Description</b></td><td>Definition of AWS::Cognito::UserPool Resource Type</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="awscc.cognito.user_pools" /></td></tr>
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
    "name": "user_pool_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "policies",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "password_policy",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "minimum_length",
            "type": "integer",
            "description": ""
          },
          {
            "name": "require_lowercase",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "require_numbers",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "require_symbols",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "require_uppercase",
            "type": "boolean",
            "description": ""
          },
          {
            "name": "temporary_password_validity_days",
            "type": "integer",
            "description": ""
          },
          {
            "name": "password_history_size",
            "type": "integer",
            "description": ""
          }
        ]
      },
      {
        "name": "sign_in_policy",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "allowed_first_auth_factors",
            "type": "array",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "account_recovery_setting",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "recovery_mechanisms",
        "type": "array",
        "description": "",
        "children": [
          {
            "name": "name",
            "type": "string",
            "description": ""
          },
          {
            "name": "priority",
            "type": "integer",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "admin_create_user_config",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "allow_admin_create_user_only",
        "type": "boolean",
        "description": ""
      },
      {
        "name": "invite_message_template",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "email_message",
            "type": "string",
            "description": ""
          },
          {
            "name": "email_subject",
            "type": "string",
            "description": ""
          },
          {
            "name": "s_ms_message",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "unused_account_validity_days",
        "type": "integer",
        "description": ""
      }
    ]
  },
  {
    "name": "alias_attributes",
    "type": "array",
    "description": ""
  },
  {
    "name": "username_attributes",
    "type": "array",
    "description": ""
  },
  {
    "name": "auto_verified_attributes",
    "type": "array",
    "description": ""
  },
  {
    "name": "device_configuration",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "challenge_required_on_new_device",
        "type": "boolean",
        "description": ""
      },
      {
        "name": "device_only_remembered_on_user_prompt",
        "type": "boolean",
        "description": ""
      }
    ]
  },
  {
    "name": "email_configuration",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "reply_to_email_address",
        "type": "string",
        "description": ""
      },
      {
        "name": "source_arn",
        "type": "string",
        "description": ""
      },
      {
        "name": "from",
        "type": "string",
        "description": ""
      },
      {
        "name": "configuration_set",
        "type": "string",
        "description": ""
      },
      {
        "name": "email_sending_account",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "email_verification_message",
    "type": "string",
    "description": ""
  },
  {
    "name": "email_verification_subject",
    "type": "string",
    "description": ""
  },
  {
    "name": "deletion_protection",
    "type": "string",
    "description": ""
  },
  {
    "name": "lambda_config",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "create_auth_challenge",
        "type": "string",
        "description": ""
      },
      {
        "name": "custom_message",
        "type": "string",
        "description": ""
      },
      {
        "name": "define_auth_challenge",
        "type": "string",
        "description": ""
      },
      {
        "name": "post_authentication",
        "type": "string",
        "description": ""
      },
      {
        "name": "post_confirmation",
        "type": "string",
        "description": ""
      },
      {
        "name": "pre_authentication",
        "type": "string",
        "description": ""
      },
      {
        "name": "pre_sign_up",
        "type": "string",
        "description": ""
      },
      {
        "name": "verify_auth_challenge_response",
        "type": "string",
        "description": ""
      },
      {
        "name": "user_migration",
        "type": "string",
        "description": ""
      },
      {
        "name": "pre_token_generation",
        "type": "string",
        "description": ""
      },
      {
        "name": "custom_email_sender",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "lambda_version",
            "type": "string",
            "description": ""
          },
          {
            "name": "lambda_arn",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "custom_sm_ssender",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "lambda_version",
            "type": "string",
            "description": ""
          },
          {
            "name": "lambda_arn",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "kms_key_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "pre_token_generation_config",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "lambda_version",
            "type": "string",
            "description": ""
          },
          {
            "name": "lambda_arn",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "mfa_configuration",
    "type": "string",
    "description": ""
  },
  {
    "name": "enabled_mfas",
    "type": "array",
    "description": ""
  },
  {
    "name": "sms_authentication_message",
    "type": "string",
    "description": ""
  },
  {
    "name": "email_authentication_message",
    "type": "string",
    "description": ""
  },
  {
    "name": "email_authentication_subject",
    "type": "string",
    "description": ""
  },
  {
    "name": "sms_configuration",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "external_id",
        "type": "string",
        "description": ""
      },
      {
        "name": "sns_caller_arn",
        "type": "string",
        "description": ""
      },
      {
        "name": "sns_region",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "sms_verification_message",
    "type": "string",
    "description": ""
  },
  {
    "name": "web_authn_relying_party_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "web_authn_user_verification",
    "type": "string",
    "description": ""
  },
  {
    "name": "schema",
    "type": "array",
    "description": "",
    "children": [
      {
        "name": "attribute_data_type",
        "type": "string",
        "description": ""
      },
      {
        "name": "developer_only_attribute",
        "type": "boolean",
        "description": ""
      },
      {
        "name": "mutable",
        "type": "boolean",
        "description": ""
      },
      {
        "name": "name",
        "type": "string",
        "description": ""
      },
      {
        "name": "number_attribute_constraints",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "max_value",
            "type": "string",
            "description": ""
          },
          {
            "name": "min_value",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "string_attribute_constraints",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "max_length",
            "type": "string",
            "description": ""
          },
          {
            "name": "min_length",
            "type": "string",
            "description": ""
          }
        ]
      },
      {
        "name": "required",
        "type": "boolean",
        "description": ""
      }
    ]
  },
  {
    "name": "username_configuration",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "case_sensitive",
        "type": "boolean",
        "description": ""
      }
    ]
  },
  {
    "name": "user_attribute_update_settings",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "attributes_require_verification_before_update",
        "type": "array",
        "description": ""
      }
    ]
  },
  {
    "name": "user_pool_tags",
    "type": "object",
    "description": ""
  },
  {
    "name": "verification_message_template",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "default_email_option",
        "type": "string",
        "description": ""
      },
      {
        "name": "email_message",
        "type": "string",
        "description": ""
      },
      {
        "name": "email_message_by_link",
        "type": "string",
        "description": ""
      },
      {
        "name": "email_subject",
        "type": "string",
        "description": ""
      },
      {
        "name": "email_subject_by_link",
        "type": "string",
        "description": ""
      },
      {
        "name": "sms_message",
        "type": "string",
        "description": ""
      }
    ]
  },
  {
    "name": "user_pool_add_ons",
    "type": "object",
    "description": "",
    "children": [
      {
        "name": "advanced_security_mode",
        "type": "string",
        "description": ""
      },
      {
        "name": "advanced_security_additional_flows",
        "type": "object",
        "description": "",
        "children": [
          {
            "name": "custom_auth_mode",
            "type": "string",
            "description": ""
          }
        ]
      }
    ]
  },
  {
    "name": "provider_name",
    "type": "string",
    "description": ""
  },
  {
    "name": "provider_url",
    "type": "string",
    "description": ""
  },
  {
    "name": "arn",
    "type": "string",
    "description": ""
  },
  {
    "name": "user_pool_id",
    "type": "string",
    "description": ""
  },
  {
    "name": "user_pool_tier",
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
<TabItem value="list">

<SchemaTable fields={[
  {
    "name": "user_pool_id",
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

For more information, see <a href="https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-cognito-userpool.html"><code>AWS::Cognito::UserPool</code></a>.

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
    <td><code>user_pools</code></td>
    <td><code>INSERT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="delete_resource" /></td>
    <td><code>user_pools</code></td>
    <td><code>DELETE</code></td>
    <td><CopyableCode code="Identifier, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="update_resource" /></td>
    <td><code>user_pools</code></td>
    <td><code>UPDATE</code></td>
    <td><CopyableCode code="Identifier, PatchDocument, region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="list_resources" /></td>
    <td><code>user_pools_list_only</code></td>
    <td><code>SELECT</code></td>
    <td><CopyableCode code="region" /></td>
  </tr>
  <tr>
    <td><CopyableCode code="get_resource" /></td>
    <td><code>user_pools</code></td>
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

Gets all properties from an individual <code>user_pool</code>.
```sql
SELECT
  region,
  user_pool_name,
  policies,
  account_recovery_setting,
  admin_create_user_config,
  alias_attributes,
  username_attributes,
  auto_verified_attributes,
  device_configuration,
  email_configuration,
  email_verification_message,
  email_verification_subject,
  deletion_protection,
  lambda_config,
  mfa_configuration,
  enabled_mfas,
  sms_authentication_message,
  email_authentication_message,
  email_authentication_subject,
  sms_configuration,
  sms_verification_message,
  web_authn_relying_party_id,
  web_authn_user_verification,
  schema,
  username_configuration,
  user_attribute_update_settings,
  user_pool_tags,
  verification_message_template,
  user_pool_add_ons,
  provider_name,
  provider_url,
  arn,
  user_pool_id,
  user_pool_tier
FROM awscc.cognito.user_pools
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ user_pool_id }}';
```
</TabItem>
<TabItem value="list">

Lists all <code>user_pools</code> in a region.
```sql
SELECT
  region,
  user_pool_id
FROM awscc.cognito.user_pools_list_only
WHERE
  region = '{{ region }}';
```
</TabItem>
</Tabs>

## `INSERT` example

Use the following StackQL query and manifest file to create a new <code>user_pool</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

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
INSERT INTO awscc.cognito.user_pools (
  UserPoolName,
  Policies,
  AccountRecoverySetting,
  AdminCreateUserConfig,
  AliasAttributes,
  UsernameAttributes,
  AutoVerifiedAttributes,
  DeviceConfiguration,
  EmailConfiguration,
  EmailVerificationMessage,
  EmailVerificationSubject,
  DeletionProtection,
  LambdaConfig,
  MfaConfiguration,
  EnabledMfas,
  SmsAuthenticationMessage,
  EmailAuthenticationMessage,
  EmailAuthenticationSubject,
  SmsConfiguration,
  SmsVerificationMessage,
  WebAuthnRelyingPartyID,
  WebAuthnUserVerification,
  Schema,
  UsernameConfiguration,
  UserAttributeUpdateSettings,
  UserPoolTags,
  VerificationMessageTemplate,
  UserPoolAddOns,
  UserPoolTier,
  region
)
SELECT
  '{{ user_pool_name }}',
  '{{ policies }}',
  '{{ account_recovery_setting }}',
  '{{ admin_create_user_config }}',
  '{{ alias_attributes }}',
  '{{ username_attributes }}',
  '{{ auto_verified_attributes }}',
  '{{ device_configuration }}',
  '{{ email_configuration }}',
  '{{ email_verification_message }}',
  '{{ email_verification_subject }}',
  '{{ deletion_protection }}',
  '{{ lambda_config }}',
  '{{ mfa_configuration }}',
  '{{ enabled_mfas }}',
  '{{ sms_authentication_message }}',
  '{{ email_authentication_message }}',
  '{{ email_authentication_subject }}',
  '{{ sms_configuration }}',
  '{{ sms_verification_message }}',
  '{{ web_authn_relying_party_id }}',
  '{{ web_authn_user_verification }}',
  '{{ schema }}',
  '{{ username_configuration }}',
  '{{ user_attribute_update_settings }}',
  '{{ user_pool_tags }}',
  '{{ verification_message_template }}',
  '{{ user_pool_add_ons }}',
  '{{ user_pool_tier }}',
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
INSERT INTO awscc.cognito.user_pools (
  UserPoolName,
  Policies,
  AccountRecoverySetting,
  AdminCreateUserConfig,
  AliasAttributes,
  UsernameAttributes,
  AutoVerifiedAttributes,
  DeviceConfiguration,
  EmailConfiguration,
  EmailVerificationMessage,
  EmailVerificationSubject,
  DeletionProtection,
  LambdaConfig,
  MfaConfiguration,
  EnabledMfas,
  SmsAuthenticationMessage,
  EmailAuthenticationMessage,
  EmailAuthenticationSubject,
  SmsConfiguration,
  SmsVerificationMessage,
  WebAuthnRelyingPartyID,
  WebAuthnUserVerification,
  Schema,
  UsernameConfiguration,
  UserAttributeUpdateSettings,
  UserPoolTags,
  VerificationMessageTemplate,
  UserPoolAddOns,
  UserPoolTier,
  region
)
SELECT
  '{{ user_pool_name }}',
  '{{ policies }}',
  '{{ account_recovery_setting }}',
  '{{ admin_create_user_config }}',
  '{{ alias_attributes }}',
  '{{ username_attributes }}',
  '{{ auto_verified_attributes }}',
  '{{ device_configuration }}',
  '{{ email_configuration }}',
  '{{ email_verification_message }}',
  '{{ email_verification_subject }}',
  '{{ deletion_protection }}',
  '{{ lambda_config }}',
  '{{ mfa_configuration }}',
  '{{ enabled_mfas }}',
  '{{ sms_authentication_message }}',
  '{{ email_authentication_message }}',
  '{{ email_authentication_subject }}',
  '{{ sms_configuration }}',
  '{{ sms_verification_message }}',
  '{{ web_authn_relying_party_id }}',
  '{{ web_authn_user_verification }}',
  '{{ schema }}',
  '{{ username_configuration }}',
  '{{ user_attribute_update_settings }}',
  '{{ user_pool_tags }}',
  '{{ verification_message_template }}',
  '{{ user_pool_add_ons }}',
  '{{ user_pool_tier }}',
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
  - name: user_pool
    props:
      - name: user_pool_name
        value: '{{ user_pool_name }}'
      - name: policies
        value:
          password_policy:
            minimum_length: '{{ minimum_length }}'
            require_lowercase: '{{ require_lowercase }}'
            require_numbers: '{{ require_numbers }}'
            require_symbols: '{{ require_symbols }}'
            require_uppercase: '{{ require_uppercase }}'
            temporary_password_validity_days: '{{ temporary_password_validity_days }}'
            password_history_size: '{{ password_history_size }}'
          sign_in_policy:
            allowed_first_auth_factors:
              - '{{ allowed_first_auth_factors[0] }}'
      - name: account_recovery_setting
        value:
          recovery_mechanisms:
            - name: '{{ name }}'
              priority: '{{ priority }}'
      - name: admin_create_user_config
        value:
          allow_admin_create_user_only: '{{ allow_admin_create_user_only }}'
          invite_message_template:
            email_message: '{{ email_message }}'
            email_subject: '{{ email_subject }}'
            s_ms_message: '{{ s_ms_message }}'
          unused_account_validity_days: '{{ unused_account_validity_days }}'
      - name: alias_attributes
        value:
          - '{{ alias_attributes[0] }}'
      - name: username_attributes
        value:
          - '{{ username_attributes[0] }}'
      - name: auto_verified_attributes
        value:
          - '{{ auto_verified_attributes[0] }}'
      - name: device_configuration
        value:
          challenge_required_on_new_device: '{{ challenge_required_on_new_device }}'
          device_only_remembered_on_user_prompt: '{{ device_only_remembered_on_user_prompt }}'
      - name: email_configuration
        value:
          reply_to_email_address: '{{ reply_to_email_address }}'
          source_arn: '{{ source_arn }}'
          from: '{{ from }}'
          configuration_set: '{{ configuration_set }}'
          email_sending_account: '{{ email_sending_account }}'
      - name: email_verification_message
        value: '{{ email_verification_message }}'
      - name: email_verification_subject
        value: '{{ email_verification_subject }}'
      - name: deletion_protection
        value: '{{ deletion_protection }}'
      - name: lambda_config
        value:
          create_auth_challenge: '{{ create_auth_challenge }}'
          custom_message: '{{ custom_message }}'
          define_auth_challenge: '{{ define_auth_challenge }}'
          post_authentication: '{{ post_authentication }}'
          post_confirmation: '{{ post_confirmation }}'
          pre_authentication: '{{ pre_authentication }}'
          pre_sign_up: '{{ pre_sign_up }}'
          verify_auth_challenge_response: '{{ verify_auth_challenge_response }}'
          user_migration: '{{ user_migration }}'
          pre_token_generation: '{{ pre_token_generation }}'
          custom_email_sender:
            lambda_version: '{{ lambda_version }}'
            lambda_arn: '{{ lambda_arn }}'
          custom_sm_ssender:
            lambda_version: '{{ lambda_version }}'
            lambda_arn: '{{ lambda_arn }}'
          kms_key_id: '{{ kms_key_id }}'
          pre_token_generation_config:
            lambda_version: '{{ lambda_version }}'
            lambda_arn: '{{ lambda_arn }}'
      - name: mfa_configuration
        value: '{{ mfa_configuration }}'
      - name: enabled_mfas
        value:
          - '{{ enabled_mfas[0] }}'
      - name: sms_authentication_message
        value: '{{ sms_authentication_message }}'
      - name: email_authentication_message
        value: '{{ email_authentication_message }}'
      - name: email_authentication_subject
        value: '{{ email_authentication_subject }}'
      - name: sms_configuration
        value:
          external_id: '{{ external_id }}'
          sns_caller_arn: '{{ sns_caller_arn }}'
          sns_region: '{{ sns_region }}'
      - name: sms_verification_message
        value: '{{ sms_verification_message }}'
      - name: web_authn_relying_party_id
        value: '{{ web_authn_relying_party_id }}'
      - name: web_authn_user_verification
        value: '{{ web_authn_user_verification }}'
      - name: schema
        value:
          - attribute_data_type: '{{ attribute_data_type }}'
            developer_only_attribute: '{{ developer_only_attribute }}'
            mutable: '{{ mutable }}'
            name: '{{ name }}'
            number_attribute_constraints:
              max_value: '{{ max_value }}'
              min_value: '{{ min_value }}'
            string_attribute_constraints:
              max_length: '{{ max_length }}'
              min_length: '{{ min_length }}'
            required: '{{ required }}'
      - name: username_configuration
        value:
          case_sensitive: '{{ case_sensitive }}'
      - name: user_attribute_update_settings
        value:
          attributes_require_verification_before_update:
            - '{{ attributes_require_verification_before_update[0] }}'
      - name: user_pool_tags
        value: {}
      - name: verification_message_template
        value:
          default_email_option: '{{ default_email_option }}'
          email_message: '{{ email_message }}'
          email_message_by_link: '{{ email_message_by_link }}'
          email_subject: '{{ email_subject }}'
          email_subject_by_link: '{{ email_subject_by_link }}'
          sms_message: '{{ sms_message }}'
      - name: user_pool_add_ons
        value:
          advanced_security_mode: '{{ advanced_security_mode }}'
          advanced_security_additional_flows:
            custom_auth_mode: '{{ custom_auth_mode }}'
      - name: user_pool_tier
        value: '{{ user_pool_tier }}'`}</CodeBlock>

</TabItem>
</Tabs>

## `UPDATE` example

Use the following StackQL query and manifest file to update a <code>user_pool</code> resource, using [__`stack-deploy`__](https://pypi.org/project/stack-deploy/).

```sql
/*+ update */
UPDATE awscc.cognito.user_pools
SET PatchDocument = string('{{ {
    "UserPoolName": user_pool_name,
    "Policies": policies,
    "AccountRecoverySetting": account_recovery_setting,
    "AdminCreateUserConfig": admin_create_user_config,
    "AliasAttributes": alias_attributes,
    "UsernameAttributes": username_attributes,
    "AutoVerifiedAttributes": auto_verified_attributes,
    "DeviceConfiguration": device_configuration,
    "EmailConfiguration": email_configuration,
    "EmailVerificationMessage": email_verification_message,
    "EmailVerificationSubject": email_verification_subject,
    "DeletionProtection": deletion_protection,
    "LambdaConfig": lambda_config,
    "MfaConfiguration": mfa_configuration,
    "EnabledMfas": enabled_mfas,
    "SmsAuthenticationMessage": sms_authentication_message,
    "EmailAuthenticationMessage": email_authentication_message,
    "EmailAuthenticationSubject": email_authentication_subject,
    "SmsConfiguration": sms_configuration,
    "SmsVerificationMessage": sms_verification_message,
    "WebAuthnRelyingPartyID": web_authn_relying_party_id,
    "WebAuthnUserVerification": web_authn_user_verification,
    "Schema": schema,
    "UsernameConfiguration": username_configuration,
    "UserAttributeUpdateSettings": user_attribute_update_settings,
    "UserPoolTags": user_pool_tags,
    "VerificationMessageTemplate": verification_message_template,
    "UserPoolAddOns": user_pool_add_ons,
    "UserPoolTier": user_pool_tier
} | generate_patch_document }}')
WHERE
  region = '{{ region }}' AND
  Identifier = '{{ user_pool_id }}'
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
DELETE FROM awscc.cognito.user_pools
WHERE
  Identifier = '{{ user_pool_id }}' AND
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

To operate on the <code>user_pools</code> resource, the following permissions are required:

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
cognito-idp:CreateUserPool,
iam:PassRole,
cognito-idp:SetUserPoolMfaConfig,
cognito-idp:DescribeUserPool,
kms:CreateGrant,
iam:CreateServiceLinkedRole,
cognito-idp:TagResource
```

</TabItem>
<TabItem value="read">

```json
cognito-idp:DescribeUserPool,
cognito-idp:GetUserPoolMfaConfig
```

</TabItem>
<TabItem value="update">

```json
cognito-idp:UpdateUserPool,
cognito-idp:ListTagsForResource,
cognito-idp:UntagResource,
cognito-idp:TagResource,
cognito-idp:SetUserPoolMfaConfig,
cognito-idp:AddCustomAttributes,
cognito-idp:DescribeUserPool,
cognito-idp:GetUserPoolMfaConfig,
iam:PassRole
```

</TabItem>
<TabItem value="delete">

```json
cognito-idp:DeleteUserPool
```

</TabItem>
<TabItem value="list">

```json
cognito-idp:ListUserPools
```

</TabItem>
</Tabs>