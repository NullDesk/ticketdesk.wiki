# Windows Server and IIS:

## Minimum Requirements:
- Windows Server 2008 or higher
- IIS 7.0 or higher
- SQL Server 2008 or higher 
  - Any version except SQL Compact Edition
- .Net Framework 4.5.2 or higher

> Note: Windows Update does not automatically upgrade Windows Server to .Net Framework 4.5.2. 
You can [dowload it from the Microsoft Download Center](https://www.microsoft.com/en-us/download/details.aspx?id=42643) and install it manually.*

## Recommended Platform:
- Windows Server 2012 or higher
- IIS 8.0 or higher
- SQL Server 2012 Standard Edition or higher
- .Net Framework 4.5.2 or higher

## Server Configuration

A full discussion of Windows Server and IIS configruation is far beyond the scope 
of this document. 

 - Make sure your server has all of the windows updates installed. 

 - Make sure you've installed the .Net Framework version 4.5.2. Windows Update does not 
automatically install the .Net Framework 4.5.2 on Windows Server, so you will need to 
install this manually.  You can [dowload it from the Microsoft Download Center](https://www.microsoft.com/en-us/download/details.aspx?id=42643).

 - Add the web server role (IIS) through Server Manager, and include the minimum set of role
features needed to host ASP.NET MVC web sites. Below is a screenshot showing the minimal server role features needed to host TicketDesk on 
Windows Server 2012.


> ![IIS Feature Selection](images/Server Role Features small.png)

