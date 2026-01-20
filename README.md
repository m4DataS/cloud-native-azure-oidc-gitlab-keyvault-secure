# 🔐 Zero-Secret GitLab CI/CD with Azure OIDC & Key Vault

## 🎯 Goal of this repository

This repository demonstrates how to build a secure, cloud-native GitLab CI/CD pipeline that:
*   Uses OIDC authentication to connect GitLab to Azure
*	Does not store any secret in GitLab
*	Retrieves secrets dynamically from Azure Key Vault
*	Makes them available to CI jobs at runtime only
*	Implements a Zero-Trust / Zero-Secret CI/CD architecture

Benefits:
* ✅ GitLab never stores cloud credentials
* ✅ No long-lived secrets
* ✅ No secret in GitLab UI
* ✅ No secret in the repository
* ✅ Access is fully controlled by Azure IAM

### 📸 Pipeline Execution Proof
> This repository cannot run on GitHub Actions because it demonstrates a GitLab OIDC flow.
> Below are real execution screenshots from GitLab CI.

#### Whole pipeline 
![Pipleine](/img/Screenshot_1.png)

#### ✅ Authentication using OIDC

![OIDC Authentication](/img/Screenshot_2.png)

#### ✅ Fetching secrets from Azure Key Vault

![Fetch Secrets](/img/Screenshot_3.png)

#### ✅ Use secrets (Here secret's value are displayed in the terminal, but for security you shouldn't display them)

![Test 1](/img/Screenshot_4.png)
![Test 2](/img/Screenshot_5.png)

## Explanations
### 🧠 1.What is OIDC?

OIDC (OpenID Connect) is an identity federation protocol that allows:

GitLab CI to prove its identity to Azure without any password, token, or secret

How it works:
*	GitLab generates a short-lived identity token during the job
*	Azure trusts GitLab as an identity provider
*	Azure verifies the token and allows the job to impersonate an Azure application
*	The job receives a temporary access token valid only for this pipeline

🔐 This is the same security model used by GitHub Actions, GCP Workload Identity, AWS IRSA, etc

### 🏗️ 2.Azure Architecture Behind This

This setup uses:
*	✅ Azure App Registration (service principal)
*	✅ Federated Credential (OIDC trust with GitLab)
*	✅ Azure Key Vault
*	✅ Azure RBAC

#### Architecture flow:
```
GitLab CI Job
   │
   │  OIDC Token
   ▼
Azure Entra ID (AAD)
   │
   │  Issues short-lived access token
   ▼
Azure App Registration (Service Principal)
   │
   │  RBAC Authorization
   ▼
Azure Key Vault
```

### 🧱 3.Azure Resources Created

#### 3.1️⃣ Azure App Registration

Used as the identity of GitLab CI.

Configured with:
*	Federated Credential:
*	Issuer: https://gitlab.com
*	Audience: https://gitlab.com
*	Subject: project / branch / environment pattern

This allows:
```
az login --service-principal --federated-token
```
➡️ Without any secret.

#### 3.2️⃣ Azure Key Vault

Stores secrets such as:
*	Databricks token
*	Snowflake password
*	Storage account key
*	Any other sensitive value

⸻

#### 3.3️⃣ RBAC Permissions

The App Registration (service principal) has:
*	Key Vault Secrets User (or equivalent) on the Key Vault

So it can:
*	✅ Read secrets
*	❌ Cannot modify them

⸻

#### 3.4️⃣ User Permissions (for manual secret management)

Your human user has:
*	Key Vault Administrator or Owner on the Key Vault

So you can:
```
az keyvault secret set ...
```

### 🔐 4.Key Vault Secret Naming Rules

Azure Key Vault secret names must be:
*	Lowercase
*	Alphanumeric
*	Dash - only

✅ Valid:
```
databricks-token
snowflake-password
storage-account-key
```
❌ Invalid:
```
DATABRICKS_TOKEN
snowflake_password
```

### 🚀 5.CI/CD Pipeline Structure
#### Stages
```
stages: [.pre, prepare, test]
```

#### Jobs
| Job                      | Purpose                                    |
| :----------------------- | :----:                                     |
| auth                     | Tests OIDC login to Azure                  |
| keyvault_connexion       | Tests reading one secret                   |
| fetch_secrets            | Fetches multiple secrets and exports them  |
| after_keyvault_fetching  | Consumes secrets                           |



### 🔑 6.How Authentication Works in CI

Template:
```
.azure_oidc_login:
  id_tokens:
    GITLAB_OIDC_TOKEN:
      aud: https://gitlab.com
  before_script:
    - az login --service-principal -u $AZURE_CLIENT_ID -t $AZURE_TENANT_ID --federated-token $GITLAB_OIDC_TOKEN
```
GitLab automatically:
*	Generates an OIDC token
*	Injects it into the job
*	Azure validates it
*	No secret is ever stored


### 📦 7.Secret Fetching Mechanism

The fetch_secrets job:
*	Reads a mapping list:
```
KV_SECRETS: |
  databricks-token:DATABRICKS_TOKEN
  snowflake-password:SNOWFLAKE_PASSWORD
  storage-account-key:STORAGE_ACCOUNT_KEY
```
*	Fetches each secret from Key Vault
*	Writes them to a dotenv artifact:
```
DATABRICKS_TOKEN=...
SNOWFLAKE_PASSWORD=...
```
*	Makes them available to downstream jobs as environment variables

### ⚠️ 8.Security Model
*	❌ GitLab does NOT store secrets
*	❌ Secrets are NOT printed
*	❌ Secrets are NOT committed
*	✅ Secrets exist only during job execution
*	✅ Azure remains the source of truth

This is a Zero-Secret CI/CD architecture.


### 🛠️ 9.How This Was Deployed (Manual Steps)

#### 9.1️⃣ Create App Registration
```
az ad app create
```

#### 9.2️⃣ Create Service Principal
```
az ad sp create --id <appId>
```

#### 9.3️⃣ Configure Federated Credential (OIDC)

In Azure Portal:
*	App Registration → Federated credentials → Add credential
*	Issuer: https://gitlab.com
*	Audience: https://gitlab.com
*	Subject: your GitLab project / branch pattern

#### 9.4️⃣ Create Key Vault
```
az keyvault create ...
```

#### 9.5️⃣ Assign Permissions to App
```
az role assignment create \
  --assignee <appId> \
  --role "Key Vault Secrets User" \
  --scope <keyvault>
```

#### 9.6️⃣ Assign Permissions to Yourself
Give yourself:
*	Key Vault Administrator or Owner

#### 9.7️⃣ Create Secrets
```
az keyvault secret set --vault-name testkeyvault4tf --name databricks-token --value "xxx"
```

### 🏁 10.Why This Matters

This pattern:
*	Eliminates secret leaks
*	Eliminates secret rotation problems
*	Eliminates CI credential management
*	Matches enterprise cloud security standards

⸻

### 🧭 11.Next Steps

Possible improvements:
*	Per-environment vaults (kv-dev, kv-prod)
*	Just-in-time secret fetch per job
*	Automatic secret validation
*	Central CI template reuse