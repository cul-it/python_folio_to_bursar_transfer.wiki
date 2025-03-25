Reformatters are defined in the .env file are have been implemented to allow for end users manipulate the data that was returned by the FOLIO system. This is done by defining a series of reformat keys for botht he chrage and credit data.

## Reformatter format

```yaml
CHARGE_REFORMAT_1 = {"filter_field":"patron.externalSystemId", "type":"LEFT_STRIP", "search_for":"0", "replace_with":"", "new_field":"patron.externalSystemId"}
```
A more readable version of this is:

```yaml {.line-numbers}
CHARGE_REFORMAT_1 = {
    "filter_field":"patron.externalSystemId", 
    "type":"LEFT_STRIP", 
    "search_for":"0", 
    "replace_with":"", 
    "new_field":"patron.externalSystemId"
}
```
_NOTE: The second format should not be used in the .env as it will not be read correctly_


## Naming conventions
- The filter name should be \<\<PROCESS\>\>\REFORMAT\_\<\<NUMBER\>\>
    - \<\<PROCESS\>\> is either CHARGES or REFUNDS. This is used to determine which process the reformatter is used in.
    - \<\<NUMBER\>\> is a unique number for the reformatter. The number should be consecutive and start at 1 and not contain any gaps.

## Fields

### filter_field
- The field that holds record that should be reformated     

### type
 - (**options**) LEFT_STRIP | RIGHT_STRIP | REPLACE
    - RIGHT_STRIP - This will remove the characters from the right side of the string as defined by the search_for field. 
    - LEFT_STRIP - This will remove the characters from the left side of the string as defined by the search_for field. 
    - REPLACE - This will replace the search_for string with the replace_with string.

### search_for
 - What value should be searched for and/or what charter should be stripped from the left or right.

### replace_with
 - Used with `REPLACE` type. What the value should be replaced with.

### new_field
 - The field name where the changes are to be saved to. This can be the same value as the `filter_field`

## Practical examples

### Remove leading 0 from externalSystemId

At our institution our external ids are loaded with a leading 0. This is not needed by the bursar system and needs to be removed. 

```yaml {.line-numbers}
CHARGE_REFORMAT_1 = {
    "filter_field":"patron.externalSystemId", 
    "type":"LEFT_STRIP", 
    "search_for":"0", 
    "replace_with":"", 
    "new_field":"patron.externalSystemId"
}
```

This will transform a value in `patron.externalSystemId` from `000123456` to `123456`
If we wanted to remove leading and trailing 0's we could add another reformatter:

```yaml {.line-numbers}
CHARGE_REFORMAT_2 = {
    "filter_field":"patron.externalSystemId", 
    "type":"RIGHT_STRIP", 
    "search_for":"0", 
    "replace_with":"", 
    "new_field":"patron.externalSystemId"
}
```
This would remove all leading and trailing 0's from the `patron.externalSystemId` field resulting in `123456` from `000123456000`.

### Removing ',' from the title field

Titles can have ',' in them but when converted to a csv file this can lead to errors. We can remove these with the following reformatter:

```yaml {.line-numbers}
CHARGE_REFORMAT_3 = {
    "filter_field":"title", 
    "type":"REPLACE", 
    "search_for":",", 
    "replace_with":" ", 
    "new_field":"title"
}
``` 

This will reformate the title "Apples and Oranges, How to tell the difference" to "Apples and Oranges How to tell the difference".