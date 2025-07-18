The connecters is set used to send data in machine readable formats. The purpose of this system is to allow the transfer of data from the report results to external systems such as AirTable, SeaTable, Share point, etc.
Data can be defined in a simple array or using the handlebars templating engine for mor complicated data structures. Some connectors offer more options than others, but the basic structure is the same. 

## Export field format

```yaml {.line-numbers}
vars:
  run_env: "TEST"
  trans_active: true

connectors:
  - name: "Airtable"
    connection_name: "AIR_TABLE_1"
    connector_type: "AIRTABLE"
    mapping_type: "INLINE"
    connector_action: "CREATE"
    field_data: "CHARGE_DATA"
    filter_filed: "External ID"
    filter_value: "patron.externalSystemId"
    field_mapping:
      - field_name: "External ID"
        field_source: "patron.externalSystemId"
        field_type: "DYNAMIC"
      - field_name: "First Name"
        field_source: "patron.firstName"
        field_type: "DYNAMIC"
      - field_name: "Last Name"
        field_source: "patron.lastName"
        field_type: "DYNAMIC"
      - field_name: "Uploaded"
        field_type: "DATE"
        field_format: "%Y%m%d"
      - field_name: "Note"
        field_type: "STATIC"
        field_format: "This was added by the transfer automation system"
```

Connectors will be processed in the order listed, so if there are actions that must be taken prior to one in and another please ensure they are in the correct order.
If you do not wish to use a connectors, you can just leave the `connectors` array empty.

## Considerations

### Unique fields
if you wish to use the update and delete actions it is highly recommended that you use the `feeFineId` as the unique field. This will ensure that the correct record is updated or deleted in the destination system. It is also unique in the FOLIO data set that will be returned on charges and returned again for the credit process.

### Updates
The update action will by default fist do a query to return all affected rows. Every row will be updated in the destination system.

### Deletes
The delete action will by default fist do a query to return all affected rows. Every row will be deleted in the destination system.

## vars Fields
The `vars` section allows you to set variables that can be used in the `jobs` section. This allows you to set a variable once and use it in multiple jobs.

## Fields

### name
- The name of the connector. This will be used in logging and debugging. This should be unique for each connector.

### connection_name
- This is the start of the environment variable that contains the connection string for the export type.
_Example_: `AWS_1_ACCESS_KEY_ID` would be `AWS_1`

### connector_type
- **(options)** `AirTableConnector`, `SeaTableConnector`, `SharePointConnector` or `ApiConnector`
    - The type of connector that should be used. This will determine where the file is saved.
    - `AirTableConnector` will save the file to an Airtable base. 
    - `SeaTableConnector` will save the file to a SeaTable base. 
    - `SharePointConnector` will save the file to a SharePoint site. 
    - `ApiConnector` will save the file to a local directory. 
    - `DbMySqlConnector` will save the file to a MySQL database.
    - `DbPostgresConnector` will save the file to a Postgres database.

_NOTE: Connectors are dynamically loaded at runtime based on their name. Please see [[Development Notes]] for more information on how to add new connectors._

### mapping_type
- **(options)** `INLINE` or `TEMPLATE`
    - The type of mapping that should be used. This will determine how the data is mapped to the connector.
    - `INLINE` will use the inline mapping provided in the `field_mapping` section.
    - `TEMPLATE` will use a template to map the data to the connector. This template should be in the same format as the inline mapping.

### connector_action
- **(options)** `CREATE`, `UPDATE` or `DELETE`
    - The action that should be taken on the connector. This will determine what action is taken on the connector.
    - `CREATE` will create a new record in the connector.
    - `UPDATE` will update an existing record in the connector.
    - `DELETE` will delete an existing record in the connector.
    <!-- - `CREATE_OR_UPDATE` will create a new record in the connector if it does not exist, or update an existing record if it does exist. -->

### field_data
- **(options)** `CHARGE_DATA`, `REFUND_DATA` or `All_DATA`
    - The data that should be processed by the template.
    - `CHARGE_DATA` will send the charge data only to the template.
    - `REFUND_DATA` will send the refund data only to the template.
    - `PROCESS_DATA` This is the data for the item that have been processed against FOLIO by the system. 

**Do not use the options**
    - `BOTH` will send `CHARGE_DATA` or `REFUND_DATA` data to the template. This should only be used when you need to include both charge and refund data in the same template. Otherwise you should use the `CHARGE_DATA` or `REFUND_DATA` options.
    - `ALL_DATA` will send all data returned by the API, including the `PROCESS_DATA`. 

### filter_field
_Used only for the `UPDATE` and `DELETE` actions_
- This is the field in the destination system that will be filtered against. This it is a simple equals check.

_NOTE: The filter data needs to be included in the `field_mapping` section with the same name as in the `filter_field` field. See examples below for how this should be done and a more in depth explanation._

### field_mapping
- This is the mapping that should be used to map the data to the connector. These fields are required if `mapping_type` is set to `INLINE`.

#### field_type
- **(options)** `STATIC`, `DYNAMIC` or `DATE`
    - `STATIC` will insert the value as provided in the `field_format` field.
    - `DYNAMIC` will json key `field_source` field to extract the value form the FOLIO data set.
    - `DATE` Will insert a date with a format defined in the `field_format` field.

#### field_name
- This is the field in the destination system.

#### field_source
- This is the field in the FOLIO data that should be used to populate the field in the destination system. 
- The value will depend on the `field_type` setting.
    - If `field_type` is set to `STATIC`  or `DATE` this field will be ignored.
    - If `field_type` is set to `DYNAMIC` this field will be used to extract the value from the FOLIO data set.

#### field_format
_Only required when `field_type` is set to `DATE` or `STATIC`_
- In the case of `DATE` the format that the date should be transformed to. This is a python date format string.
    - For example `%Y%m%d` will format the date as `20220222`
    - For more information on the date format string see the [python documentation](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes)
- In the case of `STATIC` the value that should be used for the field. This is a static value that will be used for all records.
- In the case of `DYNAMIC` this field will be ignored.


## templates

Templates can be used to generate custom data structures or more complex data structures for export. These are handlebars templates that are saved to the `templates` directory.
more information can be found in the [templates](Templates.md) documentation.

## Practical examples

### Inserting Rows

This example uses the inline method to define the rows to be inserted.

```yaml {.line-numbers}
connectors:
  - name: "Airtable"
    connection_name: "AIR_TABLE_2"
    connector_type: "AIRTABLE"
    mapping_type: "INLINE"
    connector_action: "CREATE"
    field_data: "CHARGE_DATA"
    field_mapping:
      - field_name: "External ID"
        field_source: "feeFineId"
        field_type: "DYNAMIC"
      - field_name: "First Name"
        field_format: "DOE"
        field_type: "STATIC"
      - field_name: "Last Name"
        field_source: "patron.personal.lastName"
        field_type: "DYNAMIC"
      - field_name: "Fee Amount"
        field_source: "amount"
        field_type: "DYNAMIC"
      - field_name: "Material Type"
        field_source: "material.name"
        field_type: "DYNAMIC"
      - field_name: "Fine Type"
        field_source: "feeFineType"
        field_type: "DYNAMIC"
      - field_name: "Uploaded"
        field_type: "DATE"
        field_format: "%m/%d/%Y"
      - field_name: "Note"
        field_type: "STATIC"
        field_format: "This was added by the transfer automation system"
```

This example use all three for the `field_type` options, `STATIC`, `DYNAMIC` and `DATE`. A few things to note:
- When referring to a value in the FOLIO data you should use the format `patron.personal.lastName`. this would be the last name of the patron from the following JSON object
```json {.line-numbers}
{
  "patron": {
    "personal": {
      "lastName": "DOE"
    }
  }
}
```
- When using the `DATE` `filed_type` the string provided is a python date format. For example `%m/%d/%Y` will format the date as `02/22/2022`. The template must be enclosed in double quotes.
- the `StATIC` field type will insert the value as provided in the `field_format` field.
- The `field_name` has to match the field in the destination system, or in the case of a system that is accepting pure JSON this will be the key.

The above example will result in the following json being created:
```json {.line-numbers}
{
  "fields": {
    "External ID": "123456789",
    "First Name": "DOE",
    "Last Name": "DOE",
    "Fee Amount": 10.00,
    "Material Type": "Book",
    "Fine Type": "Overdue",
    "Uploaded": "02/22/2022",
    "Note": "This was added by the transfer automation system"
  }
}
```

### Updating Rows

This example uses the inline method to define the rows to be updated.

```yaml {.line-numbers}
  - name: "Airtable"
    connection_name: "AIR_TABLE_2"
    connector_type: "AIRTABLE"
    mapping_type: "INLINE"
    connector_action: "UPDATE"
    field_data: "CHARGE_DATA"
    filter_filed: "External ID"
    field_mapping:
      - field_name: "External ID"
        field_source: "feeFineId"
        field_type: "DYNAMIC"
      - field_name: "Remaining"
        field_source: "remaining"
        field_type: "DYNAMIC"
      - field_name: "Status"
        field_format: "Closed"
        field_type: "STATIC"
```

There are a few things to note:
- The `filter_field` is the field in the destination system that will be filtered against. This it is a simple equals check. The same row must be defined in the `field_mapping` section with the same name as in the `filter_field` field.
- The `field_mapping` section includes the data that will be updated in the destination system. 

The above example will result in the following json being created:
```json {.line-numbers}
{
  "fields": {
    "External ID": "123456789",
    "Remaining": 0.00,
    "Status": "Closed"
  }
}
```

### Deleting Rows

This example uses the inline method to define the rows to be deleted.

```yaml {.line-numbers}
  - name: "Airtable"
    connection_name: "AIR_TABLE_2"
    connector_type: "AIRTABLE"
    mapping_type: "INLINE"
    connector_action: "DELETE"
    field_data: "CHARGE_DATA"
    filter_filed: "External ID"
    field_mapping:
      - field_name: "External ID"
        field_source: "feeFineId"
        field_type: "DYNAMIC"
```
There are a few things to note:
- The `filter_field` is the field in the destination system that will be filtered against. This it is a simple equals check. The same row must be defined in the `field_mapping` section with the same name as in the `filter_field` field.
- The `field_mapping` section includes the data that will be deleted in the destination system.

The above example will result in the following json being created:
```json {.line-numbers}
{
  "fields": {
    "External ID": "123456789"
  }
}
```


