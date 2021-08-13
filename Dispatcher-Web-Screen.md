# Overview
The screen shows the traffic of the queue, ride history and lists of active drivers and registered members. Top rides in the queue are supposed to have higher priority. Priority rankings are influenced by the user's safety ratings when they send in a request.

## Preview
<img src="https://github.com/mjkim2010/Door2Dorm/blob/main/assets/images/UI/Screen%20Shot%202021-03-19%20at%2012.22.22%20AM.png" height="500" width="900">

## Functionality
Field | Description | Data (if applicable)
--- | --- | --- |
Ride History | List of rides that have an assigned driver and passenger(s)| Contains main rider's name, their sunet, from and to addresses, number of carpool, pick up and drop off times
Queue | List of rides that are waiting for drivers. Rides on the top are supposed to have higher priority. Priority rankings are influenced by the user's safety ratings | Contains rider's name, their sunet, from and to addresses, number of carpool, priority rankings, rider's safety ratings, time was the ride was requested 
Active Drivers | If the car license plate field is not null, then the driver is active | Contains driver's name, 5Sure car license plate, email, phone, driver license, and current location of the 5Sure car
Registered Members | List of all registered members | Contains members' names, sunets, emails, and phone numbers
