**_Note: Not implemented at the time of writing_**

This is a small utility application can be ran using:

```bash
python ./utilities.py
```

There has a built in menu that allows you to access all the options below. There are scripts that will build JSON files that can be modified used in the main system as filter criteria. There are also a few scripts used to generate settings or token files that are used by the system.

# Settings Generation

## Microsoft 360 Token Generation
This option will generate a token file that can be used to authenticate against Microsoft 360. Multiple tokens can be generated or this script can be used to renew this token.
At the time of writing the maximum age of the certificate is 6-months, so this token may have to be re-generated at least every six months.

### OAuth Setup (Prerequisite)
_Form the 0s63 documentation:_ https://o365.github.io/python-o365/latest/getting_started.html#oauth-setup-prerequisite

1) Log in to the Microsoft Entra Admin Center
    - Visit https://entra.microsoft.com/ and sign in.
2) Create a new application and note its App (client) ID
    - In the left navigation bar, select Applications > App registrations.
    - Click + New registration.
    - Provide a Name for the application and keep all defaults.
    - From the Overview of your new application, copy the (client_id) Application (client) ID for later reference.
3) Generate a new password (client_secret)
    - In the Overview window, select Certificates & secrets.
    - Click New client secret.
    - In the Add a client secret window, provide a Description and Expiration, then click Add.
    - Save the (client_secret) Value for later reference.
4) Add redirect URIs
    - In the Overview window, click Add a redirect URI.
    - Click + Add a platform, then select Web.
    - Add https://login.microsoftonline.com/common/oauth2/nativeclient as the redirect URI.
    - Click Save.
5) Add required permissions
    - In the left navigation bar, select API permissions.
    - Click + Add a permission.
    - Under Microsoft Graph, select Delegated permissions.
    - Add the delegated permissions you plan to use (for example):
        - Mail.Read
        - Mail.ReadWrite
        - Mail.Send
        - User.Read
        - User.ReadBasic.All
        - offline_access
    - Click Add permissions.

# JSON File Generation

The script will prompt you for the following information:
- **Client ID**: The client ID of the application you created in the Microsoft Extra Admin Center.
- **Certificate Value**: The value of the Certificate you created.
- **Token Location**: The location where the token file should be saved. This should be a path to a directory on your local system.

The script will generate a authorization URl that needs to be opened in a browser. This will prompt you to log in to your Microsoft account and authorize the application. Once you have authorized the application you copy back the new url in the browser. The script will then generate a token file that can be used to authenticate against Microsoft 360.

This JSON file should not be saved in a public repo, and protected as it allows access yo the authorized Microsoft Account. The script may be placed in a secure folder on the server or in a S3 bucket.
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