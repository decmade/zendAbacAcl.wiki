# Manual Imports

With the default configuration, only users with the "siteadministrator" attribute set to a value of "1", "true", or "Y" will be able to access the manual import interface. Users with the proper attributes will see the "Imports" option in the dropdown list of actions available through their User Button as shown below:

![screenshot](http://www.zendabacacl.net/wp-content/uploads/2016/04/acl_top.png)

If this option is selected, the user will be routed to the Import Form as shown below:

![screenshot](http://www.zendabacacl.net/wp-content/uploads/2016/04/Selection_029.png)

In order to import users, the "Import Type" field must be set to "Users". The user then selects the "Browse" button to select the file to be imported. **All imports must be in the comma separated value or *.csv format with double quotes as text qualifiers.**

Just above the "Import Data" action button, you will see a checkbox that gives the user the option to "remove entities not included in uploaded file from the database". If this option is checked when a file is imported, the import process marks every user as removed by adding a "removed" date to their record, making them virtually invisible to the Acl module. The import is then processed and if a user that was marked as removed appears in the import file, the user's removed date will be cleared and they will again become visible to the module. This allows a site administrator to make certain that only the users in their import have access to the system if they prefer to provide a definitive list of users each time. Without this option selected, any users in the import will be appended to the currently active users and any active users will continue to have access to the system after the import unless they are explicitly marked inactive with the import.

The fields of the import file for users are listed below. Optional fields are identified with an "(optional)" modifier. If a field is not considered to be optional and it is not present in the import file, the import file will fail validation and not be applied to the system:

* **Identifier**

  _This is the unique identifier for each user in the system. The values in this column must be unique in the import file or the import validation routine will fail and cause the file not to be imported. If this column is missing or has an empty value on any row, the import validation routine will fail the entire file._

* **Credential**

  _This is the password to be set for the user **ONLY** if it is a new user with no password already set. The field is required for each user because the import process has no way to know prior to processing the particular row, if the user is a new user or an existing one. All users in the import must have a value here, but only those users who are new and have no password will be updated. You can think of this as the default password for each user._

* **Status (optional)**

  _Currently the status of each user is indicated by an integer. The default options are 0 = Inactive and 1 = Active. If you customize the module to include other status code values, then this field can help mark imported users with those different statuses. If this field is not present in the file, it is assumed that each user listed is to be an active user._

* **Active (optional)**

  _This field is a shortcut to the status field that is more human readable. A value of "Y", "true", or "1" in this column is interpreted as indicating that the status of the user is 1 = Active. All other values in this column are regarded as 0 = Inactive. If this field is not present in the file, it is assumed that each user listed is to be an active user._


# Automatic Imports #
## Coming Soon

Automatic importing capabilities are scheduled to be added with the next revision of the module. This will allow developers to use a console route to import data so that imports can be automated and scheduled as part of a nightly batch job process instead of having to manually import user files through the web interface.



