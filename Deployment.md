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
aws_access_key: YOUR_AWS_ACCESS_KEY
aws_secret_key: YOUR_AWS_SECRET_KEY
key_name: YOUR_KEY_NAME
rs_password: YOUR_REDSHIFT_PASSWORD
aws_region: YOUR_AWS_REGION

# Exec Settings
disable_rollback_bool: true
create_timeout_min: 60

# We used dev and prod
production_env: YOUR_PRODUCTION_ENV

jsonpath_dir: ../container_files/iglu-repo_dir/jsonpaths
targets: all
```

Of note also is the targets variable which can be used to specify which aws resources you want to edit. For example, if you only wanted to redeploy enrichers and collectors you'd set "collection-service enrichment-service" as the value for targets.

However, there are a number of places in the rs-loader where values need to be hard-coded directly. As such you need to edit and upload the docker container directly when switching aws regions. In the **files/dataflow-runner_dir/configs/emr.yml** file you need to set the region and jsonpath s3 path for the s3 aws resource and in the **files/dataflow-runner_dir/configs/targets/redshift.conf** file you need to update the name and host fields.


For monitoring deployments it's best to just view stack deployment directly on the AWS console.

### 2. Docker Images

Not to go too deep into the pipeline architecture but many if not all of the computational meat of the pipeline is contained within a single ECS cluster. This cluster contains a number of services for each step in the pipeline which launch tasks running in docker containers on ec2 instances. The images for the docker containers are hosted by AWS for easy access to by ECS services.

The base images for these containers should be stored on ECR (in the AWS infrastructure) and within the details of each are a series of push commands to push new images to the repo. Each command sequence can be run within their respective git directory at **datapipeline/container_files** depending on what task container you're trying to update. You will obviously need docker installed as well as the aws cli to perform these commands. Further documentation on pushing to the ECS repos specifically can be found [here](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html).

Note: There are also docker images for the scheduled dataflow-runner task as well as for the iglu repository for self-describing event schemes. For the iglu repo specifically you need to both push a new image as well as re-pull it onto the live ec2 instance.

### 3. Redshift Tables

For every and any new scheme definitions or updates your going to have to push those changes to your Redshift database. This can be accomplished within the **datapipeline/container_files/iglu-repo_dir** directory. Although I will be going our specific implementation below, you can find more general documentation on adding the schema tables to Redshift [here](https://github.com/snowplow/iglu-example-schema-registry).

First, run the command...
<pre>
java -jar igluctl-0.3.0.jar lint schemas/com.piv/<b>example_event</b>/jsonschema/1-0-0
</pre>
...which validates what ever you put in place of the "example_event" schema.

Next run this command...
<pre>
java -jar igluctl-0.3.0.jar static generate --with-json-paths schemas/com.piv/<b>example_event</b>/jsonschema/1-0-0
</pre>
...which generates the sql script for Redshift table generation.


You may also generate all the sql scripts at once with this command:
<pre>
java -jar igluctl-0.3.0.jar static generate --with-json-paths schemas/com.piv/
</pre>

Note: If you want to add any of snowplow's predefined events, the repository with all those sql scripts is [here](https://github.com/snowplow/iglu-central/tree/master/sql/com.snowplowanalytics.snowplow).

### 4. Iglu Schemas

If the jenkins job fail to add new schemas to the docker container you can follow these step to copy the files from a local repo.

Step 1: Get the container id with this command...
<pre>
sudo docker -H <b>iglu-ip</b> ps -q --no-trunc
</pre>
...where __iglu-ip__ is the ip of the ec2 instance. A link to the instance itself can be found as a resource of the **iglu-repo** stack on Cloudformation in the AWS console .

Step 3: Copy the jsonpaths generated when creating the Redshift tables (as described in the Redshift section above) from the directory **datapipeline/container_files/iglu-repo_dir/jsonpaths/** into the json paths s3 bucket.

Step 4: Enrichers store the schemas in cache, so you will have to force new deployments for them. To do this head on over to the enricher ECS service in the AWS console and click Update in the top right. On the configuration service page make sure to check the force new deployment checkbox. After that, leave everything as default, click Next Step through the remaining configurations, and finally click Update Service. Just give it 5 minutes and it should have the new enrichers up and running.