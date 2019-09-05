As of 12/17/18, the deployment of the pipeline is split into 4 pieces: Cloudformation stacks, Docker images, Redshift tables, and Iglu Schemas. Theoretically all of these deployments should be up on our jenkins server, but it's worth having documentation on how to do this if the need arises.

### 0. Jenkins

I'm moving this to the front because step 1 is to know how to do automated deployments, and delve into the nitty-gritty only when necessary.

_**Stand-Up-Formation**_

This job initiates the creation of the pipeline. It has 2 unique job parameters: **DISABLE_ROLLBACK_BOOL**, which determines if AWS should rollback a formation if it fails, and **CREATE_TIMEOUT_MIN**, which determines how much time should be permitted until the process is considered a failure.

_**Tear-Down-Formation**_

This job tears down part or all of the pipeline from AWS.

_**Build-Push-and-Deploy-Images**_

This job pulls new image definitions from git, builds the docker containers, uploads them to the ECR repo, and finally forces new deployments for the pipeline. This is particularly useful for deploying new iglu schemas; it lint tests the schemas and runs them against a local iglu repo before uploading them to the real thing.

_**Force-New-Deployments**_

This job only forces new deployments for docker containers.

.

These 4 jobs share 4 common parameters which are necessary to determine which pipeline and sections of said pipeline are affected by the changes:

_**AWS_REGION**_

This parameter determines which AWS region to deploy on (etc **us-east-2**).

_**PRODUCTION_ENV**_

This parameter determines the production environment for the pipeline (**dev** for development and **prod** for production).

_**BRANCH**_

This parameter determines which git branch to perform the build on. By default it should be set to develop.

_**TARGETS**_

This is by far the most complex parameter. By adding the tags listed below to the value you can specify which sections of the pipeline to deploy. By default it uses the tag _"all"_ which provisions the whole pipeline, but if you say only wanted a new iglu repo and enricher service, you would replace _"all"_ with _"enrichment-service_iglu-repo"_ which will make the Jenkins job only touch those sections of the pipeline (for multiple tags you need to connect them into a single string).

Task Tags:
```
all
vpc
exec-iam
security-config
storage-systems
ecs-cluster
collection-service
enrichment-service
bad-es-service
s3load-service
rs-load-service
iglu-repo
```

### 1. Cloudformation Stacks

The standing up of Cloudformation stacks is managed by Ansible scripts to ensure idempotent deployment and direct management of AWS resources where appropriate. These Cloudformation stacks in turn provision and stand up all the AWS resources.

The Ansible and Cloudformation ymls are all located in the **datapipeline/manage-formation** directory. Running the commands **ansible-playbook stand-up-formation.yml**, **ansible-playbook tear-down-formation.yml**, or **ansible-playbook force-new-deployments.yml** in that directory launch Ansible playbooks for managing the entire pipeline.

The pipeline is provisioned by editing the **variables.yml** file (which is not stored in git) which looks something like this:

```
```