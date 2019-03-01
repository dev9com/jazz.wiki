# Overview

Jazz Framework uses Jenkins as the CI/CD platform to deploy Jazz Services. Login into Jenkins Server using the credentials you provided during [setup](https://github.com/tmobile/jazz-installer/wiki/Jazz-Supported-Installations#installation---status). 

* [Create Service](#create-service)
* [Deploy Service](#deploy-service)
* [Delete Service](#delete-service)

### Create Service

When user creates a new service, Jenkins _create-service_ job is triggered for service bootstrapping process. This job will: 

1. Checkout the corresponding _{service_type}-template-{runtime}_ from Jazz (For example, if user creates an _API_ using _nodejs_ runtime, jenkins job will checkout _api-template-nodejs_ from the template repository
1. Create a new code repository (Git) for the service
1. Push the template into the new repository
1. Create a web-hook for the repository to trigger builds automatically when changes are made to the new repository (to enable CI/CD!)

### Deploy Service

Any change to user's code repository will automatically trigger new jenkins job that builds, tests & deploys to a specific environment (Jazz creates end-to-end environments automatically). _build-pack-{service_type}_ is the jenkins job that is responsible for building and deploying the code (For example, _build-pack-api_ is triggered to build and deploy code changes to services of type API. This job will:

1. Checkout the code from code repository
1. Build the service (based on Java, NodeJS, Python build scripts)
1. Deploy the code to corresponding environment. For _master_ branches, code gets deployed to production environment and for non-master branches (feature, hotfix etc.) code gets deployed to a dedicated development environment (that Jazz creates automatically during branch creation)
1. Email notification is sent to the service owner with status of the build/deployment. On successful deployment, email contains service endpoint details that are ready to use

### Delete Service

With a click of a button, Jazz takes care of deleting and cleaning up of the artifacts that it created. It keeps track of every asset for a service in asset catalog. A dedicated Jenkins job is responsible for deleting service of all service types. As part of the delete workflow, the job will: 

1. Remove the service from all environments, all the assets (API endpoints, functions, roles, S3 buckets etc.) will be deleted as part of the workflow.
1. Delete the repository
1. Remove the service from the Jazz service catalog