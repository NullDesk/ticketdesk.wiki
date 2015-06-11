# Development Plan Overview

The current development plan covers releases from TicketDesk 2.5 through TicketDesk 3.0. TicketDesk 2.5 is the first intermediate step towards a fully modernized version of TicketDesk. By version 3.0, TicketDesk will be fully modernized to leverage the next-generation javascript UI frameworks on the front-end, powered by Microsoft's cloud capable and cross-platform asp.net server frameworks. 

#TicketDesk 2.5 

### General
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
* Technology Updates
 * Asp.net MVC 5 on .Net 4.5.2
 * Razor View Engine
 * Entity Framework 6.1.3
 * Aspnet.Identity Fraemwork
* Azure Deployment (optional)
 * Azure Web App 
 * Azure WebJobs
 * Azure Search
 * Azure Storage
 * Azure SQL