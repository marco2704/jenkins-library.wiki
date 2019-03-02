# gitUtils

## withGitAskPass

- `credentialsId` <br>
  Credentials id of an User-Password credentials
  - **Type**: String

Example:

```
@Library('jenkins-library') _

node {
    gitUtils.withGitAskPass('myCredentialsId') {
        sh 'git push origin master'
    }
}
```