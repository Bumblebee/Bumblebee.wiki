To get started with Bumblebee, let's do a simple example of logging in to a website and verifying that we have successfully logged in.

### 1. Install Libraries
In order to run the example, you will need to create a project in Visual Studio that is a class library.  After the project is created, you will need to install the appropriate libraries.  These should include a test library, Bumblebee, and any web drivers.  You could also include any assertions libraries that you prefer.  For the purpose of this tutorial, we will install [NUnit](https://www.nuget.org/packages/NUnit/2.6.4), [Bumblebee](https://www.nuget.org/packages/Bumblebee.Automation/), and the [Internet Explorer web driver] (https://www.nuget.org/packages/Selenium.WebDriver.IEDriver/).  

You can do this by running the following commands at the package manager console or by selecting the packages via the Tools/NuGet Package Manager/Manage NuGet Packages for Solution dialog.

```
PM> Install-Package NUnit -Version 2.6.4
PM> Install-Package Bumblebee.Automation
PM> Install-Package Selenium.WebDriver.IEDriver
```