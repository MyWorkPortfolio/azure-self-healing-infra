\# 🚀 Azure Self-Healing Infrastructure



\## 📌 Overview

This project demonstrates how to build a \*\*self-healing cloud infrastructure on Azure\*\* using:



\- Azure Virtual Machines

\- Azure Monitor \& Alerts

\- Azure Functions (Python)

\- Azure Backup

\- Terraform (Infrastructure as Code)



\## 🎯 Goal

Move from reactive operations → automated recovery \& resilience.



\---



\## 🏗️ Architecture

!\[Architecture](architecture/azure-architecture.png)



\---



\## ⚙️ Features



\- ✅ Automated VM recovery

\- ✅ Health monitoring with alerts

\- ✅ Backup \& restore system

\- ✅ Infrastructure as Code (Terraform)

\- ✅ Event-driven self-healing (Azure Functions)



\---



\## 🚀 Quick Start



```bash

git clone https://github.com/<your-username>/azure-self-healing-infra.git

cd azure-self-healing-infra/terraform



terraform init

terraform apply



🧪 Test Self-Healing

bash scripts/test\_failure.sh

📊 Tech Stack

Terraform

Azure CLI

Python

Azure Functions

Azure Monitor

📣 Author



Your Name — DevOps Engineer



🔥 Impact

Reduced downtime

Automated operations

Improved reliability

Cost optimization



\---



\# 🏗️ 2. Terraform (Improved Version)



\## `variables.tf`



```hcl

variable "location" {

&#x20; default = "East US"

}



variable "resource\_group\_name" {

&#x20; default = "self-healing-rg"

}

outputs.tf

output "vm\_name" {

&#x20; value = azurerm\_linux\_virtual\_machine.vm.name

}

terraform.tfvars

location = "East US"

resource\_group\_name = "self-healing-rg"

🧠 3. Azure Function

requirements.txt

azure-functions

azure-identity

azure-mgmt-compute

🖥️ 4. Scripts

install\_nginx.sh

\#!/bin/bash

sudo apt update

sudo apt install nginx -y

sudo systemctl start nginx

sudo systemctl enable nginx

test\_failure.sh

\#!/bin/bash



echo "Simulating VM failure..."

az vm deallocate \\

&#x20; --name selfheal-vm \\

&#x20; --resource-group self-healing-rg

📊 5. Monitoring Scripts

alerts.sh

az monitor metrics alert create \\

&#x20; --name "HighCPUAlert" \\

&#x20; --resource-group self-healing-rg \\

&#x20; --scopes $(az vm show --name selfheal-vm --resource-group self-healing-rg --query id -o tsv) \\

&#x20; --condition "avg Percentage CPU > 80"

💾 6. Backup Script

az backup vault create \\

&#x20; --name selfheal-vault \\

&#x20; --resource-group self-healing-rg \\

&#x20; --location eastus

⚙️ 7. CI/CD (GitHub Actions)

.github/workflows/deploy.yml

name: Deploy Terraform



on:

&#x20; push:

&#x20;   branches:

&#x20;     - main



jobs:

&#x20; terraform:

&#x20;   runs-on: ubuntu-latest



&#x20;   steps:

&#x20;     - name: Checkout

&#x20;       uses: actions/checkout@v3



&#x20;     - name: Setup Terraform

&#x20;       uses: hashicorp/setup-terraform@v2



&#x20;     - name: Azure Login

&#x20;       uses: azure/login@v1

&#x20;       with:

&#x20;         creds: ${{ secrets.AZURE\_CREDENTIALS }}



&#x20;     - name: Terraform Init

&#x20;       run: terraform init

&#x20;       working-directory: terraform/



&#x20;     - name: Terraform Apply

&#x20;       run: terraform apply -auto-approve

&#x20;       working-directory: terraform/

📚 8. docs/setup-guide.md

\# Setup Guide



\## Step 1

Install Azure CLI, Terraform, Python



\## Step 2

Login:

az login



\## Step 3

Deploy Infra:

cd terraform

terraform apply



\## Step 4

Deploy Function App



\## Step 5

Configure Alerts



\## Step 6

Test self-healing

⚠️ 9. docs/troubleshooting.md

\# Common Issues



\## az command not found

Install Azure CLI



\## VM not restarting

Check:

\- Function logs

\- Role permissions



\## Alerts not firing

Check:

\- Metric scope

\- Threshold

