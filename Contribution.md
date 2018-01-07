Every one is welcome to contribute to JFixtures repository, though, there is some basic algorithm and rules that contributors need to follow.

## Create an issue
We believe that the "github issues" is a source of truth and project documentation, so unless the change is a small and obvious bug fix, please, [create an issue first](https://github.com/vkorobkov/jfixtures/issues). Describe your proposal/bug report/etc thoroughly in a free format.

The plan is:
1. Discuss the issue with code owners
2. Work it out once more if needed: revisit issue's title, description and the requirements
3. Get an __approved__ label from code owners
4. Get technical help/explanation if needed
5. Prepare the change for [wiki](https://github.com/vkorobkov/jfixtures/wiki)

## Build project locally
1. Make sure Java 8+ is installed
2. Clone the repository and switch to `develop` branch
3. Build it with `./mvnw clean install` (the first run may take a while)
4. Cut a branch, for example, `bug/fails-on-binary-in-yml` or `feature/add-date-type-support`

## Make the change
1. Make the change itself
2. Write tests
3. Ensure that `./mvnw clean install` passes. It does a lot: static analysis check, formatting check, test coverage check.

## Submit a pull request(PR)
1. The PR should have sane title
2. The description should contain a link to the issue
3. The build should pass

## Work with feedback from code owners
Code owners will review the PR and probably will leave some questions/remarks. These needs to be answered/fixed.

## That's it. 
When the PR looks good then we merge it and release a new version of JFixtures