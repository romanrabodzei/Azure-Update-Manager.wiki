## Introduction

The repo contains bicep and terraform templates alongside GitHub Action and Azure Pipelines for deployment of the components for Azure update Manager:
- Azure resources and maintenance configuration
- Azure policies

## Resources

In the root of the bicep/terraform folder, the main bicep template deploys the following resources:
- `Resource group` to which the resources will be deployed,
- `User-assigned managed identity` The identity will be assigned `Contributor` permissions on the subscription level and will be used to:
  - Run automation runbook to trigger the remediation tasks
  - Add VMs to the maintenance configuration
- `Log Analytics workspace` for keeping all activity logs
- `Automation account` with runbook written on Powershell to trigger daily remediation tasks for the policy assignment. This will help maintain policy compliance.
- `Maintenance configuration` and `maintenance configuration assignment` for the Azure Update Manager

## Policies

This file will also deploy the following `Azure Policy` components:
- `Policy definitions`:
  - Configure periodic checking for missing system updates on Azure virtual machines
  - Schedule recurring updates using Azure Update Manager
  - Set prerequisite for Scheduling recurring updates on Azure virtual machines
  - Machines should be configured to periodically check for missing system updates
- `Policy definition set`, that contains all mentioned above policies with the specific configuration for them
- `Policy assignment` assigns the policy definition set on the subscription level
