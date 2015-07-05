## Overview

TicketDesk is designed for wide compatibility with most editions of SQL Server, version 2008 or 
newer. This includes Express, Express LocalDB, Standard, Web, Enterprise, and DataCenter editions.

TicketDesk is not compatible with SQL Server Compact Edition (SQL CE).

[[Azure SQL Server is covered in a separate location here|Azure-SQL]]  
 
> *If SQL CE support is desired 
it is not terribly difficult to modify the source code for SQL CE compatibility, but you will need to 
modify the Entity Model classes in some cases, and generate new Entity Framework Migrations for SQL CE.*  

## Connection Strings

Connection strings for SQL Server are a very common source of trouble for many admins, 
and problems related to connection strings are by far the most commonly discussed topic 
in the online discussions.
 
The connection string is also the only setting that requires manual editing to the site's 
configuration file, and if not set correctly, nothing else in TicketDesk will work.

While this isn't a comprehensive guide to connection strings, we will cover the most 
common scenarios for TicketDesk here.

An excellent resource for information about connection strings and the various parameters can be found [at connectionstrings.com](http://www.connectionstrings.com/sql-server/)  


### Example Connection Strings

User-Instance Database with SQL Express 2014 **LocalDB**  

    connectionString="data source=(LocalDb)\MSSQLLocalDB;Integrated Security=SSPI;AttachDBFilename=|DataDirectory|TicketDesk.mdf"
   
User-Instance Database with SQL Express 2012 **LocalDB**  

    connectionString="data source=(LocalDb)\v11.0;Integrated Security=SSPI;AttachDBFilename=|DataDirectory|TicketDesk.mdf"
   
User-Instance Database with SQL 2008 Express & SQL 2008 R2 Express  

    connectionString="data source=.\SQLExpress;Integrated Security=SSPI;AttachDBFilename=|DataDirectory|TicketDesk.mdf"
   
SQL Logins with SQL 2014, 2012, 2008 R2 or 2008  - Express, Standard, Enterprise, etc.  

    connectionString="data source=server/instance;database=TicketDesk;user id=TicketDeskUser;password=TicketDeskUserPwd;

Trusted Connections with SQL 2014, 2012, 2008 R2 or 2008  - Express, Standard, Enterprise, etc.  

    connectionString=data source=server/instance;database=TicketDesk;trusted_connection=True"


### LocalDB and SQL Express 2008/2008 R2 - User Instance Databases (a.k.a. file databases):

LocalDB, SQL Express 2008, and SQL Express 2008 R2 support user instance databases, which are 
sometimes called a 'File based Database'.

What this means is that when the web application starts up, it will attach a database file to 
SQL Server. When the web application shuts down, it will detach that database file automatically. 
In web applications, the file is physically stored within the application's file system 
(in the /app_data folder).

User instance databases are great during development. You start your site, the database is 
automatically attached, and when you shut down it goes away --No mucking about with SQL 
management tools or anything. But these databases will run in a user-mode process instead of 
running as a windows service. Since Windows server is heavily optimized to favor services, 
these databases don't perform as well on production servers. There are also limits on how much 
data they can hold, and some SQL features aren't supported for user instance DBs. 

Fortunately, you can copy the database files and attach them to any other edition of SQL 
server if you find that the performance isn't acceptable or need additional features only 
available to the more capable SQL editions.   

User Instance databases are supported only by a few very specific SQL Server editions.
- SQL Server 2008 Express
- SQL Server 2008 Express R2
- SQL Server 2012 Express LocalDB
- SQL Server 2014 Express LocalDB

SQL Server 2012 Express and SQL Server 2014 Express **DO NOT** support user instance databases. 

This is a common point of confusion. SQL Express 2005 and 2008 supported both server managed 
databases, as well as user instance databases. 

Because Microsoft hates you, they decided in 2012 to split regular server managed databases from user instance databases into two different 
products. 

Starting with SQL 2012, user instances databases were moved to a new SQL edition called 'LocalDB', 
while SQL Express would support only server managed databases. To further confuse people, 
they decided at the last minute to tack on the word "express" to the product name for both 
editions.  

Connection strings for user instance databases will include the AttachDBFilename parameter, which 
identifies where to find the file to attach. The |DataDirectory| portion of the path will map
to the /app_data folder within the web application. You can also specify UNC or full local 
file paths.

### SQL Server Network Configuration
(coming soon)

### SQL Server Security Configuration
(coming soon)