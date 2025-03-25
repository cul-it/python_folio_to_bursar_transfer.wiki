Templates used by this system use the handlebars templating engine to process the data. This allows for the data to be formatted in a way that is useful to the end user. Some default templates have been include in the repo as an example of how they can be written.
Detailed information on how to use handlebars can be found in the [handlebars documentation](https://handlebarsjs.com/guide/).

This document will cover a few of the more common uses of handlebars in this system.

# Naming Conventions

- All handlebars templates should be saved in the `templates` directory.
- The file name must end in the `handlebars` extension in order to be loaded properly.

# DataSets
Both the charge and refund datasets use the same format, as sample can be found here: [[Data Sample]]. the basci format of each are:

```json {.line-numbers}
{
    
    "data": [
        {},{}
    ],
    "error_data": [
        {},{}
    ],
    "summary": {}
}
```
It is important to note that the `MERGE` function allows you to combine fields as well as pull in eternal data from a JSON file. This data will be exposed on the field that you define in that merge function; the field will be top level field.

When the `BOTH` option is used in the `EXPORT` function, the charge and refund data will be included in a single dataset. It is imporant to understand that this will require you to use the `charge` and `refund` fields in the handlebars template to access the data.
The returned data sett will look like this:

```json {.line-numbers}
{
    "charge": {
        "data": [
            {},{}
        ],
        "error_data": [
            {},{}
        ],
        "summary": {}
    },
    "refund": {
        "data": [
            {},{}
        ],
        "error_data": [
            {},{}
        ],
        "summary": {}
    }
}
```

# Custom Handlebars Functions

## format_date

A custom function that allows you to reformat date fields returned by the system. It can also be used to generate a current date.

```handlebars
{{format_date \<\<DATA\>\> \<\<FORMAT\>\> \<\<IMPORT_FORMAT\>\>}}
```

- \<\<DATA\>\> (required) - represents the date field you wish to reformat or the key word `NOW` to represent the current date.
- \<\<FORMAT\>\> (required) - represents the format you wish to reformat the date to. This should be a python date format string (e.g. `%Y%m%d`)
- \<\<IMPORT_FORMAT\>\> (optional) - represents the format of the date field you are importing. This should be a python date format string (e.g. `%Y-%m-%d %H:%M:%S`). If this field is not provided, the system will assume the date is in the ISO format, for example `2025-02-22T05:33:05.505+00:00`.

Information on python data formats can be found in the [python documentation](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes).

## left_pad

This function allows you to pad the left side of a string with a character of your choice. for example given a string `123` and a length of `5` with a character of 0 , the resulting string will be `00123`.

```handlebars
{{left_pad \<\<DATA\>\> \<\<LENGTH\>\> \<\<CHARTER\>\>}}
```

- \<\<DATA\>\> (required) - represents the data you wish to pad.
- \<\<LENGTH\>\> (optional) - represents the length you wish to pad the data to. If a length is not provided, the system will pad the data to 5 characters.
- \<\<CHARTER\>\> (optional) - represents the character you wish to use to pad the data. If this field is not provided, the system will use a space ' ' to pad the data.

## right_pad

This function allows you to pad the left side of a string with a character of your choice. for example given a string `123` and a length of `5` with a character of 0 , the resulting string will be `12300`.

```handlebars
{{right_pad \<\<DATA\>\> \<\<LENGTH\>\> \<\<CHARTER\>\>}}
```

- \<\<DATA\>\> (required) - represents the data you wish to pad.
- \<\<LENGTH\>\> (optional) - represents the length you wish to pad the data to. If a length is not provided, the system will pad the data to 5 characters.
- \<\<CHARTER\>\> (optional) - represents the character you wish to use to pad the data. If this field is not provided, the system will use a space ' ' to pad the data.

# Common Handlebars Functions

## {#each} 

```handlebars
{{#each \<\<DATA\>\>}}
    <MID>
{{/each}}
```

- \<\<DATA\>\> - represents either `data` for the charge data or `error_data` for the error data. This will loop through each item in the dataset and apply the template to each item.