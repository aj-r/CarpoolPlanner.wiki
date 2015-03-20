Welcome to the CarpoolPlanner wiki!

# Setup

To start working on CarpoolPlanner, you will need a few things:

First, you need to clone this repository as well as my Rest repository.

Second, you need a [[database|How-to-create-a-database]].

To run the web app, simply build and run the CarpoolPlanner project. You will probably need to have IIS installed on your computer; CarpoolPlanner uses IIS Express by default.

To run the notification service, build and run the CarpoolPlanner.NotificationService project. It is standalone, so you don't need IIS for it; just the .NET 4.5 framework (which comes with Windows 8 or Visual Studio) or the latest version of Mono.

# Contribution Notes

The web app is currently deployed on a Linux server, and it is running on ASP.NET Mono. As such, any code we write must be compatible with Mono.