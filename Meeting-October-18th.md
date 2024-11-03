# Meeting Minute October 18th

## Attendance

Khuc Nguyen (Tano)
Hieu Le  
Jason Zhu  
Edwin Duong  
Hritik Punj  
Harkeerat Mayall

## Agenda

1. Parking spot listing design
2. Web front-end design review
3. Android front-end progress update
4. Look over Sprint 2 issues

## Discussion

1. Parking spot addresses need to be geoencoded, which requires the address to be valid. Will look into geocodio. Works decent with some quirks (their API forcefully tries to give you results that is approximately similar to your input when it does not directly match a database in their database) and this behavior is random so we cannot write any validation for it.
2. Front-end needs to facilitate address correctness to get around this issue with geocodio to provide users a well-formed address. Look into geoapify for that.
3. Pass time in UTC to the backend.
4. The Web front-end design looks good enough for now. Front-end can start implementing it.
5. The Android front end has PR for user profile and some refactoring. Hieu can look at those

## Action Item

1. Implement the parking listing logic. Look into geoencoding to form the address. (Hritik, Jason)
2. Finanlized availability design (Hritik, Jason)
3. Continue with the Android front-end (Hieu, Edwin)
4. Create the CD pipeline for the backend. Deploy it somewhere to test. (Hieu)
5. Implement the front-end new look (Tano, Harkeerat)
6. Hook up car endpoint (Tano, will ask Hieu for support if needed)

## Progress Tracking
Web redesign done  
WIP Web new look implementation  
WIP Web hook up car endpoint  
WIP Android hook up car endpoint  
WIP Parking spot listing  
WIP CD pipeline for backend  
