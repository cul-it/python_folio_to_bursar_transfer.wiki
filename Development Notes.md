## Connectors

New connectors can be added by creating a class in the `connectors` directory. 

### Naming convention. 

- The file name must be snake_case and the class name must be PascalCase.
- The class name must be the same as the file name.

### Init

- The class must have an `__init__` method that takes the following parameters:
    - `env_key` - This is the start of the env variable holding you connection secrets.

There is no pattern to the what env variables are required and if needed one of them can be used to import the secrets of another set of secrets; See `share_point_connector.py` for an example of this.

### Required methods

#### write_rows
- The class must have a `write_rows` method that takes the following parameters:
    - `data` - The data to be written to the connector. This is a list of dictionaries.

The data will be formatted based on the YAML configuration file. In the case of `INLINE` formatting the data will be a flat dictionary object such as:
```json
[
    {
        "name": "John Doe",
        "age": 30,
        "city": "New York"
    },
    {
        "name": "Jane Doe",
        "age": 25,
        "city": "Los Angeles"
    }
]
```

Using a template will allow users to create a more complex data structure. It is your responsibility to ensure that the data is in the correct format for the connector and if needed breakign the data inot smaller peices to be sent to the connector.

#### update_rows
- The class must have a `update_rows` method that takes the following parameters:
    - `data` - The data to be updated in the connector. This is a list of dictionaries.
    - `filter_string` - The name of the field that the data should be filtered on as set in the YAML file.

The data will be formatted based on the YAML configuration file. In the case of `INLINE` formatting the data will be a flat dictionary object such as:
```json
[
    {
        "name": "John Doe",
        "age": 30,
        "city": "New York"
    },
    {
        "name": "Jane Doe",
        "age": 25,
        "city": "Los Angeles"
    }
]
```

Using a template will allow users to create a more complex data structure. It is your responsibility to ensure that the data is in the correct format for the connector and if needed breakign the data inot smaller peices to be sent to the connector.

#### delete_rows
- The class must have a `delete_rows` method that takes the following parameters:
    - `data` - The data to be deleted from the connector. This is a list of dictionaries.
    - `filter_string` - The name of the field that the data should be filtered on as set in the YAML file.
The data will be formatted based on the YAML configuration file. In the case of `INLINE` formatting the data will be a flat dictionary object such as:
```json
[
    {
        "name": "John Doe",
        "age": 30,
        "city": "New York"
    },
    {
        "name": "Jane Doe",
        "age": 25,
        "city": "Los Angeles"
    }
]
```
Using a template will allow users to create a more complex data structure. It is your responsibility to ensure that the data is in the correct format for the connector and if needed breakign the data inot smaller peices to be sent to the connector.