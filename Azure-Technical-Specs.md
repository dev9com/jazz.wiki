# Overview

* [Azure installer](https://github.com/dev9com/jazz/wiki/Azure-Technical-Specs#azure-installer)
    * Installed components
* [Azure Service Deployment](https://github.com/tmobile/jazz/wiki/Supported-Service-Types-and-Code-Templates#developing-an-api-service-type---api)
    * Overview Deployment
    * Website Deployment
    * Api Deployment
    * Function Deployment

## Azure installer
During the azure extension installation, the installer will initialize a number of components in the the azure environment you provided.
The installer will create 3 different resource groups. One for each environment(Development, Staging, and Production) respectively.
Each resource group will then have an Api Management Service installed. This installation process can take up to 35 minutes. 
The Api Management Service is a component needed to deploy and use Api Gateways. It will be shared across all api gateways in the respective resource group. Do not delete it or rename it.

## Azure Service Deployment
Azure service deployment process closely mirrors the AWS deployment process, with a few key differences. The deployment flow is described below. 