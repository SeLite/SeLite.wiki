## Background
SeLite needs integrating with new Selenium IDE. That's because Mozilla is changing its API (to "WebExtensions"). It's good for the users, but it brings temporary pain for developers of SeLite and Selenium IDE. Let's accept it. Due to a deadline by Mozilla, we have to do this by mid November 2017.

## Research
* Mozilla WebExtensions
  * [dev. docs](https://developer.mozilla.org/en-US/Add-ons/WebExtensions)
  * [new API](https://wiki.mozilla.org/WebExtensions/NewAPIs)
* New [Selenium IDE](https://github.com/SeleniumHQ/selenium-ide). It needs contribution to allow plugins.

## Research, migrate & test SeLite for new Selenium IDE
* First, run new Selenium IDE. See https://github.com/SeleniumHQ/selenium-ide/README.md.
* Then figure out how to integrate SeLite.