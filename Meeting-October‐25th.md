# Meeting Minute October 25th

## Attendance

Khuc Nguyen (Tano)
Hieu Le  
Jason Zhu  
Edwin Duong  
Hritik Punj  
Harkeerat Mayall

## Agenda

1. C/D progress update
2. Web progress update
3. Android progress update
4. Changes in parking spot listing design

## Discussion

1. Backend is deployed onto on-render. we have 750 hours every month. the only quirk is the server got turned off if no activity for 15 minutes.
2. We won't be having a container for the web because that is not needed and we don't use it in development. The web is deployed to Cloud Flare
3. Hieu is looking into Android C/D. We basically create a .apk release somewhere
4. The web front end has hooked up the Car end point (already merged). Some part of the parking spot listing UI has been created, mostly using mock data.
5. Android front-end car list display is done. Working on getting the map display and editing car form.
6. Parking spot listing has the following changes:
* We do not have draft mode anymore, every parking spot must have both location and availability before being created. 
* Backend is going to expect time in toStringISO format.

## Action Item

1. Look into Android C/D. (Hieu)
2. Hook up parking spot listing endpoint when it is ready (Tano)
3. Work on MapLibre for map display for Web (Harkeerat)
4. Implement and merge parking spot listing API (Hritik, Jason)
5. Work on Android map display and refactor some ViewModel state (Android)
6. Hook up geocodio for backend (Hritik, Jason)

## Progress Tracking

DONE Backend C/D is online  
DONE Web frontend C/D is online  
DONE Web front-end car API hook-up is  
WIP Web front-end parking spot listing and map  
WIP Android front-end map  
WIP The parking spot listing design is pretty much finalized  
