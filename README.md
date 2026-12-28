# ci-angular
OneCx Angular application common Github Actions

* `angular-build.yml` - build and push docker image
* `angular-codeql.yml` - github code ql build
* `angular-pr-sonar.yml` - quarkus sonar qa action for pull request
* `angular-sonar.yml` - quarkus sonar qa for branch and main branch

## Sonar exclusions

`angular-pr-sonar.yml` and `angular-sonar.yml` ignore the exclusions in `sonar-project.properties`, because they pass their own lists on the command line. Set the inputs `sonarExclusions` and `sonarCoverageExclusions` to replace those lists. `build.yml` forwards both to `angular-sonar.yml`.
