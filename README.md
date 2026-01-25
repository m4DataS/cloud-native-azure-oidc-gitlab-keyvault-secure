# 🔐 Zero-Secret GitLab CI/CD: OIDC & Key Vault Sync

This repository demonstrates how to eliminate static secrets in GitLab by using Azure OIDC and a custom GitLab CI/CD Component to dynamically sync Azure Key Vault secrets into GitLab variables.🚀 

## The Two Workflows
This project showcases two ways to handle secrets:
1. Direct OIDC Fetch (dbks_from_keyvault)
 * How it works: The job authenticates with Azure using a short-lived OIDC token, fetches secrets via the az cli, and exports them as local environment variables.
 * Pros: Extremely short-lived; no trace of the secret in GitLab settings.
 * Cons: Requires installing Azure CLI and repeating login logic in every job that needs secrets.
To do so you wil need to define an "app registration in Azure portal :

2. Component-Driven Sync (dbks_from_cicdvariables)
 * How it works: A specialized GitLab Component (azkeyvault_gitlab_sync) fetches secrets from Azure and uses the GitLab API to save them as masked CI/CD variables.
 * Pros: Downstream jobs (like Databricks) don't need Azure CLI or OIDC logic; they just use the variables.
 * Cons: Requires a GitLab API token to perform the sync.
 
 ## 🏗️ Pipeline ArchitectureExtrait de codegraph LR
 ### Pipeline execution
 1. Pre-requisite : You wil need to define an "app registration" in Azure portal and give it the role "Key vault secret user". This will allow the app and later gitlab to read keyvault's secrets :
  <p align="center">
      <img src="img/Screenshot-azk1.png" width="500" />
      <img src="img/Screenshot-azk2.png" width="500" />
      <img src="img/Screenshot-azk8.png" width="500" />
  </p>
2. Pipeline overview: 
  <p align="center">
      <img src="img/Screenshot-azk3.png" width="500" />
  </p>
3. Prepare stage :

 * azkeyvault_gitlab_sync job : 
  Loads the secrets from Azure keyvault and uses GitLab API to create secrets in GitLab > Settings > CICD > variables .
  This job is defined as a GitLab CI/CD component that you can find in ~/templates/azkeyvault/template.yml you will find a gitlab ci component. 
  The details on its code is located in ~/templates/azkeyvault/docs.md
  <p align="center">
      <img src="img/Screenshot-azk4.png" width="500" />
      <img src="img/Screenshot-azk5.png" width="500" />
  </p>

 * dbks_from_keyvault job : 
  Loads secret from Azure keyvault and use them to access databricks context
  <p align="center">
      <img src="img/Screenshot-azk6.png" width="500" />
  </p>

4. Use stage :
 * dbks_from_cicdvariables: 
  Uses secrets stored in GitLab > Settings > CICD > Variables
  <p align="center">
      <img src="img/Screenshot-azk7.png" width="500" />
  </p>


### 🧩 How to Use the Component
The develop branch introduces the azkeyvault component. You include it in your pipeline to handle the "heavy lifting" of secret retrieval.
```YAML
include:
  - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/azkeyvault@main
    inputs:
      image: debian:stable-slim
      stage: prepare
      keyvault_name: testkeyvault4tf
      action_type: create
      kv_list: |
        databricks-token
        databricks-host
```
## 🛠️ Job Breakdown

### Manual Fetch Job
This job demonstrates the "Hard Way"—full control, but high overhead.
 * Stage: prepare
 * Dependency: Azure CLI & Databricks CLI installation.
 * Security: Secret exists only in this job's memory.

### Variable-Based Job
This job demonstrates the "Smart Way"—cleaner scripts and native masking.
 * Stage: use
 * Dependency: needs: [azkeyvault_gitlab_sync]
 * Benefit: No az login required. The DATABRICKS_TOKEN is automatically available and masked by GitLab.
 
## 🏁 Auto-Release Logic
The pipeline includes a release stage that triggers when you tag the repository:
```Bash
git tag v1.0.0
git push origin v1.0.0
```
This automatically publishes the component to the GitLab CI/CD Catalog, making it available for other teams in your organization to use.