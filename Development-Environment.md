## Frameworks and Languages
**Development Language:** PHP 5.2.8+

**Database:** MySQL 5.1+

**Framework:** CakePHP 2.6

## Other development tools
**Continuous Integration Environment:** Travis-CI

**Code Metrics:** CodeClimate

**Text Editor:** Sublime Text 3/ Vim

## Workflow
The development workflow is quite typical, and looks something like this:

1. `git pull` generally from `master` to get the latest stable code
2. `git checkout -b [branchname]` to create a branch with the associated feature. 
    1. branch names need to be prefixed with `feature-` if a new feature is being added or `hotfix-` to
       address an issue that needs to be fixed.
3. Tests must be written for every new feature added. The status of the code coverage is reported on the main github page. We are aiming for 80% code coverage. You can commit indefinitely to a `feature` or `hotfix` branch and not need to worry about breaking the build.
4. To run the tests, type `app/Console/cake test app AllTests` in your terminal/command line. 
5. If all tests pass, commit your branch to git, then issue a pull request if you think the feature is complete. 
6. Pull requests are merged into `master`, and email notifcations sent out.
7. Repeat until all desired features are present. 