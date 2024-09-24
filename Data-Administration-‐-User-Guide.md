# Overview
With the introduction of Data Administration, permitted users will now have the flexibility to make database updates from
the product User Interface (UI) instead of running Structured Query Language (SQL) queries from the backend. The primary purpose of the Data
Administration is to empower all cloud users to independently update the database and provide a mechanism to track
the history of all changes made. The key features are:
* **Flexible Updates**: Data Administration allows users to select and update any database table.
* **Approval Mechanism**: Only approved updates are applied to the database, ensuring data integrity.
* **Configurable Access**: Users can configure which database tables are updatable through Data Administration.
* **History Log**: A comprehensive history log tracks all changes made to the database using Data Administration.

**Note**: The Data Administration should be considered a replacement for the current method of directly accessing the
database and running SQL queries. It is recommended to use this functionality only when there is no alternative
available through the application UI. Ideally, the aim is to move towards a state where there is minimal usage for Data
Administration.

Data Administration does not impose any restrictions, meaning there are no functional validations in place. It is intended
for use only by those who are knowledgeable about how and what data should be updated. Only basic, fundamental
database-level validations are supported. To effectively and safely use Data Administration, it is mandatory that users
complete the certification program.

# User Flow

![DCR_USER_FLOW2](https://github.com/user-attachments/assets/7b17527f-6303-4849-a9d0-58ddccc44c56)

# User Capabilities to use Data Administration

The following matrix provides the available user capabilities and their recommended assignments.
Capability Name | Capability Description | User Types
-- | -- | --
ApproveDCR | Users with this capability can approve or reject DCRs in Submitted status. **Note**: A user with an ApproveDCR capability, but without the CreateDCR capability, cannot modify a DCR in the submitted status. | Mfr
CreateDCR | Users with this capability can create new Data Change Requests (DCRs) and modify the existing ones that are available in Draft status. | Mfr
SetupDA| Users with this capability can access and configure Data Administration setup page. | Mfr
ViewDCR | Users with this capability can view both the DCR Summary page and the DCR Detail page, but they cannot create or approve the DCRs. | Mfr

**Note**: Only users with the sysadmincloud role can access Data Administration. This role grants capabilities based on the CloudDeployment property. While assigning a user with CreateDCR or ApproveDCR capability, make sure to also assign ViewDCR capability for access to Data Administration.

This extends to any kind of capability assignment, roles through UI or through prolinks (USER_ROLE, USER_CAP_MAPPING and PRO_USER_XML_IMPORT).

Capabilities can also be assigned to a user or a role using either Prolinks or Prolink XML. During the import process, set of access controls similar to those on UI screens exist ensuring that only sysadmincloud user can be assigned with DA capabilities. If the sysadmincloud capability is not assigned, the user will encounter the following error messages:

For USER_ROLE, the error message is '<name of the capability>' capability can be assigned to <sysadmincloud> user only
For USER_CAP_MAPPING, the error message is '<name of the capability imported>' capability can be assigned to <sysadmincloud> user only
For Pro_User_XML_import the error message is'<name of the capability imported>' capability can be assigned to <sysadmincloud> user only
**Note**: When you see any of the above error messages, evaluate whether the sysadmincloud capability can be assigned.

# Data Administration Setup Page
Users with SetupDA capability can see and access the Data Administration Setup by navigating to System Administration > Data Administration Setup. On this page, users can see a list of all tables (including custom tables, excluding mapping tables) available in the database. Users can select the tables that should be available for updates in the Data Administration. Only the selected tables on this page will be available under the picklist in the Select & update tab of the DCR Detail page.

To make the tables unavailable, or to have them appear in the picklist field on the Select & Update tab of the DCR Detail page, follow these steps:
Note: By default, all the tables except the tables related to quote, debit, POS, inventory, customer, Opp/Reg are in Unavailable status.

To make table unavailable, select the checkbox and click on Mark Unavailable action field. This will change their status from Available to Unavailable.
You can also select multiple tables at once and then click on Mark Unavailable in the header. The tables marked as Unavailable will not be available in the table selection picklist field on the Select & update tab of the DCR Detail page.
**Note**: The Data Administration Setup page displays all the tables in the database, except for mapping tables and those containing sensitive or security-related information. This restriction is implemented to prevent tampering with sensitive data. As a result, users will not find tables related to user profiles, user passwords, ADK-related data, properties, resources, system-related information, app server-related data, and logs.

# Data Change Requests Summary Page
Users can begin making database updates by creating a Data Change Request (DCR). Multiple updates can be grouped within a single DCR. It is generally recommended to combine related updates into one DCR.

Users can access the DCR Summary page by navigating to System Administration > Data Administration. On this page, users can find a list of all the DCRs created along with key details about each DCR. Users can also perform the following activities based on the assigned capabilities:

Access existing Data Change Requests

Create new Data Change Requests

## Access Existing Data Change Requests
The Data Change Requests Summary page, by default, lists all the DCRs created in the Data Administration, sorted by the modified date in descending order (from most recent to oldest). Users having access to this page are able to see all Requests - either created by the logged-in user or other users.

**Note**: Only users with any of the CreateDCR, ApproveDCR, ViewDCR capability can view the Data Change Requests Summary page.

## Create New Data Change Request
On the Data Change Requests Summary page, an Admin user with CreateDCR capability can create a new Data Change Request (DCR). 
To create a new DCR, follow these steps:

**Note**: The mandatory fields indicated with an asterisk (*).

1. Navigate to Welcome > System Administrator > Data Administration. Data Administration page appears.
1. Click on New Change Request.
1. Type the DCR Name and Description (Optional).
1. Select the Change Type and Effective Date.
1. Select the acknowledgment checkbox.
1. Click on Save to save the new DCR. The newly created DCR will appear in draft status on the Change Request Detail page.

# Data Change Requests Detail Page
Once a DCR is created, users with CreateDCR capability can start making the updates on the DCR Detail page.

Note: Users with the ViewDCR capability have read-only access to the DCR Detail page and cannot perform any actions on it.

## Navigation to DCR Detail Page
There are two ways to navigate to the DCR Detail page:

Navigate to System Administrator > Data Administration > New Change Request and create a new request. After saving the request, you will be taken directly to the DCR Detail page.
Or,

Navigate to System Administrator > Data Administration, then click on the DCR Name of an existing DCR on the DCR Summary Page. After clicking on a DCR Name, you will be taken to the DCR Detail page.

## Header
The header contains an overview of DCR information along with the other details like history, edit and submission for approval action.

The DCR page consists of the following header information: 

* DCR Name: Name provided by the user for the DCR. 
* DCR ID: Unique identifier autogenerated for a DCR. 
* Change Type: Type of the change the user intends to make in the database.
* Status: The current status of the DCR. 
* Effective Date: The date on which the user wants the approved updates to be published or committed to the database.

## Select & Update Tab
On the Select & Update tab, users can select the Table from the dropdown list (this list is as per the configuration on the Data Administration Setup page), select the transaction(s) and the column(s) which needs to be updated except Modified Date and Modified By columns and edit the cell to provide the new value. Users can make multiple database updates across different tables in a single DCR. Once an update is made, user can hover on the small triangle of the updated cell to view the original value if needed.

**Note**: The Modified Date and Modified By columns are disabled and hence users with any level of capability cannot make changes to these columns irrespective of the DCRs' status.

### Validation
* If user tries to provide an empty value to a numeric primitive data type field, then it throws an error message as Cannot accept empty value for a numeric field
* If user tries to provide a number value beyond its precision and scale defined in the database to a number data type field, then it throws an error message as Cannot exceed the precision of <precision> and the scale of <scale>
* If user tries to provide a string data type field with length beyond what is defined in database, then it throws an error message as Cannot exceed the maximum character limit of <max length>
* When a data type mismatch occurs, no error message is displayed. However, if an incorrect data type field is entered, it will not be accepted, and the value will automatically revert to its original value.

## Review Updates Tab
All final changes or updates made in the Select & Update tab are autosaved and listed for user review. If the updates are satisfactory, users with the CreateDCR capability can submit the final changes for approval. If the updates are not satisfactory, the user can return to the Select & Update tab to make the necessary adjustments, review them again on the Review Updates tab, and then submit for approval.

All changes are grouped by table or DB table name. By default, the changes are collapsed. Expand each table to review the changes under it.

The number in the brackets beside the Review Updates tab represents the total number of final updates in that DCR. The number in the brackets beside each table represents the total number of final updates made in that table.

# Working with Filters and Columns
From the Columns and Filters options, you can select or un-select the set of columns for which you want to see the information on the DCR Detail page in both the Select & Update tab and Review Updates tab.

## Filters 
From the Filters option, users can filter the requests based on the columns listed on the Data Change Requests Summary page. For fields description, refer to [Access Existing Data Change Requests](https://helpcenter.modeln.com/High_Tech/Revenue_Cloud_HT/Technical_Reference/Administration_and_Deployment%3A_RC_SE/System_Administration/System_Administration_Pages/Data_Administration_-_User_Guide#Access_Existing_Data_Change_Requests).

**Note**: Filters in Select & update tab will work based on original values and not the updated values. 

For example, let's consider a scenario where you are working with table named Quote, which contains columns for OID, Created Date, and End Customer OID and their original values are:

## Columns
From the  Columns  option, users can select or un-select the set of columns for which they want to see the information on the Data Change Requests Summary page. For fields description, refer to [Access Existing Data Change Requests](https://helpcenter.modeln.com/High_Tech/Revenue_Cloud_HT/Technical_Reference/Administration_and_Deployment%3A_RC_SE/System_Administration/System_Administration_Pages/Data_Administration_-_User_Guide#Access_Existing_Data_Change_Requests).

## Saved Filters in DCR
When making updates in a DCR, users may need to work with a specific set of records and use filters to narrow down their view. To streamline this process, especially if the same filters are needed for multiple changes, there is an option to save the filters for easy reuse.

Some guidelines while using saved filters in Data Administration.

**Select & Update tab**:

* Saved filters saved in the Select & Update tab are specific to this tab and table
* Saved filters created are available only to the user who created it
* Saved filters get adjusted based on table selection
* Default filters are specific to each table and should be applied automatically when that table is selected
* Note: There can only be one default saved filter per table.
* Saved filters retains both the selected columns and filters
* Saved filters are specific to each DCR throughout its lifecycle and even after publishing
* Deleting a saved filter will remove only the associated table

**Review Updates tab**:

* Saved filters saved in this Review updates tab are specific to this tab
* Saved filters created are available only to the user who created it
* Saved filters retains both the selected columns and filters
* Default filters are for the entire Review Updates tab and should be applied automatically when that table is selected
* Note: There can only be one default saved filter for this tab.
* Saved filters are specific to each DCR throughout its lifecycle and even after publishing
* Deleting a saved filter will remove only the associated table



























































































































































































































































































































































































































































































































































































































































































































