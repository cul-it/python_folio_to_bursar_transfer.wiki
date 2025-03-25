This document covers the general .env settings and how they should be configured. For reference a sample file ahs been provided as part of this repo.

## Run Environment Variables

### RUN_ENV 
Used by the processing system to determine which environment variables are used to connect to FOLIO. This allows you to easily change from a Test to Production environment without having to change usernames and passwords in the .env file.

Any value can be used as long as there are matching credentials. 

Suggested values:
- `PRODUCTION`
- `TEST`
- `TRAINING`

### \<\<RUN_ENV\>\>_USER_NAME

The user name used to authenticate against the FOLIO system for the environment specified in the `RUN_ENV` variable.

### \<\<RUN_ENV\>\>_USER_PASSWORD

The password used to authenticate against the FOLIO system for the environment specified in the `RUN_ENV` variable.

### \<\<RUN_ENV\>\>_BASE_URL

The base URL for the FOLIO system for the environment specified in the `RUN_ENV` variable. 

- OKAPI - These urls usually begin with okapi.YOUR_DOMAIN.com
    - Your API url can be found in the FOLIO system under the `Settings` -> `Software Version` under the `Okapi service` section.
- Eureka - These urls usually begin with kong.YOUR_DOMAIN.com
    - Your API url can be found in the FOLIO system under the `Settings` -> `Software Version` under the `API gateway services` section.

### FOLIO_TENANT

The tenant that you are connecting to in the FOLIO system. This value can be found in the FOLIO system under the `Settings` -> `Software Version` in the same section as the API url.

# Transfer Settings

The following .env variables define what fines will be pulled and how/if they will be transferred to a FOLIO transfer account.

### TRANS_ACTIVE

- Values: `true` or `false`

If set to `true` the system will pull fines from the FOLIO system and transfer them to the transfer account. If set to `false` the system will only pull fines data and not transfer them. `false` is a good option for testing templates and other actions.

### TRANS_ACCOUNT_NAME

The display name of the FOLIO transfer account to be used.

### TRANS_SERVICE_POINT

The UUID of the service point that will be used during the transfer process.

### TRANS_USER_NAME

The user name of the user that will be used to transfer the fines to the transfer

### TRANS_COMMENT

The comment that will be added to the transfer transaction. This is useful to add so that staff can see that the fines have been transferred to an external system.

### MAX_FINES_TO_BE_PULLED

- Default is 1000000

By default this should be a high number as it limits the number of fines that will be pulled by the system to be processed. Usually this number is set to a lower value for testing purposes.

#### CHARGES_DAYS_OUTSTANDING

- Default is 0

This is how old the fee / fine must be before it is pulled from the FOLIO system. 

### CHARGES_MAX_AGE

- Default is 365 CREDIT_DAYS_OUTSTANDING

The maxium age of any fines that will be pulled from the FOLIO system. Some institutions may limit the age of a fien that can be transferred over to them for collection. This setting enforces that policy.

### CREDIT_DAYS_OUTSTANDING

**! This is an essential setting and will directly impact your credits. It is essential that this is set to the number of days since the last run or you will get duplicate refunds, or miss refunds.**
More information can be found in  [[Know Limitations]]

The number of days since your last run.

## Reformatters
[[Reformatting]]

## Merges
[[Merging Data]]

## Filters
[[Filters]]

## Exports
[[Exporting]]

## Connection Strings

Connection stings are used by the Export functions to send data to other locations. There are several types of connection settings that can be used, and they are outlined below.
These are the general settings for each connection type. documnetation on how they are used can be found in the [[Exporting]] documentation.

### AWS S3 Bucket

### sftp

### email

### Local File system