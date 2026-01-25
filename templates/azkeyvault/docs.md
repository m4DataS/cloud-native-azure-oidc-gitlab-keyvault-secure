# 🔐 Azure Key Vault → GitLab CI Variables Sync Component

## 🎯 Purpose

This GitLab CI/CD component provides a secure and automated way to synchronize secrets stored in Azure Key Vault into GitLab CI/CD variables.

It is designed to:
 * ✅ Eliminate manual secret copy/paste
 * ✅ Avoid misconfiguration (wrong value, wrong flags, not masked, not protected, etc.)
 * ✅ Enforce consistent security settings
 * ✅ Make GitLab CI variables a controlled mirror of Azure Key Vault
 * ✅ Support rotation, re-sync, and cleanup

This component is especially useful in regulated or security-sensitive environments where:
* Secrets must be centrally managed
* GitLab must never be the source of truth
* Manual UI changes must be avoided or forbidden

## 🧠 What the component does

For each secret defined in the input list:
1.	Authenticates to Azure using OIDC (no stored cloud credentials)
2.	Fetches the secret value from Azure Key Vault
3.	Creates, updates, or deletes the corresponding GitLab CI variable
4.	Applies security flags consistently:
 * protected
 * masked
 * masked & hidden
 * raw
 * variable type (env_var or file)

Depending on the selected mode:
 * create → creates variables in GitLab
 * update → replaces variables (implemented as delete + create for safety)
 * remove → deletes variables from GitLab

## 🏗️ Source of truth model

Azure Key Vault is the source of truth. GitLab only mirrors it.

This means:
 * GitLab variables should never be edited manually
 * Any change must happen in Azure Key Vault
 * This component is used to synchronize GitLab with the vault

## 🧩 Supported scopes

The component can manage variables at:
 * 📦 Project level
 * 🏢 Group level

Using the level and target_id inputs.

## ▶️ How to use it
```
sync_secrets:
  stage: deploy
  uses:
    - path: azkeyvault/component.yml
  inputs:
    action_type: create
    level: projects
    target_id: $CI_PROJECT_ID
    keyvault_name: my-keyvault
    kv_list: |
      databricks-token;Databricks access token;true;false;true;true;env_var
      snowflake-key;Snowflake private key;true;false;true;true;file
```

## Inputs
* action_type : create, update, or remove
* level : projects or groups
* target_id : GitLab project ID or group ID
* keyvault_name : Azure Key Vault name
* kv_list : List of secrets to sync (see format below)


## 📄 kv_list format

Each line represents one secret:
```
<keyvault_name>;<description>;<protected>;<masked>;<masked_and_hidden>;<raw>;<variable_type>
```
Example:
```
databricks-token;Databricks PAT;true;false;true;true;env_var
```
### Fields meaning :
* keyvault_name : Name of the secret in Azure Key Vault
* description : GitLab variable description
* protected : true / false
* masked : true / false
* masked_and_hidden : true / false (most restrictive)
* raw : true / false
* variable_type : env_var or file

## 🔐 Security behavior
 * If both masked and masked_and_hidden are true → masked_and_hidden wins
 * Variables using masked_and_hidden:
 * Cannot be read back
 * Cannot be safely updated
 * Are replaced using delete + create
 * Secrets never appear in logs
 * Authentication to Azure uses OIDC (no stored cloud secrets)

## ⚠️ Important limitations
1. GitLab does not allow changing:
 * variable_type
 * environment_scope
 * masked_and_hidden
2. Therefore:
 * Updates are implemented as: delete + recreate
3. CI_JOB_TOKEN cannot be used to manage variables:
 * You must use a PAT or Project Access Token with api scope



## 🛡️ Required permissions
The GitLab API token must have:
 * Scope: api
 * Role: Maintainer or Owner on the target project/group


## 🧪 Typical use cases
 * 🔄 Secret rotation
 * 🚀 Environment bootstrap
 * 🔐 Security hardening
 * 🧹 Drift cleanup between GitLab and Azure
 * 🏗️ Platform standardization


## 🏁 Summary
This component makes GitLab:
 * ❌ Not a secret store
 * ✅ A controlled runtime mirror of Azure Key Vault

It enforces security, consistency, automation, and auditability for all CI/CD secrets.