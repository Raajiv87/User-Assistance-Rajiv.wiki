# Overview
With the introduction of Data Administration, permitted users will now have the flexibility to make database updates from
the product User Interface (UI) instead of running SQL queries from the backend. The primary purpose of the Data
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