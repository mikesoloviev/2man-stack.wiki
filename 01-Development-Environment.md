# Development Environment

**Instructions on the step-by-step manual initial setup of the stack parts**

***

### Development Environment

**.NET Core and Visual Studio**

* Go to the [Microsoft .NET Downloads](https://www.microsoft.com/net/download/) page
* Download and install both _Visual Studio_ and _.NET Core SDK_

**MySQL**

* Go to the [Download MySQL Community Server](https://dev.mysql.com/downloads/mysql/) page
* Choose _Recommended Download: MySQL Installer_
* Download and run _MySQL Installer_
* When prompted enter the password for the root user
  * We use _mapleace_ for our examples
  * If you want to use a password of your choice don't forget to edit the database connection string in _appsettings.Development.json_

**MySQL Shell for 2MAN Tools**

If you are planning to use [2MAN Tools](https://github.com/mikesoloviev/2man-tools) 
to automate web development, then there is an additional step in MySQL installation: 
you have to add the path to the MySQL Shell to the _PATH_ variable.

If you are using Windows:

* Open _Window Settings_, e. g. by pressing the key combination: &#x2756; **I**
* Search for: _Environment Variables_
* Select from the search result: _Edit environment variables for your account_
* In _Environment Variables_ dialog select _Path_ and click _Edit_
* In _Edit environment variable_ dialog click _New_ and enter the path to MySQL Shell 
  * It should be like this: _C:\Program Files\MySQL\MySQL Shell 1.0\bin_
* Click _OK_