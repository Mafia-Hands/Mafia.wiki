## Not using fork-and-pull model properly

Some of the initial contributions to the repository (such as the README and CONTRIBUTIONS) were added directly to main, or merged using branches in the organisation's repository instead of a fork. After the initial phase of the project, we have been more strict with not accepting changes unless they follow the fork-and-pull workflow. Branch protection rules have also been added to the `main` branch to prevent this.

## Not squashing commits

Some of our initial pull requests were merged using merge commits, instead of with squash commits. This may have caused the early commit history to be quite messy. Since then, this has been resolved by only allowing squash commits for PRs.

## Lack of focus on testing early on

When the backend was being developed initially, there were not a lot of tests developed for it. This was a problem as it increased the likelihood of bugs being undetected in our code. This has been solved retroactively by adding a variety of backend tests.

## Hosting frontend on Netlify

Initially, the frontend deployment used Netlify as the hosting service. We did not consider that Netlify had a quite strict limit on build minutes for the free tier, and we ended up running out of build minutes for our deployment. This has now been resolved by using Heroku to host the frontend as well as the backend.