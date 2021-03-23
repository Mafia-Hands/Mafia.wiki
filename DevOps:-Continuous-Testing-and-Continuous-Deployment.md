# Overview
The Mafia project uses GitHub Actions and Heroku to achieve continuous integration and continuous deployment. 

## Continuous Integration Testing with GitHub Actions:
The purpose of GitHub Actions is to test all PRs being made to the `main` branch to catch any errors before it's merged. 

Currently, the frontend testing consists of build test and requires [manual puppeteer tests](https://github.com/Mafia-Hands/Mafia/wiki/Frontend-Tech). The backend testing consists of domain tests, which tests the logic of the Mafia game and socket tests, to test the requests and responses of Socket.IO requests are compliant with our [API Doc](https://github.com/Mafia-Hands/Mafia/wiki/Backend-Tech).

## GitHub Actions Details

In the repository, you can find the `.github` folder which contains `.yml` workflows configuration files. The `frontendTest.yml` currently builds the fronted project to ensure that there are no syntax errors. UI testing is currently being done via manual testing and semi-automated testing with puppeteer.

Similarly, `backendTest.yml` contains instruction for GitHub Actions to build and test the backend source code to ensure there are no syntax error. Since the backend is more isolated and does not directly interface with the end-user, both unit tests and integration tests are included as part of the GitHub Action workflow to increase the confidence that a new feature / bug fix does not break exisiting functionalities.  

Currently, a GitHub branch rule is setup that forces both `frontendTest` and `backendTest` to be passed before a PR can be merged into the `main` branch. 

## Continuous Deployment with Heroku:
Both frontend and backend are deployed on Heroku on @LindaBot's account. If you want to carry on with the project, you'll need to set up the same pipeline with the instructions provided below.

Currently the project uses the free plan in Heroku, this means that both apps may take long to start after hibernation kicks in after some time of inactivity.  
* Frontend: https://mafia-hands-frontend-cd.herokuapp.com
* Backend: https://mafia-hands-backend-cd.herokuapp.com

Because both projects are within the same repository, special configs are needed to deploy both the frontend and the backend on Heroku. 
Instruction for creating frontend CD pipeline on Heroku:
* Create a Heroku app and connect to GitHub as usual
* Go to settings and add a environment variable/config vars called `PROJECT_PATH` and give the value `frontend`
* Click on `Add buildpack` and enter this URL: `https://github.com/timanovsky/subdir-heroku-buildpack.git` and hit save changes
* Click on `Add buildpack` again, and click on the built in `nodejs` build pack. 

Instruction for creating a backend CD pipeline is similar, except that the value of the `PROJECT_PATH` should be changed to `backend`.

## The backend link shows `Application Error` and the Socket.IO shows "CORS error"?
This is due to the backend application crashed from a runtime exception. You'll need to manually restart the server on Heroku.