# Meeting Minute October 11th

## Attendance

Khuc Nguyen (Tano)
Hieu Le  
Jason Zhu  
Edwin Duong  
Hritik Punj  
Harkeerat Mayall

## Agenda

1. Sprint 1 Retrospection
2. Decide the priority for Sprint 2
3. Change how we are managing issue and sprint planning

## Discussion

1. We did a considerable amount of work for sprint 1. However, we could have done more.
2. The learning curve for new tech is steep but things should get better now that we are more familiar with how Go/Svelte/Kotlin works
3. Backend priority for sprint 2:
* Work on Parking Spot listing
+ Parking spot and the availability time are merged into one model with the Builder pattern. A listing can only be created if all fields are filled, otherwise, it is a draft listing
+ Use a unique address for the parking spot as an index since Lat and Long are floats
4. Front-end priority for sprint 2:
+ Web front-end total redesign, with more focus on Carbon Component.
+ For now, try to hook up the car endpoint for all front-end as that endpoint is finished
+ Android front-end to hook up user-profile endpoint
5. Change to issue management: We will assign priority and sprint points in the Fibonacci sequence based on how much effort we think is needed for this.

## Action Item
1. Web UI redesign on Figma (Tano, Harkerat)
2. Android front-end hook-up with user profile endpoint (Edwen)
3. Finalize parking spot listing design (Jason, Hritik)
4. Look into CD (Hieu)
5. Create sprint 2 issue (Tano)

## Progress Tracking
WIP Parking spot listing   
WIP Android user profile page  
WIP hook up car API endpoint for both front-end   
WIP Web front-end redesign  

