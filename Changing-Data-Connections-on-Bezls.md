
Unless otherwise noted, all Bezls in the Gallery are designed to allow you to easily point them to a different database than how they install by default (typically Excel).  In order to re-point a Bezl, follow these steps:

1. First review the 'Installation Notes' section of the Gallery item.  This section will tell you what columns your query will need to return along with any other noteworthy details.  Some Bezls, especially if they write or update data, will require that you also make edits in the custom designer and this section will describe those changes.

2. Review your plugin configuration where you intend to pull data from and make sure your desired data source is accessible.  Assuming most users will be wanting to connect to SQL Server, ODBC, or Salesforce, this entails defining your database connections, defining folders (contexts) where you will store .SQL query files, and authoring the actual .SQL file.  See https://github.com/bezlio/bezlio-plugins for documentation of all current plugins.

3. Now you should be ready to point the Bezl to the data source.  To do so, with the Bezl on screen go to 'Edit' and select 'Edit Data'.

![](https://cdn.rawgit.com/bezlio/bezlio-gallery/master/images/EditBezlDataConnection1.gif)

4. On the Edit Data screen, change the resource from Excel to whatever plugin or resource you wish and fill in the remaining fields through to the query name.  From here click 'Verify' and if no errors come back click 'Save'.

![](https://cdn.rawgit.com/bezlio/bezlio-gallery/master/images/EditBezlDataConnection2.gif)
