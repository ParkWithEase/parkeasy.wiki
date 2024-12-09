# Worksheet 3
## Load Testing

1. Environment and Test cases
We load tested on microsoft Window 11 Home machine with AMD Ryzen 5 2.2GHz with 8 GB of RAM.
We used k6, an open-source, developer-friendly, and extensible load testing tool.
We tested the major API routes, and following are the test cases we used:
     - User creation and getting profile
     - Car creation and getting list of user cars
     - Searching parking spot
     - Creating of booking
     - Creating a parking spot
     - Getting parking spot availability
     - Getting booking transaction for users
     
Link for k6 testing code is available [here](https://github.com/ParkWithEase/parkeasy/tree/main/k6)
2. provide the test report for load testing.
 * `user-creation-test.js`: contains tests for creating user and getting profile. Below are the results from our CI pipeline
![image](https://hackmd.io/_uploads/BJQiBnEE1l.png)

* `car-test.js`: contains tests for creting and getting cars. Before the test, a setup function is called to create test users and collect session ID's. Below are the results from our CI pipeline:
![image](https://hackmd.io/_uploads/ryjpSn4Eyg.png)

`manual/parkingspot-creation-test.js`: contains tests to create a spot. The setup function creates test users to create spots, we have a `addresses.json` file with sample addresses. Some of the test failed because not all addressed were valid in this file. We can not run this in CI because it hits the external API we use for address validation and we only get 2500 requests a day. Below is the result from testing locally: 
![image](https://hackmd.io/_uploads/HJjXMhVVJx.png)

`manual/booking-test.js` contains tests for getting parking spots around a locations, fetching availability of spots, booking spots, and getting bookings for a user. Below are the results:
![image](https://hackmd.io/_uploads/HJO-zh4NJg.png)


5. Bottleneck
Creating a parking spot is the slowest (avg = 372.72 ms and max = 1.81 sec) because we are using an external API for address validation and geocoding. Also, this request has the largest payload and it touches multiple tables in the database.
7. Did we meet our goals? 
Our goal is to process 200 requests concurrently in 1 minutes. As such, from the load tests result, we have far exceeded our non-functional requirement. This is thanks to Go code performance and Postgres database. We do have a bottle neck because of external API but that is a hard surface to improve.

## Security Analysis
### Backend
We selected [GitHub CodeQL](https://codeql.github.com) as our static vulnerability analysis tool of choice.

This tool is run using GitHub Actions as part of our CI pipeline, the workflow can be found [here](https://github.com/ParkWithEase/parkeasy/blob/40b1fb12f5b8db2dbbe171f666f16cc5866dc208/.github/workflows/backend.yaml#L149-L183).

The only problem found was "useless assignments". You can see "Example issue" for details on this. This was not an issue for us, as all of these occured in auto-generated code for DB hooks, of which we don't even use in the first place.

<details>

<summary>CodeQL Run Log</summary>
    
![image](https://hackmd.io/_uploads/HykIVEZVJx.png)

</details>

<details>

<summary>Reports (closed)</summary>

![image](https://hackmd.io/_uploads/BJk3REZEJg.png)

</details>

<details>

<summary>Example issue</summary>
    
![image](https://hackmd.io/_uploads/HJqWCNbV1e.png)

</details>


### Frontend
We use Zero Threat AI to run security scan on the front-end. It seems to be a dynamic web scanning tools. This is what we found.
![image](https://hackmd.io/_uploads/rywYbLb4kg.png)
![image](https://hackmd.io/_uploads/B1xpb8-Nyg.png)

- Medium
    -    Content Security Policy: The only medium vulnerability we found is of Content Security Policy not implemented correctly. This is expected as we have to loosen CPS requirement for MapLibre to function correctly. As such, we can not tighten this header anymore than we already have.

- Low
    - Reveal Server Hosted Software Running Information: This is irrelevant to us, since the ones hosting our frontend is Cloudflare.
    - X-Content-Type-Options Header Missing: The browser might try to interpret resources sent as different types than the Content-Type header if this header is not set. This is practically never an issue for us, since we only output plain text or JSON, and it doesn't matter what the browser opinion on this is.


## CI/CD
* Here is the [link](https://github.com/ParkWithEase/parkeasy/tree/main/.github/workflows) to our CI/CD setup.
* We have different pipelines for each component in the repository and will only run if said component is modified. Merging will only be done if all CI passes.
* These tests are run for each modified component:
    * Linting tests
    * Unit/integration tests
    * Build tests
    * Formatting tests
* All of the tests mentioned above can be run manually on the command line on developers' machines.
* The pipelines are run on GitHub Hosted Runners: `ubuntu-latest`.

<details>

<summary>CD example</summary>

![image](https://hackmd.io/_uploads/ryg7s94Z41l.png)
![image](https://hackmd.io/_uploads/S1--j4bEkl.png)
![image](https://hackmd.io/_uploads/BynXj4ZNJx.png)

</details>

<details>

<summary>CI example</summary>

![image](https://hackmd.io/_uploads/HJi1sEW4Jl.png)
![image](https://hackmd.io/_uploads/ryyXjVWNJg.png)
![image](https://hackmd.io/_uploads/SklOj4ZEJg.png)

</details>

## Thoughts
* In term of tools choice:
    * It tooks a lot of time to learn Go and Svelte. This leads to bad code design at the beginning, which requires refactoring later on. This hinders our throughput of rolling out new features. In hindsight, we could have considered architecting the backend to use microservices so the back end implementation of each feature is not coupled with a specific language. This change will allow each developer to use the backend language they are most familiar with.

* In term features:
    *  We did not have time to throughly design these frontends for seamless usability. As such, the features end up a bit different between Android and Web front end. We can consider resdesigning the availability table and the map so that it works the same between 2 ends.
    * 2 front ends require more work than we have thought and we end up having to remove some features. Having said that, we still spent a lot of time researching for those features, which could have been used to put more work on other features. We could have scoped our features better by making it smaller.

## Other thoughts
* We should have been mindful about the amount of time and dedication needed for frontend development early on. We underestimated this and it caused for our UI to less polished and visually appealing then it could have been. Our group consisted of only one member who was enthusiastic about frontend development and initially, we thought we could get away with the single developer handling **BOTH** the frontend development on our web and adroid app. A week into the first sprint, we quickly realized how wrong of an assumption we made. If we assigned more dedicated frontend roles to our group members early on, we could have better balanced our development efforts between our frontend and backend.
* We did not go deep enough into CI/CD and deployment in class. It would be nice to have a workshop in class, going over best practices and an example setup from scratch to help bring those who have zero experience in this aspect up to speed.

## A+ Tier feature
Added load tests for user creating, getting profie, and all car endpoints in CI pipeline. We ran load tests using k6, a lightweight tool written in Go, for all of our endpoints.
Since, creating a parkingspot requires geocoding of addresses using an external API(Geocodio), we decided not to include that test in pipeline as we only get 2500 requests a day for Geocodio. Since, searching and booking endpoints can not be tested without creating parking spots, we decided not to include those in the pipeline either.
https://github.com/ParkWithEase/parkeasy/tree/main/k6
