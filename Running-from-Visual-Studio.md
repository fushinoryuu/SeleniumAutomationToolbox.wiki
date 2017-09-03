**Note:** Builds with VS2015 and later.

1. Navigate to the `SeleniumAutomationToolbox` directory.
2. Install the Paket dependencies:
   - First run `.paket\paket.bootstrapper.exe`
   - Then run `.paket\paket.exe restore`
3. Install the Node dependencies:
   - Run `npm install`
4. Navigate to the `SeleniumAutomationToolbox\src` directory and open the `AutomatedTests.sln` file.
5. Update the `src\Automation.Tests\App.config` file with the correct hub address.
   - If you are running the test locally, don't update the address for the Selenium Hub.
   - More information on configuration settings can be found **[[here|Updating-the-XML-File-Directly]]**.
6. Simply build the solution with `Ctrl + Shift + B`.
7. Then run the test cases through the Test Explorer in Visual Studio.