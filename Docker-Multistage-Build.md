The build on Github using Docker doesn't do a great job of caching build layers. I've tried everything to get it working cleanly, but there still seems to be a bunch of times when the layer gets rebuilt or generally takes a lot of time.

* prepare
  * Copy the basic gradle files and get them ready to run
* build
  * Copy the main applications files
  * Run gradle clean and build without any tests
    * The build creates both a fat jar and a 'plain' jar without the dependencies
    * Remove the plain jar then extract the fat jar so we can copy them to the correct place for the main image
  * --mount=type=cache,target=/root/.gradle
    * Uses a host system cache for the gradle dependencies making builds faster because we don't have to download on every build
    * Does it provide the same benefit in Github Actions?
* test
* integration-test
   * Runs the integration tests setting the required environment variables for a running application
     * BETTER_STACK_TOKEN - a dedicated token to send the logs to Better Stack in the Github Integration Tests source
     * SPRING_DATA_MONGODB_URI - the base URL for the remote MONGODB server
     * SPRING_DATA_MONGODB_DATABASE - the name of the DB to use, for Github builds we create it using the PR ID. Tried using the branch name, but there is a limit on the characters and length, which caused failures for the Dependabot PRs
* sonar
   * Copy in the .git directory so that Git blame annotations will work in Sonarcloud
   * SONAR_TOKEN - generated on Sonarcloud to allow the task to communicate to Sonarcloud
   * GITHUB_TOKEN - automatically provided by Github actions, allows Sonarcloud to communicate back to Github to update the status
* sonar-pr
   * As above, but we pass in some extra variables required by Sonarcloud for PR analysis
* unit-test-results
   * We run the tests with a flag to not fail the build when the tests fail, otherwise we would not have access to the reports.
   * We copy the test reports to a scratch image so that Github actions can publish them, which includes failing the build if the report contains a failure.
* integration-test-results
   * As above

Running the integration tests requires the environment variables being passed as secrets, assuming the environment variables are exported in the environment running the command, they can be passed as secrets as follows:

`docker build --secret id=SPRING_DATA_MONGODB_URI,env=SPRING_DATA_MONGODB_URI --secret id=SPRING_DATA_MONGODB_DATABASE,env=SPRING_DATA_MONGODB_DATABASE --target integration-test-results --output type=local,dest=build/out .`
