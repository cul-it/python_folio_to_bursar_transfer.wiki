**_Note: Not implemented at the time of writing_**

This is a small utility application can be ran using:

```bash
python ./utilities
```

There has a built in menu that allows you to access all the options below. Each script will build JSON files that can be modified used in the main system as filter criteria.

## Account Mappings
This option will build a json file with the following information:

```json {.line-numbers}
[
 <<ownerId>>|<<feeFineId>> : {
    "FeeFineOwner": "",
    "FeeFineName":""
 }
 ....
]
```

This file is used at our institution to store additional values that are needed in the templates for our bursar system. For example we add additional fields to make the following structure:

```json {.line-numbers}
[
 <<ownerId>>|<<feeFineId>> : {
    "FeeFineOwner": "",
    "FeeFineName":"",
    "ChargeAccount":"",
    "ChargeDescription":"",
    "CreditAccount":"",
    "CreditDescription":""
 }
 ....
]
```

## Fee/Fine types

This option pulls the fee fines types from FOLIO and generates the following JSON:

```json {.line-numbers}
[
    {"description": "Overdue fine","uuid": "9523cb96-e752-40c2-89da-60f3961a488d"},
    {"description": "Damaged","ownerID": "13eb0346-0a39-4651-8099-b99e01ba96df","uuid": "a532acb4-4fc5-495f-a870-401905b85f9f"},
    .....
]
```

## Patron types

This option pulls all user types into a JSON file. This file can then be edited to provide a list of users to check against of who fines you you would like to process.

```json {.line-numbers}
[
    { "uuid": "e48d4c66-4227-4490-8fe0-15d76d1db0e9" , "description": "Staff"},
    ....
]
```

## Material types

This option pulls and generates a list of material types that fee/fines can be filtered on.

```json {.line-numbers}
[
    { "uuid": "95c15b51-09e4-4dcd-b648-25e51cf6f156" , "description": "Book"},
    ....
]
```

## Loan types

This option pulls and generates a list of loan types that fee/fines can be filtered on.

```json {.line-numbers}
[
    { "uuid": "13eb0346-0a39-4651-8099-b99e01ba96df" , "description": "1-Day loan"},
    ....
]
```

## Transfer Accounts

## 