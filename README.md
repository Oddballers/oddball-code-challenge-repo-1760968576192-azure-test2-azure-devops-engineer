# oddball-code-challenge-repo-1760968576192-azure-test2-azure-devops-engineer

# Coding Challenge

## Problem Description
Josh, welcome to your coding challenge for the Azure Devops Engineer position. This task is designed to assess your skills at an intermediate level. You will be working with Azure DevOps pipelines and Terraform for infrastructure management. 

## Requirements
- Create an Azure DevOps pipeline that deploys a simple web application.
- Use Terraform to provision the necessary infrastructure on Azure.
- Identify and fix the bugs in the starter files provided.
- Ensure that the pipeline is triggered automatically on code changes in the repository.

## Technical Specifications  
- You will need an Azure account to deploy the resources.
- The web application should be a simple Node.js application.
- Use a YAML configuration for the Azure DevOps pipeline.
- The Terraform configuration should include at least a virtual network and a web app service.

## Starter Files

### File 1: `azure-pipeline.yml`
```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: 'ubuntu-latest'

steps:
- script: |
    echo "Installing dependencies"
    npm install
  displayName: 'Install dependencies'

- script: |
    echo "Building the application"
    npm run build
  displayName: 'Build application'

- task: AzureWebApp@1
  inputs:
    azureSubscription: 'your-azure-subscription'
    appType: 'webApp'
    WebAppName: 'my-nodejs-app'
    package: '$(System.DefaultWorkingDirectory)/**/*.zip'
```

### File 2: `main.tf`
```hcl
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "example" {
  name     = "myResourceGroup"
  location = "East US"
}

resource "azurerm_app_service_plan" "example" {
  name                = "myAppServicePlan"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  sku {
    name     = "S1"
    tier     = "Standard"
    capacity = 1
  }
}

resource "azurerm_app_service" "example" {
  name                = "my-nodejs-app"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  app_service_plan_id = azurerm_app_service_plan.example.id
}
```

### File 3: `app.js`
```javascript
const express = require('express');
const app = express();
const port = process.env.PORT || 3000;

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(port, () => {
  console.log(`Server is running on http://localhost:${port}`);
});
```

## Sample Data (if applicable)
No additional sample data is required for this challenge.

## Evaluation Criteria
- Successful deployment of the web application to Azure.
- Correctness of the Azure DevOps pipeline configuration.
- Proper functioning of the Terraform scripts.
- Ability to identify and resolve the issues present in the starter files.

## Submission Instructions
- Submit your completed files (`azure-pipeline.yml`, `main.tf`, `app.js`) via the provided submission portal.
- Ensure all files are properly tested and functioning as expected before submission.