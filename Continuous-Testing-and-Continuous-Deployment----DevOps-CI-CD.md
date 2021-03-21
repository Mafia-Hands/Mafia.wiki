# Overview
The Mafia project uses GitHub action and Heroku to achieve continuous integration and continuous deployment. 

<br/>

## Continuous Integration Testing with GitHub Actions:
In the repository, you can find the `.github` folder which contains `.yml` workflows configuration files. The `frontendTest.yml` currently builds the fronted project to ensure that there are no syntax errors. UI testing is currently being done via manual testing and semi-automated testing with puppeteer.

Similarly, `backendTest.yml` contains instruction for GitHub Actions to build and test the backend source code to ensure there are no syntax error. Since the backend is more isolated and does not directly interface with the end-user, both unit tests and integration tests are included as part of the GitHub Action workflow to increase the confidence that a new feature / bug fix does not break exisiting functionalities.  

Currently, a GitHub branch rule is setup that forces both `frontendTest` and `backendTest` to be passed before a PR can be merged into the `main` branch. 

<br/>

## Continuous Deployment with Heroku:
Both frontend and backend are deployed in Heroku:
Currently the project uses the free plan in Heroku, this means that both apps may take long to start after hibernation kicks in after some time of inactivity.  
* Frontend: https://mafia-hands-frontend-cd.herokuapp.com
* Backend: https://mafia-hands-backend-cd.herokuapp.com

Because both projects are within the same repository, special configs are needed to deploy both the frontend and the backend on Heroku. 
Instruction for creating frontend CD pipeline on Heroku:
* Create a Heroku app and connect to GitHub as usual
* Go to settings and add a environment variable/config vars called `PROJECT_PATH` and give the value `frontend`
* Click on `Add buildpack` and enter this URL: `https://github.com/timanovsky/subdir-heroku-buildpack.git` and hit save changes
* Click on `Add buildpack` again, and click on the built in `nodejs` build pack. 

Instruction for creating a backend pipeline is similar, except that the value of the `PROJECT_PATH` should be changed to `backend`.