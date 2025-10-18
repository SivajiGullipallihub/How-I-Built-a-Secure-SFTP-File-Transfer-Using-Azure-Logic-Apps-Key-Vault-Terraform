In many integration projects, moving files between applications is common — but doing it securely is the real challenge. Storing usernames and passwords in code is risky and hard to maintain. I recently worked on a solution where we avoided this completely using Azure services and IaC.

Client Requirement:
The requirement was simple but strict:

Transfer files over SFTP using Azure Logic App
No hardcoded credentials
All secrets should come from Azure Key Vault
Everything should be parameterized in Terraform
Deployment must happen via an Azure DevOps pipeline
The setup should support future applications easily



High-Level Approach:
Created a Resource Group
Set up Azure Key Vault and added SFTP credentials
Parameterized values using Terraform
Provisioned Logic App with Terraform
Designed Logic App to fetch secrets dynamically before SFTP action
Deployed the whole setup using Azure DevOps pipeline
Kept the design scalable for upcoming integrations



Step-by-Step Overview:
1
Resource Group
Keeps all related resources organized and easy to manage.

2
Azure Key Vault
Stores all SFTP credentials securely instead of keeping them in code or config.

3
Terraform Variables
Makes it easy to change or reuse values when onboarding new apps.

4
Logic App Workflow
Before connecting to SFTP, the Logic App pulls credentials from Key Vault dynamically.

5
DevOps Pipeline
Automates deployment — no manual steps, no mistakes.



Code Snippet Examples:
🔹
Terraform – storing secret in Key Vault:
resource "azurerm_key_vault_secret" "sftp_password" {
  name         = "sftp-password"
  value        = var.sftp_password
  key_vault_id = azurerm_key_vault.main.id
}
🔹
Logic App – fetching secret dynamically:
@{listSecrets('keyvault-name').value[0].id}


Architecture (Simple View):
Logic App
↔
Key Vault
↔
SFTP Server
↔
Azure DevOps
↔
Terraform




Final Outcome:

Secure (no hardcoded credentials)
Scalable (easy to add more apps later)
Automated (DevOps deployment)
Enterprise-ready
