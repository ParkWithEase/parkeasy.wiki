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

Here are the tests that we plan for this layer:
- Unit Test: we want to test every component of the backend individually to make sure they work as intended. This includes services, repository implementation and API route.
- Integration Test: We have 2 type of integration test:
  - We have repository tests to make sure that these repositories work correctly together with the external services.
  - We have integration route testing, in which we test the entire route from the HTTP layer down to service and repository layers. This makes sure that all components in the path meets the specification.
- Load Testing: We do load test to benchmark the performance of fully integrated route.  

Frontend:
We plan to have 100% page coverage, meaning that each page would have its own unit test and 100% methods coverage.
For line coverage, we are also aiming at 80%

- Unit Test: We have a unit test to see if components are rendered correctly on a page and whether components appear or disappear when certain user events are triggered on that single page.
- System Test: We need end-to-end tests that simulate real user interaction against a real backend to see if the system works as a whole.

## Tools
- [Testcontainer](https://testcontainers.com/): providing throwaway, lightweight instances of databases, message brokers, web browsers, or just about anything that can run in a Docker container to run unit test against real dependencies
- Go test: This is a go built-in feature
- Go bench: Go built-in benchmark feature
- Vitest: Unit test for web front end
- Playwright: System test for web front end
- Svelte testing library: component rendering test

