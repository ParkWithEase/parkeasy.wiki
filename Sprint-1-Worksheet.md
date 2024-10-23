# Tests

[Link to test plan](https://github.com/ParkWithEase/parkeasy/wiki/Testing-plan)

## Backend

[Coverage report](https://app.codecov.io/gh/ParkWithEase/parkeasy/commit/dd995561200d7c94ebd6cbaf3016ca9ce7dcc795/tree/backend/internal/pkg)

- API layer coverage can be found in `routes` subfolder where we achieved over 80% *line* coverage, with 100% method coverage for all API endpoints.
- Logic layer coverage resides in `services` and we achieved 83+% line coverage, with some packages attaining 100% coverage.
    - While we have 2 packages with sub-80% line coverage, this boils down to Go's explicit error passing approach and all functional lines has been covered.
- Integration tests are done against PostgreSQL backend for our repositories, of which resides in `repositories` folder where we achieved an 89% line coverage in total and certainly 100% method coverage.



### Integration testing specifics

We use [Testcontainers](https://golang.testcontainers.org/) library to aid with PostgreSQL server setup for integration tests.

This nets us a lot of flexibility:

- Parallelized integration tests: Individual test suites have their own PostgreSQL instance, allowing multiple test suites to run at the same time.
- Effortless setup and cleanup: PostgreSQL containers startup and teardown is completely automated, and all you need is to have Docker installed. It leaves no litter or artifacts that might compromise future tests.
- Isolated test environments: Containers can be snapshot and restored quickly, allowing changes made by each test to be isolated from one another.

## Frontend

### Web

Web front end currently doesn't have any logic layer so there are no logic tests. However, we do have unit tests in vite to make sure that HTML elements are being displayed correctly. These test are more to get used to the testing library and to set example for next tests.
![image](https://hackmd.io/_uploads/r1wUJZUyyl.png)

![image](https://hackmd.io/_uploads/H1-7JW8kke.png)


### Android

The android frontend currently does not have any logic layer, and as such there are no logic tests.

## Testing Importance

### Most important unit tests

[services/parkingspot/parkingspot_test](https://github.com/ParkWithEase/parkeasy/blob/v0.0.1/backend/internal/pkg/services/parkingspot/parkingspot_test.go): Contains 14 tests covering:
    - Permission control: Users can only view/edit/delete what they have permission of
    - Input validation: Validates input provided by the user about a parking spot
    - Edge cases within the CRUD APIs

### Most important integration tests

[repositories/parkingspot/postgres_integration_test](https://github.com/ParkWithEase/parkeasy/blob/v0.0.1/backend/internal/pkg/repositories/parkingspot/postgres_integration_test.go): Contains 4 tests covering:
- Proper mapping between DSO and database rows
- Database constraints aligning with expected behaviors
- Database errors maps correctly to errors used in the system

## Acceptance Tests
Most of our acceptance set is being done manually right now. Please setup the backend and the frontend according to the getting started
### Android

### Log In, Sign Up, Log Out

**Test 1**
Steps:
1. From the Login Screen, press the "Register Now" link
2. Select the "Name" text field, input "John Appleseed"
3. Select the "Email" text field, input "user@example.com"
4. Select the "Password" text field, input "password"
5. Select the "Confirm Password" text field, input "password"
6. Press the "Register" button
*Expected: "Registered successfully" is displayed and app navigates away from the Login Screen*

**Test 2**
1. From the Profile Screen, press the "Logout" button
*Expected: App navigates to the Login Screen*

**Test 3**
1. From the Login Screen, select the "email" text field, input "user@example.com"
2. Select the "password" text field, input "password"
3. Press the "Login" button
*Expected: "Logged in successfully" is displayed and app navigates away from the Login Screen*

### Webapp

### Log In, Sign Up, Log Out

**Test 1: Sign up**
1. Open Browser, navigate to "http://localhost:5173/auth/login"
2. Press the "Create one" link
3. Select the "First Name" text field, input "Robert"
4. Select the "Last Name" text field, input "Guderian"
5. Select the "Email" text field, input "robg@cs.umanitoba.ca"
6. Select the "Password" text field, input "password"
7. Select the "Confirm Password" text field, input "password"
8. Press the "Sign Up" button
*Expected: "Account created successfully" is displayed*

**Test 2: Login**
1. Open Browser, navigate to "http://localhost:5173/auth/login"
2. Select the "Email" text field, input "robg@cs.umanitoba.ca"
3. Select the "Password" text field, input "password"
4. Press the "Login" button
*Expected: Website redirects to a different page*
5. Press the "my profile" button
*Expected: "Robert Guderian" and "robg@cs.umanitoba.ca" are displayed*
6. Press the "Logout" button
*Expected: Website redirects to a the welcome page"

# Reproducible environments

## Was the documentation clear enough to run their software locally (dev environment)? Did you get it running? Now long did it take, was it hard?

- We were able to run the duplicate environment without the AWS profile after following the instructions in the documentation and we were able to track the API details on the Swagger link provided in the documentation (Screenshot below). But as we didn't have an AWS profile we weren't able to initialize the Amplify project and as a result neither able to run the backend nor the frontend.
- The documentation was clear and after following the setup instructions step-by-step we were stuck while running the tests as the option for running the unit tests was greyed out and there was no instructions in the documentation to resolve that (the option in the dropdown to run unit tests is greyed out, screenshot in next part).
![api deets](https://hackmd.io/_uploads/SJJil6SyJx.png)
- The documentation seemed very clear and simple but we weren't able to run or test the application because of not having an AWS account.

## Could you run the unit tests (images helpful!)? Did they all work? What about integration tests and other tests?
- As mentioned previously, there were issues in running the unit tests as the IDE wasn't able to identify the tests after following the setup from the documentation (as shown in the screenshot below). ![image](https://hackmd.io/_uploads/SJaT6hBy1x.png)
- The integration tests as mentioned in the documentation weren't be able to run without an AWS account so we weren't able to test those too.

After some time (more than what Rob gave us) we figured some permissions with the IDE (that was not mentioned in the documentation) to get the unit tests running and we were able to run the unit tests.
![image](https://hackmd.io/_uploads/rkkUqGLJke.png)


## Was there any issues you found when running the software? Connection issues, other problems, especially with it being a distributed system.
- We weren't able to run the application as it was tightly coupled with AWS and we didn't have a AWS account. The documentation did seem pretty straightforward for the most part.
