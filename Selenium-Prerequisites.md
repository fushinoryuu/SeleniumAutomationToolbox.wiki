The Selenium tests in this project run over a Selenium Grid. In order for the tests to run correctly, it requires some setup.

Download and install the software below on each machine that will be part of the Selenium Grid.

# Required Software

Download and install the following software:

1. Latest version of [Java](https://www.java.com/en/download/).
2. [Selenium Standalone Server](http://www.seleniumhq.org/download/) and save it to `C:\Selenium`.
3. Latest stable version of [Node.js](https://nodejs.org/en/).
4. [Chrome](https://www.google.com/chrome/browser/desktop/index.html)
   - If you already have Chrome installed, you can update from the browser options: `Customize and Control Google Chrome > Settings > About`.
   - Or by simply entering `chrome://help/` on the url box of an open Chrome tab.
5. [ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/downloads) and save it to `C:\Selenium`.
6. [Firefox](https://www.mozilla.org/en-US/firefox/new/)
   - If you already have Firefox installed, you can update from the browser Help Menu: `Open Help Menu > About Firefox`.
7. [GeckoDriver](https://github.com/mozilla/geckodriver/releases) and save it to `C:\Selenium`.
8. [InternetExplorerDriver](http://www.seleniumhq.org/download/) and save it to `C:\Selenium`.
   - Go to `The Internet Explorer Driver Server` section and download either the 32 bit or 64 bit version, depending on the machine.

Once you have followed all the steps above, you should be to run the [Hub](Starting-the-Selenium-Hub.md) or [Node](Starting-the-Selenium-Nodes.md).

**Note:** The host machine can also be a node. You just need to run both bat files to start the hub and node on the same machine.