# Day 14 — Microsoft Entra ID

Practiced identity administration and Azure role-based access control using Azure CLI.

## Objectives

- Verify the active Azure subscription.
- Create a Microsoft Entra security group.
- Assign the Reader role at resource group scope.
- Verify the role assignment.

## Environment

- Azure for Students
- Azure Cloud Shell
- Bash

## Commands

```bash
az account show --query "{Subscription:name, State:state}" --output table

az ad group create \
  --display-name "grp-day14-lab-readers" \
  --mail-nickname "day14-lab-readers"
```

## Access Control

```bash
GROUP_ID=$(az ad group show --group "grp-day14-lab-readers" --query id --output tsv)

SCOPE=$(az group show --name rg-day13-lab --query id --output tsv)

az role assignment create \
  --assignee-object-id "$GROUP_ID" \
  --assignee-principal-type Group \
  --role Reader \
  --scope "$SCOPE" \
  --output none
```

## Verification

```bash
az role assignment list \
  --scope "$SCOPE" \
  --assignee "$GROUP_ID" \
  --query "[].{Role:roleDefinitionName,Scope:scope}" \
  --output tsv
```

## Results

- Security group created successfully.
- Reader role assigned to the lab resource group.
- Role assignment verified.
- Subscription ID redacted in the evidence.

## Security Principles

- Least Privilege
- Role-Based Access Control (RBAC)
- Group-Based Access Control

## Evidence

![Reader Role Assignment](evidence/Lab_day14.png)
