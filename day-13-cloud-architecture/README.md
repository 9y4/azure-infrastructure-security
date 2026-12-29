# Day 13 — Azure Cloud Architecture

Managed an Azure resource group using Azure CLI in Cloud Shell.

## Environment

- Subscription: Azure for Students
- Region: UAE North
- Shell: Bash

## Commands

```bash
az account show --query "{Name:name, State:state}" --output table
az group exists --name rg-day13-lab
az group create --name rg-day13-lab --location uaenorth
az group show --name rg-day13-lab --query "{Name:name,Location:location,State:properties.provisioningState}" --output table
```

## Results

- Subscription status was Enabled.
- Resource group was created in UAE North.
- Provisioning status was Succeeded.

## Evidence

![Azure Resource Group Verification](evidence/Lab_day13.png)
