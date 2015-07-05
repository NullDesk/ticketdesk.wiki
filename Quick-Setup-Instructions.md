## Overview

These are basic instructions for installing a [pre-compiled distribution](https://github.com/NullDesk/TicketDesk/releases) of
TicketDesk 2.5 to a single Windows Server with IIS 8 or higher. 

This guide if for administrators who are already familiar with Windows Server, IIS, and deploying ASP.NET applicaitons.

## A few important notes:

- TicketDesk 2.5 was **not** designed for deployment to IIS based web farms or similar multi-instance deployments. If you want to 
ensure up-time by having a fail-over, it is recommended that you instead rely on an active-passive cluster type arrangement, or 
deploy to Azure. Azure deployments fully support scaling to multiple instances.
- For best results, do not install to the root of your server's default IIS website. This site's configuration is 
non-standard, and how it is setup varies from one version of IIS to another. Instead, stop the default site (or delete it), 
and create a new site for TicketDesk instead.
- You will not find information here about setting up SSL (Google it), but it is **strongly** recommended that you do install certificates and 
enable only SSL bindings.      

## Quick Setup for Windows Server and IIS

- Server Requirments:
  - Make sure IIS is installed with the options necessary to run Asp.Net MVC 5 applications
  - Make sure .Net Framework 4.5.2 is installed on the target server
  - Make sure you have access to SQL server 2008 or higher
    - The stock web.config is pre-set to use a locally installed instance of SQL Server 2012 **LocalDB**
    - You do not have to create a database in advance, TicketDesk's online setup utility can do that for you
    - Please go here for more information on [[Connection Strings, SQL Setup and Configuration |SQL-Server-Setup-and-Configuration]] 
- Create an IIS Web Site or right-click an existing site and select "Add Application" to create a new Virtual Directory
  - Select an existing application pool, or create a new one for use by TicketDesk 
  - Make sure theapplication pool uses the integrated mode pipeline
  - Make sure the application pool is set for .Net Framework 4.0
- Download the desired precompiled distribution from [GitHub releases](https://github.com/NullDesk/TicketDesk/releases) 
- Copy the contents of the zip file into the IIS site's physical folder
  - Make sure the application pool user has read access to the web site root folder and all sub-folders 
  (if using the default applicaiton pool identity, just grant the '[machine]\users' group the necessary permissions)
  - Make sure the application pool user has write access to the /app_data folder
- Edit the web.config in the site's root, and update the TicketDesk connection string to point to your SQL server instance
- Open a web browser, and browse to the web site's root URL
- The first-run-setup page should appear
  - Review the settings shown; make sure everything listed is accurate before continuing
  - Click the Create database button
  
  ## Quick Setup for Microsoft Azure
  
  There is no 'quick' setup for azure yet. 
  
  Before TicketDesk 2.5 reaches final release, we plan to include pre-built Azure Resource Manager templates for rapid and 
  repeatable deployment, as well as a 'Deploy to Azure' on GitHub.