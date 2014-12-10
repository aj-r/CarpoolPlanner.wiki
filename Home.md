Welcome to the CarpoolPlanner wiki!

# Setup

To start working on CarpoolPlanner, you will need a few things:

First, you need to clone this repository as well as my Rest and TextNow.Net repositories.

Second, you need a [[database|How-to-create-a-database]].

Third, read the [[configurations|Build-Configurations]] page to make sure you are building with the correct configuration. Basically, use the Debug configuration.

To run the web app, simply build and run the CarpoolPlanner project. You may need to have IIS installed on your computer as CarpoolPlanner uses IIS Express by default.

To run the notification service, build and run the CarpoolPlanner.NotificationService project. It is standalone, so you don't need IIS for it; just the .NET 4.5 framework (which comes with Windows 8 or Visual Studio) or the latest version of Mono.

# Contribution Notes

The web app is currently deployed on a Linux server, and it is running on ASP.NET Mono. As such, any code we write must be compatible with Mono.

# Issue Tracking

Try to let other people know what you are doing so multiple people don't work on the same thing. If you are working on an issue, assign it to yourself. Otherwise, create a new issue for what you are working on.