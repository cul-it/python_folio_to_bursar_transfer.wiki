The `jobs.yaml` is **required** to be in the config directory and is the main file that is used to control the system. This files is used to schedule what jobs will be ran by the system.

# Basic file structure

**_Sample data can be found at config/sample.jobs.yaml_**

```YAML {.line-numbers}
name: "Transfer"
run_env: "TEST"
trans_active: true
run_days: 
    - 2
    - 3
    - 4
    - 5
job_config: "transfer.yaml"
```



## Fields

### name
- The name of the processor. This will be used in the count data returned by the backend system.

### run_env 
Used by the processing system to determine which environment variables are used to connect to FOLIO. This allows you to easily change from a Test to Production environment without having to change usernames and passwords in the .env file.

Any value can be used as long as there are matching credentials. 

Suggested values:
- `PRODUCTION`
- `TEST`
- `TRAINING`


### process_active
- (**options**) `true` or `false`
    - `true` if selected this means that the fee/fine will be processed by the system.
    - `false` if selected this means that the fee/fine will not be processed by the system but a pre-flit will be returned as well as the url and body that would have been sent.

_`false` is used for testing if processing functions without changing data._
**_WARNING_** If set to `false` the system will not process any data no matter the setting in [[Processing]].

### run_days
- Weekday as a decimal number, where 0 is Sunday and 6 is Saturday. 

| Decimal | Weekday |
|:---------:|:---------:|
| 0       | Sunday  |
| 1       | Monday  |
| 2       | Tuesday |
| 3       | Wednesday|
| 4        | Thursday |
| 5        | Friday   |
| 6        | Saturday |