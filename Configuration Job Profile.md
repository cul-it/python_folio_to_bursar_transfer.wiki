Configuration files are stored in the config directory and consist of YAML files. These files control such aspects of the system as data merging, filters, exports etc.

The `jobs.yaml` is **required** to be in the config directory and is the main file that is used to control the system. This files is used to schedule what jobs will be ran by the system.
- [[Jobs]]

Related documents:
- [[Filters]] : Filters to be applied to the FOLIO data
- [[Merging Data]]: Allows for he merging of data from multiple sources.
- [[Formatting]]: Allows for the reformating of the FOLIO data.
- [[Processing]]: How the final FOLIO open fine data will be processed against the FOLIO system.
- [[Exporting]]: How the data will be exported or saved to the external systems.


# Basic file structure

**_Sample data can be found at config/sample_data.yaml_**

The basic file structure is as follows:
```YAML {.line-numbers}
# (optional)
vars:
  run_env: "TEST"
  trans_active: true

# (optional)
#includes:
#    - "filters.yaml"
#    - "exports.yaml"

job_active: true
max_fines_to_be_pulled: 100000
charge_days_outstanding: 30
charges_max_age: 365
credit_days_outstanding: 1


filters:
  charge_filters:
    - ...
  credit_filters:
    - ...
  process_filter:
    - ...

mergers:
  charge_mergers:
    - ...
  credit_mergers:
    - ...

formatters:
  charge_formatters:
    - ...
  credit_formatters:
    - ...

processors: 
  - ...

export:
  - ...
```

## vars Fields

```YAML {.line-numbers}
vars:
  max_fines: 1000000
  days_old: 30

max_fines_to_be_pulled: ${max_fines}
charge_days_outstanding: ${days_old}
charges_max_age: 365
credit_days_outstanding: 1
```

The `vars` section allows you to set variables that can be used in the `jobs` section. This allows you to set a variable once and use it in multiple jobs.
Any variables defined in the config file can be used in any of the included files.
Variables are accessed by using the `${ variable_name }` syntax.


## Includes

To help with you can split the yaml files into multiple files and include them in the main file. This is done by using the `include` tag. This will include the file at the location specified.

__main.yaml__
```YAML {.line-numbers}
include: 
  - "filters.yaml"
  - "exports.yaml"
```

This is a top level values and the included file should be a top level file as well. fro example:

__filters.yaml__
```YAML {.line-numbers}
filters:
  charge_filters:
    - ...
  credit_filters:
    - ...
  process_filter:
    - ...
```
## Main Values

### job_active
- (**options**) `true` or `false`
    - `true` if selected this means that the job will be ran.
    - `false` if selected this means that the job will not be ran.

### max_fines_to_be_pulled 
**_(optional)_**

- Default is 1000000

By default this should be a high number as it limits the number of fines that will be pulled by the system to be processed. Usually this number is set to a lower value for testing purposes.

### charge_days_outstanding
**_(optional)_**

- Default is 0

This is how old the fee / fine must be before it is pulled from the FOLIO system. 


### charges_max_age
**_(optional)_**

- Default is 365 CREDIT_DAYS_OUTSTANDING

The maxim age of any fines that will be pulled from the FOLIO system. Some institutions may limit the age of a fine that can be transferred over to them for collection. This setting enforces that policy.

### credit_days_outstanding
- This is the number of days since the last run of this job and impacts the refunds pulled. 

Refund data is pulled using the `Fee Fines to process manual report` see [[know limitations]] for more information.
If you are running this job daily you should set this to 1. If you are running this job weekly you should set this to 7.

#### Example
If two jobs are being ran one on Monday and another tuesday - Friday the following configuration would be used:

_Monday job_
```YAML {.line-numbers}
max_fines_to_be_pulled: 100000
charge_days_outstanding: 30
charges_max_age: 365
credit_days_outstanding: 3
```

_Tuesday - Friday job_
```YAML {.line-numbers}
max_fines_to_be_pulled: 100000
charge_days_outstanding: 30
charges_max_age: 365
credit_days_outstanding: 1
```