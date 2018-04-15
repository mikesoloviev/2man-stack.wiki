# Development Environment Setup

**Instructions on the step-by-step manual initial setup of the stack parts**

***

### Development Environment

**MySQL**

* Go to the [Download MySQL Community Server](https://dev.mysql.com/downloads/mysql/) page
* Choose _Recommended Download: MySQL Installer_
* Download and run _MySQL Installer_
* When prompted enter the password for the root user

**.NET Core**

* Go to the [Microsoft .NET Downloads](https://www.microsoft.com/net/download/) page
* Download and install both _Visual Studio_ and _.NET Core SDK_

**Angular + Angular Material**

* They are installed per project (see below)

***

### Project

Open Visual Studio

**Create new project**
* Menu
  * File > New > Project
* New Project dialog
  * Select Visual C# > .NET Core > ASP.NET Core Web Application
  * Enter name MyWebApp
  * Click OK


  New ASP.NET Core Web Application dialog
    Select ASP.NET Core 2.1
    Select Angular

Open Package Manager Console windows via menu:
  Menu
    Tools > NuGet Package Manager > Package Manager Console

Open Command Prompt window (CP)
  For Windows
    Press Windows Keyboard Key + R
    Type cmd
    Click OK
    Navigate to ClientApp in the project folder, e.g. type:
    cd \Users\YourName\source\repos\MyWebApp\MyWebApp\ClientApp

Setup the project for the first time
  Run in PM
    dotnet restore
  Run the project, e.g. via menu
    Debug > Start debugging
  Stop running the project, e.g.
    Close browser window

Install MySQL libraries
  Run in PM
    Install-Package Microsoft.EntityFrameworkCore.Tools -Version 2.1.0-preview1-final
    Install-Package Pomelo.EntityFrameworkCore.MySql

Install Angular Material
  Run in CP (the project directory)
    npm install --save @angular/material @angular/cdk
    npm install --save @angular/animations
    npm install --save hammerjs
