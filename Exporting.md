The export function allows you define what templates should be used, the data it should be processed against and where the resulting file should be saved/ sent. 

```yaml {.line-numbers}
export:
  - ...
```

## Export field format

```yaml {.line-numbers}
vars:
  run_env: "TEST"
  trans_active: true

export:
    - file_name: "charges_{date}.csv"
        file_append_date: true
        date_format: "%Y%m%d"
        template_name: "charges"
        template_data: "CHARGE_DATA"
```
_NOTE: The second format should not be used in the .env as it will not be read correctly_

_NOTE: At the time of writing all files are saved to the local system. This will be changed to allow sending of files as well as saving to the local system_

Exports are required to be in order, as they will be processed in the order listed.
If you do not wish to use a export, you can just leave the `export` array empty.

## vars Fields
The `vars` section allows you to set variables that can be used in the `jobs` section. This allows you to set a variable once and use it in multiple jobs.

## Fields

### file_name
- the name that the file should be saved as. This can contain the following variables:
    - {date} - The current date in the format defined by the `date_format` field

### file_append_date
- (**options**) `true` or `false`
    - if you wish to use the {date} variable in the file name, this field must be set to `true`.

### date_format
- The format that the date should be saved as. This is a python date format string.
    - For example `%Y%m%d` will save the date as `20220222`
    - For more information on the date format string see the [python documentation](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes)

### template_name
- The name of the template that should be used to process the data. This should match the name of the template in the `templates` directory.

### template_data
- **(options)** `CHARGE_DATA`, `REFUND_DATA` or `All_DATA`
    - The data that should be processed by the template.
    - `CHARGE_DATA` will process the charge data only.
    - `REFUND_DATA` will process the refund data only.
    - `BOTH` will process all data returned by the API. This should only be used when you need to include both charge and refund data in the same template. Otherwise you should use the `CHARGE_DATA` or `REFUND_DATA` options.

## templates

Templates are used to process the data that is returned by the processing system. These are handlebars templates that are saved to the `templates` directory.
more information can be found in the [templates](Templates.md) documentation.

## Practical examples

### Export all charge data to a CSV file

```yaml {.line-numbers}
export:
    -   file_name: "charges_{date}.csv"
        file_append_date: true
        date_format: "%Y%m%d"
        template_name: "charges"
        template_data: "CHARGE_DATA"
```
This will result in a file being saved as `charges_20220222.csv` with the data being processed by the `charges` template and only the charge data being processed.