Deployment is EASY!

Go to your Azure portal and create a new SQL Azure database.
http://azure.microsoft.com/en-us/documentation/articles/sql-database-get-started/ 

Open the Nerds4Hire solution.

**Publish the Database**
Right Click the Database Project.  Click Publish.  Enter your database credentials:
Note: Use the fully qualified server name (sgsj9qr8d1.database.windows.net or similar)
Note: Use SQL Authentication
Note: You may get a firewall issue.  If you are on a public network (non corporate), this may be easily solved by going to your Azure dashboard, clicking on the SQL Database, Clicking Manage, say yes.  If you are on a corporate network, you may need to open a command prompt, get your ip address and manually allow the IP address and a port for your box.

Click Publish.

**Publish the Web Site**
Right click the web site project.  Click Publish.  Click on Azure Websites.  Enter your credentials.  Select a new website (or previously created one).  Select the database you already created (or a new one).  Click Publish!

THATS IT!
Tweet me with questions:
@DavidCrook1988

