Welcome to the LibRESTApiTodoist wiki!

Disclaimer: The comments of the source code are in Spanish, they will be translated later

Usage:
1. First, create an instance of CallerRestApiTodoist, passing following args:
   * Base URL REST API: In this moment this URL is "https://beta.todoist.com/API/v8".
   * Authentication token: As show in Configuration>Integrations>API Token.
   * Retry count: Max iterations for perform an operation.
   * Delay in seconds for retry: Value in seconds to wait for another try

   `var callerRestApiTodoist = new CallerRestApiTodoist(baseURLRESTApi, authenticationToken, retryCount, delayInSecondsForRetry);`

2. Second, create an instance of Project, Task, Label or Comment service, passing it the instance of CallerRestApiTodoist created before.

   `var projectService = new ProjectService(callerRestApiTodoist)`

3. Third, use desired method to obtain/set elements.

   `await projectService .GetAllProjectsAsync()`

For more information about REST API, please visit: https://developer.todoist.com/rest/v8/

