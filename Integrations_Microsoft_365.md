# Authentication

# Application Specific settings

## Outlook

## Microsoft SharePoint Lists

### Filtering
if you wish to filter on a column in a list it MUST be indexed otherwise the filter will not work. This is a limitation of the SharePoint API.

Creating an indexed column can be done by going to the list settings and clicking on the column name. This will take you to the column settings page. From there you can click on the "Indexed" checkbox and save the changes.
This will create an index on the column and allow you to filter on it.

### Finding the site ID
Method 1: The site ID can be found by going to the site in SharePoint and clicking on the "Site Information" button in the top right corner. The site ID will be in the URL as `siteId=`.
Method 2: While on the main page of the site, modify the url by appending `_api/site/id`. The resulting XML data will have a key `Edm.Guid`; this is the site ID.

### Finding the list ID
The List ID is the name of the list including spaces.

### Field names
- The field names in SharePoint are case sensitive. This means that if the field name is `First Name` and you use `first name` in the mapping it will not work.
- Field names that include spaces will be have the spaces removed. For example `First Name` will be `FirstName` in the mapping.