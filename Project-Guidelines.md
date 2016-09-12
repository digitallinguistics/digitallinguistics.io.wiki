# General Coding Guidelines
* Use the latest version of [Node Current](https://nodejs.org/en/download/current/), not LTS.
* Use the latest stable JavaScript syntax, and use compilers (like [Babel](https://babeljs.io/)) to make the code backwards compatible.
* Use [Jasmine](http://jasmine.github.io/) for unit testing. Whenever you fix a bug, write a regression test. Write separate unit tests and integration tests (a test that calls an API is an integration test).
* Code should be tested against Firefox, Chrome, Edge, and Safari for desktop and mobile ([Browser Sandbox](https://turbo.net/browsers) is a good cross-browser testing tool). **NB:** Consider [BrowserStack](https://www.browserstack.com/) in the future.
* Follow the [DLx Style Guidelines](https://github.com/digitallinguistics/dlx-org/wiki/Style-Guidelines) when writing code.
* Avoid using libraries or packages whenever possible. This is because:
  - DLx aims to have a user-friendly code base that is easy for developers to understand, extend, and contribute to. Using vanilla JavaScript whenever possible means that developers do not have to learn new libraries to understand our code.
  - Often only a few functions are needed from the library, and this is not worth the resource cost of adding in the entire dependency.
  - It makes maintenance and managing dependencies much simpler.
* If you do need to use a package/library, consider finding just the relevant part of the code base, taking the time to understand it, and copying or reusing that, rather than adding the entire library as a dependency.
* Using a package/library is okay if the task requires a high level of technical or specialty knowledge, or involves potential security risks (e.g. a library for generating and parsing JSON Web Tokens).
* Frameworks (e.g. Backbone, Express) must be approved by the other developers working on that component of the project before being used, because they involve a learning curve.

# Issue Labels

**Type Labels**
* *bug* (#fc2929) - for bugs
* *docs* (#5319e7) - tasks or questions having to do with documentation
* *duplicate* (#cccccc) - a duplicate question or issue
* *enhancement* (#84b6eb) - enhancement to or refactoring of the code base, but which doesn't introduce new features
* *feature* (#0052cc) - new feature requests
* *help* (#fbca04) - a request for help with a task
* *meta* (#006b75) - general, high-level questions, comments, or tasks for the project
* *question* (#cc317c) - a question about anything
* *security* (#000000) - a bug or other problem that represents a security concern

**Status Labels**
* *blocked* (#b60205) - waiting on another issue, or a feature to be implemented, etc.
* *discuss* (#1d76db) - needs discussion with relevant stakeholders to determine next steps
* {milestone} - items that we plan to address in an upcoming milestone
* *todo* (#006b75) - items that we have decided to implement (but may or may not be scheduled yet)
* *tests* (#0e8a16) - items that have been implemented but need testing
* *wontfix* (#ffffff) - a feature request that won't be implemented, or a bug that won't be fixed