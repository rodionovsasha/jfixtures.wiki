Every one is welcome to contribute to JFixtures repository, though, there is some basic algorithm and rules that contributors need to follow.

## Create an issue
We believe that the "github issues" is a source of truth and project documentation, so unless the change is a small and obvious bug fix, please, [create an issue first](https://github.com/vkorobkov/jfixtures/issues). Describe your proposal/bug report/etc thoroughly in a free format.

The plan is:
1. Discuss the issue with code owners
2. Work it out once more if needed: revisit issue's title, description and the requirements
3. Get an __approved__ label from code owners
4. Get technical help/explanation if needed
5. Prepare the change for [wiki](https://github.com/vkorobkov/jfixtures/wiki)

## Fork
1. Create a personal fork of the project on Github(press the "fork" button in GitHub)
2. Clone the fork on your local machine. Your remote repo on Github is called `origin`
3. Add the original repository as a remote called `upstream`:
```
git remote add upstream git@github.com:vkorobkov/jfixtures.git
```
4. If you created your fork a while ago be sure to pull upstream changes into your local repository

<sub>PS: stolen from [here](https://github.com/MarcDiethelm/contributing/blob/master/README.md)</sub>

## Prepare the project
1. Make sure Java 8+ is installed
2. Switch to `develop` branch, the target branch of JFixtures project
3. Build with `./mvnw clean install` (the first run may take a while)
4. Cut a branch for the change, for example, `bug/fails-on-binary-in-yml` or `feature/add-date-type-support`

## Make the change
1. Make the change itself
2. Write tests
3. Ensure that `./mvnw clean install` passes. It does a lot: static analysis check, formatting check, test coverage check.

## Submit a pull request(PR)
1. Push the change into `origin`: `git push origin`
2. Swap back to the browser and navigate to your fork of the project and you'll see that your new branch is listed at the top with a handy "Compare & pull request" button
3. Push "Compare & pull request" button and open a PR
4. Ensure that the PR should have sane title and description
5. Ensure that the description contains a link to the issue

## Work with feedback from code owners
Code owners will review the PR and probably will leave some questions/remarks. These needs to be answered/fixed.

## That's it. 
When the PR looks good then we merge it and release a new version of JFixtures