This page goes into building the docker container that can be used for different environments.

## Notes on .env Variables

An .env file can eb used for local testing. It is important to know that the the varrables must not have any spaces around the `=` sign. Also values can not be wrapped in quotes. 

**Incorrect:**

```
MY_VAR = "my_value"
```
**Correct:**

```bash
MY_VAR=my_value
```

If your are using `Dockerfile.lambda.local` the file locations for "local" files will be in directories off of `/var/task/`. 
For example:

```bash
CONFIG_FILE_LOCATION=/var/task/config
TEMPLATE_FILE_LOCATION=/var/task/templates
DATA_SETS_FILE_LOCATION=/var/task/dataSets
MICROSOFT_1_AUTH_PATH=/var/task/secrets
```

_NOTE: you will need to also change the save directory to `/results` in your job files if you paln to export files to the local file system._

## AWS Lambda
There are two docker build files that can be used:
- `Dockerfile.lambda.s3` - This will build against the AWS Python 3.13 Lambda image. The build assumes that you will be storing the templates, secrets and other configuration files in S3. 
- `Dockerfile.lambda.local` - This will build against the AWS Python 3.13 Lambda image. The build assumes that you will be storing the templates, secrets and other configuration files within the docker container.

### Dockerfile.lambda.s3
 
Before building this file ensure to change the timezone to your local timezone. This is important for the Microsoft Graph API to work correctly. 

The file can be built using the following command:

```bash
docker build -t <image_name> -f Dockerfile.lambda.s3 .
```

### Dockerfile.lambda.local

Before building this file ensure to change the following values:

- ENV TZ=**America/New_York**: Timezone to use in the docker container. This must be set for the Microsoft Graph API to work correctly.
- COPY **config**/ ${LAMBDA_TASK_ROOT}/config: Directory to store the config files in. This is used to store the jobs.yaml file and other config files. `config/` is the directory relative to the build environment.
- COPY **dataSets**/ ${LAMBDA_TASK_ROOT}/dataSets: Directory to store the datasets in. This is used to store the datasets that are downloaded from the internet. `dataSets/` is the directory relative to the build environment.
- COPY **templates**/ ${LAMBDA_TASK_ROOT}/templates: Directory to store the templates in. This is used to store the templates that are used to generate the datasets. `templates/` is the directory relative to the build environment.
- COPY **secrets**/ ${LAMBDA_TASK_ROOT}/secrets: Directory to store the secrets in.  `secrets/` is the directory relative to the build environment.

 NOTE: All directories are relative to the docker build context. This means that if you are using the `docker build` command, the directories will be relative to the directory that you are running the command from. Ensure to add a trailing `/` to ensure all files are included in the build.


```bash
docker build -t <image_name> -f Dockerfile.lambda.s3 .
```

### Running locally
The docker container can be run using the following command:

```bash
docker run -p9000:8080 --env-file ./.env_docker <image_name>
```

Once the container is running, you can test the lambda function using the following command in a second terminal:

```bash
curl "http://localhost:9000/2015-03-31/functions/function/invocations" -d '{}'
```

Depending on the logging level data will eb streamed to the first terminal. When the function completes the data will be returned to the second terminal as well as a summary of resources used.

```bash
REPORT RequestId: f0da42c6-f669-4104-a72c-771ac69979ad	Init Duration: 0.05 ms	Duration: 49534.38 ms	Billed Duration: 49535 ms	Memory Size: 3008 MB	Max Memory Used: 3008 MB
```

Since AWS charges based on the amount of memory used and the time taken to run the function, this is a good way to test the function before deploying it to AWS.

Based on the above data the function took 49.5 seconds to run and used 3008 MB of memory. 
The latest pricing can be found here: [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)

Based on cost in April 2024, the cost of running the function for 49.5 seconds with 3072 MB of memory is $0.00005 per second. 
This means that the total cost of running the function is $0.00005 * 49.5 = $0.0025 or $0.0025 per invocation.

If this is the typical running time and is ran 5 days a week in one year the cost would be, $0.65

- Cost per millisecond: 	$0.0000000500
- Cost per second: 	$0.00005
- Cost per invocation: 	$0.0025
- Cost per invocation (5 days a week): 	$0.0125
- Cost per invocation (1 year): 	$0.65

This is a rough estimate and does not include any other costs that may be incurred by using AWS services, such as S3, DynamoDB, etc.

## Vanilla Docker Container