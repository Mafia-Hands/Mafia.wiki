# Overview
The Mafia project uses GitHub action and Heroku to achieve continuous integration and continuous deployment. 

## Continuous Integration Testing with GitHub Actions:
In the repository, you can find the `.github` folder which contains `.yml` workflows configuration files. The `frontendTest.yml` currently builds the fronted project to ensure that there are no syntax errors. UI testing is currently being done via manual testing and semi-automated testing with puppeteer.

Similarly, `backendTest.yml` contains instruction for GitHub Actions to build and test the backend source code to ensure there are no syntax error. Since the backend is more isolated and does not directly interface with the end-user, both unit tests and integration tests are included as part of the GitHub Action workflow to increase the confidence that a new feature / bug fix does not break exisiting functionalities.  

Currently, a GitHub branch rule is setup that forces both `frontendTest` and `backendTest` to be passed before a PR can be merged into the `main` branch. 