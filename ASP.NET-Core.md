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
To configure InProcess hosting, add **AspNetCoreHostingModel** element to the app's project file with a value of InProcess

![image](https://user-images.githubusercontent.com/101117180/185801575-6788d028-05fb-4d1f-8921-025225aa101a.png)

In case of InProcess hosting, CreateDefaultBuilder() method calls **UseIIS()** method and host the app inside of the IIS worker process (w3wp.exe or iisexpress.exe). 
* From a **performance standpoint**, InProcess hosting delivers significantly higher request throughput than OutOfProcess hosting
* In the case of IIS, the process name that executes the app is **w3wp** and in the case of IIS Express it is **iisexpress**
* To get the process name executing the app, use **System.Diagnostics.Process.GetCurrentProcess().ProcessName**
* When we are run the project from Visual Studio it uses IISExpress by default. 
* IIS Express is a lightweight, self-contained version of IIS, optimized for application development. We do not use it for production. In production we use IIS.

### With out of process hosting
* There are 2 web servers - An **internal web server** and an **external web server**. We will discuss out of process hosting in detail in our next video.
* The internal web server is **Kestrel** and the external web server can be IIS, Nginx or Apache.
* With **InProcess hosting**, there is only **one web server** i.e the IIS that hosts the asp.net core application. 
* So, **we do not have the performance penalty** of proxying requests between internal and external web server.

### What is Kestrel?
Kestrel is a cross-platform web server for ASP.NET Core. It is supported on all platforms and versions that .NET Core supports. It is included by default as internal server in ASP.NET Core. Kestrel can be used, by itself as an edge server i.e Internet-facing web server that can directly process the incoming HTTP requests from the client. In Kestrel, the process used to host the app is **dotnet.exe**.

When we run a .NET Core application using the .NET Core CLI (Command-Line Interface), the application uses **Kestrel as the web server**. 

**To run our asp.net core application using the .NET Core CLI.**
* Fire up Windows Command Prompt
* Change the directory to the folder that contains your asp.net core project and execute **dotnet run** command
* D:\GitHub\Projects\ASP-NET-Core\ASPNETCoreWebApplication>**dotnet run**
* After the .NET Core CLI builds and runs the project, it shows the URL using which we can access the application. In my case the application is available at http://localhost:5000

In case of Kestrel, the process used to host and execute the app is **dotnet.exe**. So when we navigate to **http://localhost:5000**, we will see the project name **ASPNETCoreWebApplication** displayed.

![image](https://user-images.githubusercontent.com/101117180/185802139-cb98100e-ea8e-4565-b232-358eba3e135a.png)
