The merge option allows you to combine multiple fields into a single field. This can be useful when you need to combine data from multiple sources into a single field or if you want to merger data from a value in a external json file.

```yaml .{line-numbers}
mergers:
  charge_mergers:
    - ...
  credit_mergers:
    - ...
```

## Merge Fields format

```yaml
vars:
  run_env: "TEST"
  trans_active: true

mergers:
  charge_mergers:
    -  merge_type: "FIELD"
       load: false
       filter_field: false
       new_field: "fee_owner_id"
       field_1: "ownerId"
       field_2: "feeFineId"
       field_deliminator: "|"
       field_transform: "NONE"
  credit_mergers:
    -  merge_type: "FIELD"
       load: false
       filter_field: false
       new_field: "fee_owner_id"
       field_1: "ownerId"
       field_2: "feeFineId"
       field_deliminator: "|"
       field_transform: "NONE"
```


Mergers are required to be in order, as they will be processed in the order listed.
If you do not wish to use a merger, you can just leave the `mergers` array empty.

## vars Fields
The `vars` section allows you to set variables that can be used in the `jobs` section. This allows you to set a variable once and use it in multiple jobs.

## Fields

### merge_type 
- (**options**) `FIELD`, `FILE` or `API`
    - `FIELD` - this will combine two fields values into a single field separated by the given deliminator. 
    - `FILE` - This will use the defined field to match against the key in a separate JSON file and write that 'value" field contents of that file to the billing array..
    - `API` - this will use the defined field to match against the key in a separate API and write that 'value" field contents of that file to the billing array.
- What type of merge should be done. 

### load 
- (**options**) `false` or \<\<NAME\>\> of the JSON file to be imported
    - `false` will not load any file
    - \<\<NAME\>\> will load the file from the `data` directory. The file must be a JSON file and must be in the `dataSets` directory. 

### filter_field 
- `false` or \<\<NAME\>\> of the field that should be matched to the key in the JSON file.
    - `false` will not use a filter field
    - \<\<NAME\>\> will use the field from the data to match against the key in the JSON file.

### new_field 
- The field name where the changes are to be saved to. This can be the same value as the `filter_field`.
- for `API` this is the field name where the resulting api call data will be saved to.

### field_1 
-  First field when combining two current data fields

### field_2 
-  Second field when combining two  current data fields

### field_deliminator 
-  The deliminator to use when combining `filed_1` and `field_2`

### field_transform 
- (**options**) `NONE` | `COUNT`
    - NONE - No transformation is applied to the field
    - COUNT - The number of characters in the field is counted. This is useful for checking the length of a field.

### api_call
- The API call to be made. This is used when the `merge_type` is set to `API`. The API call must return a JSON object with the key being the value of the `filter_field` and the value being the value to be written to the `new_field`.
- The API call must be a valid URL and must return a JSON object. The API call must be in the format of `http://<host>:<port>/<path>`.

_Note: The API does not provide for any headers or cookie parameters to be passed. This means that the API call must be public and not require any authentication.
Calls to FOLIO will use the provided auth parameters already provided_

#### Parameters
- {{FOLIO}} - This will be replaced with the FOLIO host and port. This is used to make the API call to the FOLIO system.
- {{ID}} - This will be replaced with the value of the `filter_field`.

### api_action
- The API action to be performed. This is used when the `merge_type` is set to `API`. The API action must be a valid action that can be performed on the API call.
-(**options**) `INDIVIDUAL`, `FLATTEN`, `BATCH`
    - `INDIVIDUAL` - The API call will be made for each record in the data set. This is the default action.
    - `FLATTEN` - The API call will be made for each record in the data set and the results will be flattened into a single JSON object. This is useful when the API call returns a large amount of data and you want to reduce the size of the returned data.
    - `BATCH` - The API call will be made for each record in the data set and the results will be batched into a single JSON object. This is useful when the API call returns a large amount of data and you want to reduce the size of the returned data.

### api_root
- (**options**) `false` or \<\<NAME\>\> of the root key in the returned JSON object.
    - `false` will not use a root key
    - \<\<NAME\>\> will use the root key in the returned JSON object. This is used to extract the data from the returned JSON object.
    
## Practical examples

### Combine two fields into a single field

In this example we will combine two UUIDs into a single field separated by a pipe `|`. This will allow us to later match the combined ids to a an external file and pull in a new value.

```yaml {.line-numbers}
mergers:
    charge_mergers:
        -   merge_type: "FIELD"
            load: false
            filter_field: false
            new_field: "fee_owner_id"
            field_1: "ownerId"
            field_2: "feeFineId"
            field_deliminator: "|"
            field_transform: "NONE"
``` 
This will create a new field `fee_owner_id` and insert `<<UUID1>>|<<UUID2>>` where UUID1 is the value of `ownerId` and UUID2 is the value of `feeFineId`.

### Combine a field with a value from a JSON file

Building upon the first example we will pull in a value from a JSON file based on the combined UUIDs. 

```yaml {.line-numbers}
mergers:
    charge_mergers:
        -   merge_type: "FILE"
            load: "owners"
            filter_field: "fee_owner_id"
            new_field: "fee_owner_name"
            field_transform: "NONE"
``` 

**_owners.json_**
```json
{
    "156765453|87654178": {
      "FeeFineOwner": "Main Library",
      "FeeFineName": "Lost item fee",
      "ChargeAccount": 53768667,
      "ChargeDescription": "Main Library Lost Item Fee",
      "CreditAccount": 37837789,
      "CreditDescription": "Main Library Lost Item Fee"
    },
    "178743543|1867654": {
      "FeeFineOwner": "Branch Library",
      "FeeFineName": "Lost item fee (actual cost)",
      "ChargeAccount": 8768576576,
      "ChargeDescription": "Branch Library Lost Item Fee",
      "CreditAccount": 5676755768,
      "CreditDescription": "Branch Library Lost Item Fee"
    }
}
```

This will result in the returned data to contain the new key `fee_owner_name` with the embed json form the provided file. the resulting data structure would be similar to:

```json
{
    ....
    "fee_owner_id": "156765453|87654178",
    "fee_owner_name": {
      "FeeFineOwner": "Main Library",
      "FeeFineName": "Lost item fee",
      "ChargeAccount": 53768667,
      "ChargeDescription": "Main Library Lost Item Fee",
      "CreditAccount": 37837789,
      "CreditDescription": "Main Library Lost Item Fee"
    }
}
```

Since all fields in the returned data are accessible by the templating engine these new values could be accessed byt he templates as `{{ fee_owner_name.FeeFineOwner }}` or `{{ fee_owner_name.ChargeAccount }}`