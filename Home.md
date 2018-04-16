# 2MAN Stack

### Cross-platform web development with .NET Core, Angular, Angular Material, and MySQL

***

The goal of the project: to distill the existing technologies of modern web application development in order to make it possible to start a professional web app project with minimal initial learning and setup efforts on any of the popular desktop OS: Windows, macOS, Linux.

***

### Stack Parts

The main selection criteria:
* Cross-platform
* Easy to start development
* Ability to scale to an enterprise-level web app
* Ability to run in the cloud

**Database: MySQL**

Popular, easy to setup locally, supported on all major cloud platforms.
Moreover you can use MySQL both as relational and NoSQL data store
(we will cover only the former for now).

**Backend: ASP.NET Core**

The ASP.NET Core Web API is a mature backend platform, 
with rich libraries, well-performing, and simple to develop.
The Entity Framework (Microsoft's object-relational mapping
tool) makes it possible to use database without the need to learn
database programming.

**Frontend: Angular + Angular Material**

Angular is a responsive web frontend, which is also very simple to develop.
Its combination with the Angular Material UI component library 
brings the simplicity of frontend development to the level equal to
the ASP.NET Web Forms.

***

### Required Software Development Skills

Though the goal of the 2MAN Stack is to simplify the web development,
still a developer is required to have at least junior-level knowledge 
and skills in the following areas:

* Principles of web app development
* C#
* ASP.NET Core
* TypeScript
* Angular
* SQL (very basic)

We believe it should be enough to start development,
then quickly gain additional knowledge to progress to
a mid-scale web app, and enjoy the simplicity and 
aesthetics of the 2MAN Stack.

***

### Quick Start - Overview

This Wiki is a quick start guide for a 2MAN Stack
project: from setting up a development environment 
to building all essential parts of a web app.

**[Development Environment](./01-Development-Environment)**

How to download and install the development tools:
Visual Studio, .NET Core SDK, MySQL database.

**[Project Creation](./02-Project-Creation)**

How to create a web app project using Visual Studio
and its ASP.NET Core/Angular project template.

**[Project Setup Overview](./03-Project-Setup-Overview)**

The 2MAN project setup is required to turn the project
created using the ASP.NET Core/Angular project template
into 2MAN Stack project. It can be done manually 
(by running commands in an OS shell and editing code files) 
or it can be automated by our **2mantools** console application.

The project setup steps are outlined below.

**[Upgrade](./04-Upgrade)**

The **upgrade** step adds the Angular Materials and
MySQL libraries to the project.

**[Seed](./05-Seed)**

The **seed** step adds the database connection string
to the settings file and then creates an initial (or seed) 
SQL script file, which contains the code to create the database 
for the web site and add the Account table to the database.
The table will be used in the **sign up** and **sign in** steps.

**[Migrate](./06-Migrate)**

The **migrate** step takes the SQL script file and
run it on the database connected to the web site.
Then it maps (scaffolds) the database tables to
the Entity Framework classes. Also it create the 
database service to connect to database, if it
was not created at a previous migrate steps.

**[Sign up](./07-Sign-up)**

The **sign up** step adds a user registration page
and all you need to run it: the web site navigation component,
the database service to connect to database, and the
database table definition file to create the database 
for the web site and map it to the Entity Framework 
classes during the **migrate** step.

Now your web site is ready for a test run.

The following steps are optional and needed only
if you want to add more features to your web site
and/or publish it to the cloud.

**[Sign in](./08-Sign-in)**

How to protect certain pages of your web site
from unauthorized access.

**[Email](./09-Email)**

How to add the cloud email service to the web site.

**[Secure](./10-Secure)**

How to encrypt passwords and protect sensitive
API calls by authorization.

**[Deploy](./11-Deploy)**

How to deploy the database to the cloud.

**[Publish](./12-Publish)**

How to publish the web site to the cloud.

