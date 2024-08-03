* build
  * Copy required files
  * Make the gradle wrapper executable
  * Run gradle clean and build without any tests
  * --mount=type=cache,target=/root/.gradle
    * Uses a host system cache for the gradle dependencies making builds faster because we don't have to download on every build
    * Does it provide the same benefit in Github Actions?
* test
* integration-test
* sonar
* sonar-pr
* unit-test-results
* integration-test-results