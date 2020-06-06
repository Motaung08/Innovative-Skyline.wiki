Welcome to the Innovative-Skyline wiki!

'Innovative Skyline' is a group of students working together to design and develop a website for Steve James (Project owner). Our project is postgraduate tracker, a website which links post grad student to their supervisors. The website helps supervisors and students track the meetings and tasks given to students and allows sharing of resources.

The website is more front-end than back end. Which means we need to perfect a friendly user interface since most activities are more front-end. However, we will present the same level preference to all tiers because they all need to work properly for the website to function.  We will be taking inspiration from www.trello.com which is a task management website that most supervisors and students currently use.

This application will follow a MVC architecture pattern as illustrated below:
<img width="308" alt="The-MVC-architecture" src="https://user-images.githubusercontent.com/60687549/83936355-3d78a700-a7c3-11ea-98d2-7e0524a8c27d.png">

Where the example of the MVC architecture used is the 3 tier as illustrated below:
![](https://upload.wikimedia.org/wikipedia/commons/thumb/5/51/Overview_of_a_three-tier_application_vectorVersion.svg/400px-Overview_of_a_three-tier_application_vectorVersion.svg.png)

Further details of the chosen architecture:
We will be using Chrome as a web browser to view the Presentation tier as our chosen platform is also a Google product (flutter.io), the data tier will be handled by Firebase and the logic tier is being developed using flutter.io and android studio. The use and integration of various software’s in this project will ensure maximum efficiency.

Details on software:

---
Flutter is Google’s mobile UI framework for crafting high-quality native interfaces on iOS, Android and Web in record time. Flutter works with existing code, is used by developers and organizations around the world, and is free and open source. 
...
[https://flutter.dev/](https://flutter.dev/)
---

---
Firebase is a Backend-as-a-Service — BaaS — a next-generation app-development platform on Google Cloud Platform. Firebase uses a NoSQL database instead of a relational database.
...
[https://firebase.google.com/](https://firebase.google.com/)
---
SPRINT TWO ARCHITECTURE


Software Architecture:
Tracking Postgraduate Student Progress
Problem statement: Wits post-grad students are allocated supervisors to help them during their projects. A supervisor can be allocated multiple students and they find it hard to keep track of each student’s progress, meetings, task and deadlines.
Solution: A proposed solution is a post-grad tracker website which is a collaboration tool that organizes projects into boards. In one glance, a supervisor can tell what’s being worked on, whose working on what, and the progress of each task in a project. This is achieved by linking student and supervisors to each project.
The three tier architecture.

Presentation Tier- The presentation tier is the front end layer in the 3-tier system and consists of the user interface. This user interface is often a graphical one accessible through a web browser or web-based application and which displays content and information useful to an end user. The web application is built using the language Dart on Flutter.

Logical Tier: Also called the middle tier, logic tier, business logic or logic tier, this tier is pulled from the presentation tier. It controls application functionality by performing detailed processing.
Data Tier: Houses database servers where information is stored and retrieved. Data in this tier is kept independent of application servers or business logic.
1.1 Logical View

Audience: Designers, Programmers, Testing staff Area: Functional requirements, system layers
Describes the design of object model.

1.2  Development View

Audience: Programmers, code testers Area: software components, describes the modules and
subsystem divisions of the system.

1.4 Physical View
Audience: DB administrators, system engineers, deployment managers Area: Persistence- describes
architecturally significant persistent elements in the data model. Describes the mapping of the
software onto the hardware and shows the system’s distributed aspects.

2. Persistence
All the data will be saved in the central server. This is a relational database that implements the 3rd
normal form (MySQL).

2.1 Performance
(We don’t have performance rate for now)

2.2 Development tools:
The project incorporates many development tools:
Android Studio.

Flutter.
Database:  000webhost

3. Architecturally Significant Use Cases.


4. Logical (Class) View

This is a description of the logical view of the architecture. It describes the most important classes,
their organization in service packages and subsystems, and the organization of these subsystems
into layers. It also describes the most important use-case realizations, for example, the dynamic
aspects of the architecture. A class diagram is included to illustrate the relationships between
architecturally significant classes, subsystems, packages and layers.

4.1 Layering

The Postgraduate Tracker is divided into 3 layers. The layering model of the ESS application is based on associating each layer with a particular responsibility. This model was chosen because it separates various system responsibilities from one another so as to improve system development, re-usability and maintenance

