# Day 15 — Azure Network Architecture

Deployed a segmented Azure Virtual Network using Azure CLI and verified both subnets.

## Architecture

- VNet: `vnet-day15-lab` — `10.15.0.0/16`
- App Subnet: `app-subnet` — `10.15.1.0/24`
- Data Subnet: `data-subnet` — `10.15.2.0/24`
- Region: Central India

## Deployment

```bash
az network vnet create \
  --resource-group rg-day15-network \
  --name vnet-day15-lab \
  --location centralindia \
  --address-prefixes 10.15.0.0/16 \
  --subnet-name app-subnet \
  --subnet-prefixes 10.15.1.0/24
```

```bash
az network vnet subnet create \
  --resource-group rg-day15-network \
  --vnet-name vnet-day15-lab \
  --name data-subnet \
  --address-prefixes 10.15.2.0/24
```

## Verification

```bash
az network vnet subnet list \
  --resource-group rg-day15-network \
  --vnet-name vnet-day15-lab \
  --query "[].{Name:name,Prefix:addressPrefix,State:provisioningState}" \
  --output table
```

## Security Concepts

- Network Segmentation
- CIDR Addressing
- Subnetting
- Azure Policy

## Lessons Learned

- Selected a region permitted by the subscription policy.
- Created two non-overlapping subnets.
- Network security rules are needed to restrict traffic between subnets.

## Evidence

![Azure Network Verification](evidence/Lab_day15.png)
