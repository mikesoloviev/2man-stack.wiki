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

Our aim is to create a tutorial and helper tools for
developers with junior-level knowledge and skills 
in the following areas:

* Principles of web app development
* C#
* ASP.NET Core
* TypeScript
* Angular
* SQL (very basic)

We believe it will be enough to start development,
quickly gain additional knowledge to progress to
a mid-scale web app, and enjoy the simplicity and 
aesthetics of the 2MAN Stack.

***

### Quick Start - Overview

This Wiki is a quick start guide for a 2MAN Stack
project: from setting up a development environment 
to building all essential parts of a web app.

**[Development Environment](./Development-Environment)**

How to download and install the development tools:
Visual Studio, .NET Core SDK, MySQL database.

**[Project Creation](./Project-Creation)**

How to create a web app project using Visual Studio
and its ASP.NET Core/Angular project template.

**[Project Setup Overview](./Project-Setup-Overview)**

The 2MAN project setup is required to turn the project
created using the ASP.NET Core/Angular project template
into 2MAN Stack project. It can be done manually 
(by running commands in an OS shell and editing code files) 
or it can be automated by our **2mantools** console application.

The project setup steps are outlined below.

**[Upgrade](./Upgrade)**

The **upgrade** step adds the Angular Materials and
MySQL libraries to the project.

**[Sign up](./Sign-up)**

The **sign up** step adds a user registration page
and all you need to run it: the web site navigation component,
the database service to connect to database, and the
database table definition file to create the database 
for the web site and map it to the Entity Framework 
classes during the **migrate** step.

**[Migrate](./Migrate)**

The **migrate** step takes the SQL script file and
run it on the database connected to the web site.
Then it maps (scaffolds) the database tables to
the Entity Framework classes.

**[Sign in](./Sign-in)**

Under development.

**[Email](./Email)**

Under development.

**[Secure](./Secure)**

Under development.


