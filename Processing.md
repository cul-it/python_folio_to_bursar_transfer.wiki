The transfer action describes how data should be processed by the backend system. Users can select any of the fee/fine actions available in folio. It is important to not that only if an action is available in folio it will be available via this interface.

```yaml {.line-numbers}
processors: 
  - ...
```

## Processing example

```yaml {.line-numbers}
vars:
  run_env: "TEST"
  trans_active: true

processors: 
  - name: "Transfer"
    action_type: "TRANSFER"
    payment_method: "Bursar"
    service_point_id: "7495d2e3-1e4b-4b6d-9f3b-1f4b1f0b1b6d"
    user_name: "app_test"
    comments: "STAFF : automated system"
    filters: 
        -   name: "FineType"
            error_message: "Wrong Fee Fine Type"
            load: "FeeFineTypes"
            flatten: true
            filter_field: "feeFineId"
            field_transform: "NONE"
            filter_operator: "IN_FILE"
            filter_value: ""
            log_error: false
    stop_processing: true
    process_active: true
```

## vars Fields
The `vars` section allows you to set variables that can be used in the `jobs` section. This allows you to set a variable once and use it in multiple jobs.

Processors are required to be in order, as they will be processed in the order listed.
If you do not wish to use a processor, you can just leave the `processors` array empty.

## Fields

### name 
- The name of the processor. This will be used in the count data returned by the backend system.

### action_type
- (**options**) `TRANSFER`, `WAIVE`, `REFUND` or `PAY`
    - `TRANSFER` will transfer the fee/fine to a "transfer" account inside of FOLIO.
    - `WAIVE` will waive the fee/fine
    - `REFUND` will refund the fee/fine
    - `PAY` will pay the fee/fine

### payment_method
- The value of this field changes based on the value in `action_type`
    - `TRANSFER` - The name of the FOLIO transfer account should be given; this can be found in `Settings` -> `Users` -> `Transfer accounts`
    - `WAIVE` - The "Waive" reason to use when waiving the fee/fine; this can be found in `Settings` -> `Users` -> `Waive reasons`
    - `REFUND` - The "refund" reason to use when refunding the fee/fine; this can be found in `Settings` -> `Users` -> `Refund reasons`
    - `PAY` - The payment method to use when paying the fee/fine; this can be found in `Settings` -> `Users` -> `Payment methods`

All values are entered as a string.

### service_point
- The UUID of the service point to use when processing the fee/fine. This can be found in `Settings` -> `Tenant` -> `Service points`

This will be the service point identified as where the transaction was processed.

### user_name
- The username of the user who is processing the fee/fine. This is used to identify who processed the fee/fine.

This can be a User account or soem other test as it is not validated against the system.

### comments
- The comments to add to the fee/fine action. This is used to identify why the action was taken.

### filters
- Filters use the same format as the [[Filters]] and can be used to filter out data that should be processed. 

### stop_processing
- (**options**) `true` or `false`
    - `true` if selected this means that no other processing will be performed on this fee/fine.
    - `false` if selected this means that the fee/fine will continue to be processed by the system.

### process_active
- (**options**) `true` or `false`
    - `true` if selected this means that the fee/fine will be processed by the system.
    - `false` if selected this means that the fee/fine will not be processed by the system but a pre-flit will be returned as well as the url and body that would have been sent.
- default is `true`

_`false` is used for testing if processing functions without changing data._