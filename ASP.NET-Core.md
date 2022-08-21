## Main method in asp.net core

In an ASP.NET Core project we have a file with name **Program.cs**. In this file we have a public static void Main() method

![image](https://user-images.githubusercontent.com/101117180/185800668-11d3cbf7-0355-4bf7-915e-b25fe92106a1.png)

Why do we have a **Main()** method in asp.net core application ?

Asp.net core application initially starts as a console application and the **Main()** method in **Program.cs** file is the entry point. When the runtime executes our application it looks for this **Main()** method and this where the execution starts. This **Main()** method configures asp.net core , starts it and at that point it becomes an asp.net core web application.

Take a look at the **Main()** method, it calls **CreateHostBuilder()** method passing it the command line arguments. As you can see, **CreateHostBuilder()** method returns an object that implements **IHostBuilder**. 

On this object, **Build()** method is called which builds a web host that hosts our asp.net core web application.
On the web host **Run()** method is called, which runs the web application and it begins listening for incoming HTTP requests.

**CreateDefaultBuilder()** method sets up a web host with certain defaults. As part of setting up a web host, Startup class is also configured using the **UseStartup()** extension method of **IHostBuilder** class.

![image](https://user-images.githubusercontent.com/101117180/185801107-d1ee82ae-30e9-4ff9-b497-8fae1e642c17.png)

**Startup** class does the following 2 very important things

* **ConfigureServices()** method configures services required by the application

* **Configure()** method sets up the application's request processing pipeline

## ASP.NET Core in process hosting
When an ASP.NET core application is executed, the .NET runtime looks for **Main()** method which is the entry point for the application. The **Main()** method then calls **CreateDefaultBuilder()** static method of the **Host** class. 

This **CreateDefaultBuilder()** method performs several tasks like 
* Setting up the web server 
* Loading the host and application configuration from various configuration sources
* Configuring logging

An ASP.NET core application can be hosted InProcess or OutOfProcess.

### InProcess hosting in ASP.NET Core
To configure InProcess hosting, add **<AspNetCoreHostingModel>** element to the app's project file with a value of InProcess
**<AspNetCoreHostingModel>InProcess</AspNetCoreHostingModel>**