The Selenium tests in this project run over a Selenium Grid. In order for the tests to run correctly, it requires some setup.

Download and install the software below on each machine that will be part of the Selenium Grid.

<hr />

Download and install the following software:

- Latest version of [Java](https://www.java.com/en/download/).
- Latest version of [Selenium Standalone Server](http://www.seleniumhq.org/download/) and save it to `C:\Selenium`.
- Latest stable version of [Node.js](https://nodejs.org/en/).
- Latest version of [Chrome](https://www.google.com/chrome/browser/desktop/index.html).
  - If you already have Chrome installed, you can update from the browser options: `Customize and Control Google Chrome > Settings > About`.
  - Or by simply entering `chrome://help/` on the url box of an open Chrome tab.
- Latest version of [ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/downloads) and save it to `C:\Selenium`.
- Latest version of [Firefox](https://www.mozilla.org/en-US/firefox/new/).
  - If you already have Firefox installed, you can update from the browser Help Menu: `Open Help Menu > About Firefox`.
- Latest version of [GeckoDriver](https://github.com/mozilla/geckodriver/releases) and save it to `C:\Selenium`.
- Latest version of [InternetExplorerDriver](http://www.seleniumhq.org/download/) and save it to `C:\Selenium`.
  - Go to `The Internet Explorer Driver Server` section and download either the 32 bit or 64 bit version, depending on the machine.
- Latest version of [MySQL Installer](https://dev.mysql.com/downloads/windows/installer/).
  - This is only required if you are planning on using the GUI portion of the project.
  - Please see [[Installing MySQL|Installing-MySQL]] for instruction on how to set up the db for this project.

<hr />

Once you have followed all the steps above, you should be to run the [Hub](Starting-the-Selenium-Hub.md) or [Node](Starting-the-Selenium-Nodes.md).

**Note:** The host machine can also be a node. You just need to run both bat files to start the hub and node on the same machine.