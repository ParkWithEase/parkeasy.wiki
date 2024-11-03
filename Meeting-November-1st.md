# Meeting Minute November 1st

## Attendance

Khuc Nguyen (Tano)
Hieu Le  
Jason Zhu  
Edwin Duong  
Hritik Punj  

## Agenda

1. C/D progress update
2. Web progress update
3. Android progress update
4. Backend booking API
5. Sprint review with TA planning


## Discussion

1. Android C/D is done, binaries uploaded in [release](https://github.com/ParkWithEase/android-staging-binaries)
2. Parking spot listing API is done (aside from the PUT endpoint)
3. The Web front-end hook up for parking spot listing end point is also done. Working on map and search parking spot features
4. Web will also clean up type error that sneaked past to PR due to not having that lint check. Some tests from Web will get PR soon, though that is on a lower priority.
5. The Android front-end map is done. Working on finalizing Car edit screen.
6. Sprint review planned on Wednesday at 3:30pm
7. Backend will need these end points for booking API:
* GET /spots/{uuid}/bookings -> all booking information for a particular parking spot (no booked time information)
* GET /spots/{uuid}/leasings -> all leasing information for a particular parking spot (no leased time information)
* GET  /users/bookings -> all bookings made by a user (no booked time information)
* GET  /users/leasings -> all leasings on seller's spots (no leased time information)
* GET /bookings/{uuid} -> get booking information for a particular booking (all information including booked/leased times)

## Action Item

1. Fix type error in Svelte (Tano)
2. Work on Booking API (Jason, Hritik)
3. Update architecture diagram + sequence diagram (Jason, Hritik)
4. Web front-end map and search parking spot feature (Harkeerat)
5. Support backend time and check for code quality (Hieu)
6. Android front-end work on Car edit and parking spot listing end point hook up (Edwin) (this is large, take your time)
7. Send email to TA for sprint review scheduling (Tano)

## Progress Tracking

DONE android CD pipeline  
DONE Parking spot listing API (aside from PUT)  
DONE Web front-end parking spot listing  
WIP Web front-end parking spot search   
WIP Android front-end parking spot listing   
WIP Backend Booking API   

