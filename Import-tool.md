This tool allows to import resources and organizations from a CSV file.

# Configuration
Change the admin/configuration.ini file to specify on which input columns should the IsbnOrIssn be deduped for the import tool:

> [settings] 

> importISBNDedupingColumns="ISSN,EISSN,PrintISSN,OnlineISSN,Print ISSN,Online ISSN,ISBN,EISBN"

For a resource in the csv file, if there is a value in one of these column that match an existing isbnOrIssn, the resource won't be imported.

# CSV Format
The first line of the CSV file must be column headers, not data. 

Example:
`titleText,resourceURL,ISSN,EISSN,organization,role,parentResource`

Then, each line is a resource.

# Use

## First screen
The user must choose the file to upload and the CSV separator (comma, semi-column or pipe).


## Second screen
The user must choose which columns of the CSV file are to be used for import.
If a column header name matches a database column name, it will be automatically selected accordingly.

## Third screen
It's a report of:
  - the number of resources processed
  - the number of resources imported
  - the number of parents imported
  - the number of resources that have been attached to an existing parent
  - the number of organizations created
  - the number of resources that have been attached to an existing organization.

# Resources import rules
  - Resources are only created. If a resource already exists in Coral, it will not be updated

# Organizations import rules
  - If an organization is specified for a given resource, the import tool will check if the organization already exists. If not, it will be created. In both cases, the resource will be attached to it.
  - Organizations import works wheter the organization module is used or not.
  - If multiple organizations with the same name exists in Coral, the import tool will not attach the resource, and a warning will be issued.
  - A role can be specified.

# Parent resources import rules
  - If a parent resource is specified for a given resource, the import tool will check if the parent resource already exists. If not, it will be created. In both cases, the resource will be attached to it.
