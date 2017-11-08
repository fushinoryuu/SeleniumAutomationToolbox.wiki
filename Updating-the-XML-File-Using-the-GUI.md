- Run MySql Installer:
  - Use the default developer install and use the default values for the install.
  - For the root account, you can use `root` as the password.
- Open MySQL Workbench.
  - Open the default local instance of MySQL.
  - Open and run the [db setup script](https://github.com/fushinoryuu/SeleniumAutomationToolbox/blob/master/resources/db_setup.sql) included in the project.
- Navigate to the `SeleniumAutomationToolbox` directory; install the Paket and Node dependencies [[like shown here|Running-from-Visual-Studio]].
- Navigate to the `SeleniumAutomationToolbox\src` directory and open the `AutomatedTests.sln` file.
- Simply build the solution with `Ctrl + Shift + B` and press `F5` to run the GUI.
  - If the web application doesn't start up, make sure you set `Automation.Gui` as the startup project in Visual Studio.

**Note:** If you run the db setup script, you will have one configuration seeded into the DB. You can save as many configurations as you want, but it will only run the configuration that marked as "Is Active". The active configuration can be easily found since it will be highlighted in green.

If there is no active configuration, the App.config file generated will have empty values and the driver will run using the defaul settings. Please see [TestSettingsReader.cs](https://github.com/fushinoryuu/SeleniumAutomationToolbox/blob/master/src/Automation.Selenium/TestSettingsReader.cs) file for how default values are determined.