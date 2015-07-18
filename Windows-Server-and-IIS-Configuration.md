
## Minimum Requirements:
- Windows Server 2008 or higher
- IIS 7.0 or higher
- SQL Server 2008 or higher 
  - Any version except SQL Compact Edition
- [.Net Framework 4.5.2 or higher](https://www.microsoft.com/en-us/download/details.aspx?id=42643)

## Recommended Platform:
- Windows Server 2012 or higher
- IIS 8.0 or higher
- SQL Server 2012 Standard Edition or higher
- [.Net Framework 4.5.2 or higher](https://www.microsoft.com/en-us/download/details.aspx?id=42643)

## Server Configuration

A full discussion of Windows Server and IIS configuration is far beyond the scope 
of this document, but here are the minimum steps you should perform to ensure your environment is capable of hosting TicketDesk. 

 - Make sure your server has all of the windows updates installed. 

 - Make sure you've installed the [.Net Framework version 4.5.2](https://www.microsoft.com/en-us/download/details.aspx?id=42643). Windows Update does not 
automatically install the .Net Framework 4.5.2 on Windows Server, so you will need to 
install this manually.  .

 - Add the web server role (IIS) through Server Manager, and include the minimum set of role
features needed to host ASP.NET MVC web sites. Below is a screenshot showing the minimal server role features needed to host TicketDesk on Windows Server 2012. You may select different options depending on the needs of your environment.


> ![IIS Feature Selection](images/Server Role Features small.png)

