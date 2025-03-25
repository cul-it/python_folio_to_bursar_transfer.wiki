The merge option allows you to combine multiple fields into a single field. This can be useful when you need to combine data from multiple sources into a single field or if you want to merger data from a value in a external json file.

## Merge Fields format

```yaml
CHARGE_MERGE_1 = {"merge_type":"FIELD", "load":false, "filter_field":false, "new_field":"fee_owner_id", "field_1":"ownerId", "field_2":"feeFineId", "field_deliminator":"|", "field_transform":"NONE"}
```

A more readable version of this is:

```yaml
CHARGE_MERGE_1 = {
    "merge_type": "FIELD",
    "load": false,
    "filter_field": false,
    "new_field": "fee_owner_id",
    "field_1": "ownerId",
    "field_2": "feeFineId",
    "field_deliminator": "|",
    "field_transform": "NONE"
}
```

_NOTE: The second format should not be used in the .env as it will not be read correctly_

## Naming conventions
- The merge action name should be \<\<PROCESS\>\>\_MERGE_\_\<\<NUMBER\>\>
    - \<\<PROCESS\>\> is either CHARGES or REFUNDS. This is used to determine which process the merge action is performed.
    - \<\<NUMBER\>\> is a unique identifier for the merge action. The number should be consecutive and start at 1 and not contain any gaps.

Merge actions are not required to be in order, but they will be ran in order. They are also required at all. If you wish to process the returned data without any merge actions, you can just admit merge from  the .env file.


## Fields
### merge_type 
- (**options**) `FIELD` or `FILE`
    - FIELD - this will combine two fields values into a single field separated by the given deliminator. 
    - FILE - This will use the defined field to match against the key in a separate JSON file and write that 'value" field contents of that file to the billing array..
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

## Practical examples

### Combine two fields into a single field

In this example we will combine two UUIDs into a single field separated by a pipe `|`. This will allow us to later match the combined ids to a an external file and pull in a new value.

```yaml
CHARGE_MERGE_1 = {
    "merge_type": "FIELD",
    "load": false,
    "filter_field": false,
    "new_field": "fee_owner_id",
    "field_1": "ownerId",
    "field_2": "feeFineId",
    "field_deliminator": "|",
    "field_transform": "NONE"
}
``` 
This will create a new field `fee_owner_id` and insert `<<UUID1>>|<<UUID2>>` where UUID1 is the value of `ownerId` and UUID2 is the value of `feeFineId`.

### Combine a field with a value from a JSON file

Building upon the first example we will pull in a value from a JSON file based on the combined UUIDs. 

```yaml
CHARGE_MERGE_2 = {
    "merge_type": "FILE",
    "load": "owners",
    "filter_field": "fee_owner_id",
    "new_field": "fee_owner_name",
    "field_transform": "NONE"
}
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