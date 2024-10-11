# Testing Plan
## Test Types
1. Unit Test
- Unit test tests individual components in isolation. Making sure that the component works as intended and conforms to specifications. 
2. Integration Test
- Integration test tests components against the concrete implementation of their dependencies. For example, this can be checking if the Postgres database works correctly with an API endpoint.
3. System Test 
- This is an end-to-end testing. We simulate user input to test our entire system from the front end to the back end and the database. Normally, these tests will be performed by an automated testing tool
4. Load Test
 - The load test asserts the performance of the system under extreme conditions.
## Coverage planning
Backend:
We plan to have 100% methods coverage and 80% line coverage.
We will try to have 80% of the branch coverage.

Frontend:
We plan to have 100% page coverage, meaning that each page would have its own unit test and 100% methods coverage.
For line coverage, we are also aiming at 80%

## Tools
- [Testcontainer](https://testcontainers.com/): providing throwaway, lightweight instances of databases, message brokers, web browsers, or just about anything that can run in a Docker container to run unit test against real dependencies
- Go test: This is a go built-in feature
- Go bench: Go built-in benchmark feature
- Vitest: Unit test for web front end
- Playwright: System test for web front end
- Svelte testing library: component rendering test

