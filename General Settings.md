This document covers the general .env settings and how they should be configured. For reference a sample file ahs been provided as part of this repo.

```env
TEST_USER_NAME = "app_transfer"
TEST_USER_PASS = "a8F#kL9zX2qW@rT5vYp3mN6oJ"

## FOLIO tenant ID (same across all envs)
TEST_FOLIO_TENANT = "a1b2c3d4e5"

## FOLIO Base URLs
TEST_BASE_URL = "https://okapi-library.institution.edu"
```

## Run Environment Variables

### \<\<RUN_ENV\>\>_USER_NAME

The user name used to authenticate against the FOLIO system for the environment specified in the `RUN_ENV` variable.

### \<\<RUN_ENV\>\>_USER_PASSWORD

The password used to authenticate against the FOLIO system for the environment specified in the `RUN_ENV` variable.

### \<\<RUN_ENV\>\>_FOLIO_TENANT

The tenant that you are connecting to in the FOLIO system. This value can be found in the FOLIO system under the `Settings` -> `Software Version` in the same section as the API url.

### \<\<RUN_ENV\>\>_BASE_URL

The base URL for the FOLIO system for the environment specified in the `RUN_ENV` variable. 

- OKAPI - These urls usually begin with okapi.YOUR_DOMAIN.com
    - Your API url can be found in the FOLIO system under the `Settings` -> `Software Version` under the `Okapi service` section.
- Eureka - These urls usually begin with kong.YOUR_DOMAIN.com
    - Your API url can be found in the FOLIO system under the `Settings` -> `Software Version` under the `API gateway services` section.



## Connection Strings

Connection stings are used by the Export functions to send data to other locations. There are several types of connection settings that can be used, and they are outlined below.
These are the general settings for each connection type. documentation on how they are used can be found in the [[Exporting]] documentation.

### AWS S3 Bucket

### sftp

### email

### Local File system