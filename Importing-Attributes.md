# Manual Imports

With the default configuration, only users with the "siteadministrator" attribute set to a value of "1", "true", or "Y" will be able to access the manual import interface. Users with the proper attributes will see the "Imports" option in the dropdown list of actions available through their User Button as shown below:

![screenshot](http://www.zendabacacl.net/wp-content/uploads/2016/04/acl_top.png)

If this option is selected, the user will be routed to the Import Form as shown below:

![screenshot](http://www.zendabacacl.net/wp-content/uploads/2016/04/Selection_029.png)

In order to import attributes, the "Import Type" field must be set to "Attributes". The user then selects the "Browse" button to select the file to be imported. **All imports must be in the comma separated value or *.csv format with double quotes as text qualifiers.**

Just above the "Import Data" action button, you will see a checkbox that gives the user the options to "remove entities not included in uploaded file from the database". If this option is checked when a file is imported, the import process marks every existing attribute as removed by adding a "removed" date to their record, making them virtually invisible to the Acl module. The import file is then processed and if an attribute that was marked as removed appears in the import file, the attribute's removed date will be cleared, it's value updated to the value in the import file, and it will again become visible to the module. This allows a site administrator to make certain that only the user attributes in their import persist in this the system if they prefer to provide a definitive list of attributes in the import each time. Without this option selected, any attributes in the import will be appended to the currently active attributes.

The fields of the import file for attributes are listed below. Optional fields are identified with an "(optional)" modifier. If a field is not considered to be optional and it is not present in the import file, the import file will fail validation and not be applied to the system:

* **Identifier**

  _This is the unique identifier of the user in the system that the attribute applies to. If a value in this field does not match the unique identifier of an existing user, the record will be skipped during processing._

* **Name**

  _This is the name of the attribute that you would like to set with this file._

* **Value**

  _This is the value of the attribute that you would like assigned with this import._

# Automatic Imports #
## Coming Soon

Automatic importing capabilities are scheduled to be added with the next revision of the module. This will allow developers to use a console route to import data so that imports can be automated and scheduled as part of a nightly batch job process instead of having to manually import user files through the web interface.



