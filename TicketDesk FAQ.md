# TicketDesk Overview FAQ

## What is TicketDesk?
TicketDesk is a super-simplified help desk issue tracking application. It is designed primarily for small to mid-sized organizations servicing internal users. 

TicketDesk's mission is to enable nearly effortless issue submission and tracking, with as little overhead and complexity as possible.  

## What is the TicketDesk Project?

TicketDesk is an open source project hosted on CodePlex. There have been two major versions of the project so far:

* TicketDesk 2 is a C# web application written for the Microsoft ASP.NET MVC 2 platform. Other technologies involved include JQuery, .NET Framework 4.0. Entity Framework 4.0, LINQ to Entities, Managed Extensibility Framework, and SQL Server 2008/2005 (express or full).
  * TicketDesk 2.1 upgraded the application to target .Net 4.5 and the MVC 4 platform, and verified compatibility with SQL 2012 (express, localdb, and full editions).
* TicketDesk 1.x was the original ASP.NET 2.x webforms application written in C# on the .NET 3.x framework. The application was written as a single .NET project using the AJAX Control Toolkit, LINQ to SQL, and SQL Server 2005 (express or full).

## Why TicketDesk?

In over 19 years in the IT industry, I've been frustrated by issue trackers at companies of just about every size. Some were better than others, but even the best of them tend to be quite annoying. Often they seem to get in the way as much as they help.

Instead of making yet another help desk system that does what all the others do, I designed TicketDesk to challenge the fundamentals behind other help desk issue trackers. 

The result is that TicketDesk embraces the true nature of how help desks really work, rather than trying to serve the needs of some idealized fiction of what a help desk should be.

The core principals behind TicketDesk are:
* Ticket submission should be super fast and simple; ask as few questions as possible then get out of the way!  		
* A ticket should evolve as a natual conversation between users and the help desk. The system must enable frictionless participation from all parties at all stages of the ticket's life-cycle.
* Help Desks have a lot to do. The issue tracker should require as little administrative overhead as possible and place as little burdon on the help desk staff as it does the end-users.  
* You shouldn't have to train people how to use an issue tracker. The entire workflow should be obvious, simple, and effective. 		

## Why not TicketDesk?

I have a lot of faith in TicketDesk, but I would not pretend it can meet everyone's needs. Part of it's success is in keeping a very narrow focus on just the pure issue tracking features. If your organization is large, services external users, or bills for services then you should really consider other options instead.	

If you really do need features TicketDesk doesn't provide, then I recommend you take a look at HelpSpot. It's a good system for the most part, offers advanced features, is highly customizable, and is well supported by the vendor. 

## How did TicketDesk get started?

TicketDesk 1 was just a quick experimental project of mine. I needed to get some hands-on experience with new (at the time) Microsoft technologies like LINQ to SQL and the Ajax Control Toolkit. At the time of the original project, I only had about 10 days at 4 hours a day to spare for it. 	

At the time, I was also quite frustrated with the issue tracker that my company was using; a product called Census by MetaQuest. So an issue tracker seemed like a good experimental project. I also didn't have to do much design for an issue tracker. I've had years and years of first-hand experience with dozens of horrible issue trackers, so I already had a good idea how one should work . All I had to do was avoid the mistakes that the other guys always seemed to make.

So, with only 40 hours and a spec that took only about 10 minutes to slap together, I set out to conquer new technologies. I didn't actually expect to finish the whole project though. I just figured that I'd take it as far as I could, then stop when I ran out of time. 	

By the end of the experiment though, I was surprised to find that I had a fully functional issue tracker that was also quite good. So I decided to put another couple of weeks into polishing it up and documenting it, then I released it as an open source project on codeplex.

And that's how TicketDesk was born. My employer also started using it internally as a replacement for our old system and, we've been reasonably happy with it ever since.  

## What was the motivation for TicketDesk 2.1?

TicketDesk 1.x pretty good, but since it lacked a lot of up-front design it also had some architectural limitations. Additionally, it was based on the Ajax Control Toolkit, which turned out to be one of the worst technologies I've ever seen from Microsoft. I was able to work around it's many flaws and limitations enough for TicketDesk's immediate needs, but I was exceedingly unhappy with the toolkit. 

I also needed to get my hands dirty with the next round of new Microsoft technologies; notably the Entity Framework and ASP.NET MVC 2. Upgrading TicketDesk as I learned my way around the new platforms just seemed like a natural thing to do.	

And here we are!