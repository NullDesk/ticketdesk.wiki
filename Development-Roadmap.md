# Development Plan Overview

The current development plan covers releases from TicketDesk 2.5 through TicketDesk 3.0. TicketDesk 2.5 is the first intermediate step towards a fully modernized version of TicketDesk. By version 3.0, TicketDesk will be fully modernized to leverage the next-generation javascript UI frameworks on the front-end, powered by Microsoft's cloud capable and cross-platform asp.net server frameworks. 

#TicketDesk 2.5 

### Summary
2.5 is a complete re-design and re-write of the back-end application. The UI will be re-implemented to take advantage of the latest Asp.net MVC features, but the overall design and behavior will remain largely the same as previous TicketDesk versions. 

This version will support deployment to both IIS and Microsoft Azure.

### Limitations  
* In IIS deployments TicketDesk will support only single-instance web site configurations, while in Azure it will fully support multiple instance configurations. 
* TicketDesk will no longer support direct AD security integration. The 2.5 release will support only locally managed user accounts via the Aspnet.Identity framework. 

###Features

* User Features
 * Multiple-Projects
 * Watch/Follow ticket
 * Enhanced email (push notification)
  * Improved diagnostics
  * Improved configuration options
 * First-run setup wizard
* Technology Updates
 * Asp.net MVC 5 on .Net 4.5.2
 * Razor View Engine
 * Entity Framework 6.1.3
  * Database maintained automatically with EF Migrations
  * Automatic migration from legacy TicketDesk 2.1 databases
 * Aspnet.Identity Framework
* Azure Deployment (optional)
 * Azure Web App 
 * Azure WebJobs
 * Azure Search
 * Azure Storage
 * Azure SQL

#TicketDesk 2.6 

### Summary

This version will be dedicated almost exclusively to expanding the authentication and identity management system, with the secondary goal of finalizing any features that missed the 2.5 release deadline.

The identity rework will allow TicketDesk to be configured to delegate security to Azure AD, Active Directory Federation Service, and external organizational security providers.

###Features

* Azure AD integration via OpenID Connect, GraphAPI
* Active Directory support through ADFS and/or Azure Federation
* OAuth and related external providers (facebook, google, etc.)
* Custom roles/groups
* Custom role/group permissions

#TicketDesk 2.7

### Summary

TicketDesk 2.7 will be a system-wide framework update to the upcoming Asp.net 5 technology stack and Visual Studio 2015 project structures. The precise goals of this release have yet to be determined, largely because it is unclear how complete the initial release of EF 7 and the .Net Core 5 frameworks will be, and how much re-factoring will be necessary to fully adopt the new technology stack.

### Features

* Visual Studio 2015 projects
* Asp.net MVC 6
* EF 7 (if possible)
* .Net Core 5 (if possible)

#TicketDesk 2.8

### Summary

The 2.8 release will aim to bring in complete support for external user scenarios. 

### Features:
* Non-account holder ticket submissions
* Restricted views and activities for non-account holders
* Low-trust user accounts
* Ticket submission by email

#TicketDesk 3

### Summary

TicketDesk 3 will largely be a front-end only re-write. It will have a native JavaScript UI backed by either Aurelia or Angular 2.0, and the server-side presentation layer will be expanded to provide MVC 6 Web APIs with SignalR to support client operations.

### Features
* End-to-end language and internationalization
* Real-time UI updates
* Board view for ticket center