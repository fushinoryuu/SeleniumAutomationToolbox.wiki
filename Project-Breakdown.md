# Visual Studio Solution

There are six projects in the solution:

1. Automation.Database - This project contains the database model that all the other projects will reference if they need to connect to the db.
2. Automation.Framework - The framework containing the Page Objects used to build the automation tests.
3. Automation.Gui - A simple web app used to updated the configurations for the Selenium tests.
4. Automation.Selenium - Wraps the Selenium WebDriver and reads the setting the db or the App.config file.
5. Automation.Tests - The NUnit tests created using the Framework & Selenium projects.
6. Automation.Xml - Gets the information from the db and generates a new App.config file.