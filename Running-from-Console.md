**Note:** You don't have to restore the Paket dependencies since the Cake scripts do that for you.

1. Navigate to the `SeleniumAutomationToolbox` directory.
2. Update the `src\Automation.Tests\App.config` file with the correct hub address.
   - If you are running the test locally, don't update the address for the Selenium Hub.
   - More information on configuration settings can be found **[[here|Updating-the-XML-File-Directly]]**.
3. Make sure the **[[Hub|Starting-the-Selenium-Hub]]** and at least one **[[Node|Starting-the-Selenium-Nodes]]** are up and running.
4. Run the following command: `npm run build`.
   - Or you can also run the `build.ps1` file included in this repo.