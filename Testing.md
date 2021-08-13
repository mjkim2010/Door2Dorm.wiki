In order to test the endpoints, open two terminal windows.

In one window, flush the database using `python3 manage.py flush`. Since the test script relies on the ride assigned having `id=1`, we must start with a fresh database. Then run the server as usual with `python3 manage.py runserver`.

In the other window, navigate to the `test` directory and run the script `./driver_flow.sh`. This script creates a `Student`, a `Ride`, and a `Driver`. The `Driver` then requests an assignment, accepts the assignment, picks up the student, and drops them off. The script therefore tests all endpoints described in the [API documentation](https://github.com/mjkim2010/Door2Dorm/wiki/API-Design) except for the reject assignment endpoint.

**Expected output**
```
Create Student
{"id":1,
"sunet":"pb",
"first_name":"p",
"last_name":"b",
"email":"pb@stanford.edu",
"phone":123456789,
"password":"pwd"}


Create Driver:
{"id":1,
"driver_license":
"Y123",
"first_name":"Taxi",
"last_name":"Driver",
"email":"td@scorsese.com",
"phone":123456789,
"password":"pwd",
"license_plate":null,
"route":"[]",
"current_lat":38.2393,"current_long":-85.7598}


Create Ride Request:
{"id":1,
"student":{"id":1,"sunet":"pb","first_name":"p","last_name":"b","email":"pb@stanford.edu","phone":123456789,"password":"pwd"},
"driver":null,
"current_address":"Okada",
"destination_address":"Suites",
"current_lat":0.0,
"current_long":0.0,
"dest_lat":0.0,
"dest_long":0.0,
"num_passengers":2,
"safety_lvl":2,
"priority":50.0,
"time_requested":"2021-03-18T22:10:05.338181Z",
"picked_up":null,
"dropped_off":null,
"assigned":false}


Driver requests Ride assignment:
{"id":1,
"student":{"id":1,"sunet":"pb","first_name":"p","last_name":"b","email":"pb@stanford.edu","phone":123456789,"password":"pwd"},
"driver":null,
"current_address":"Okada",
"destination_address":"Suites",
"current_lat":0.0,
"current_long":0.0,
"dest_lat":0.0,
"dest_long":0.0,
"num_passengers":2,
"safety_lvl":2,
"priority":50.0,
"time_requested":"2021-03-18T22:10:05.338181Z",
"picked_up":null,
"dropped_off":null,
"assigned":true}


Driver accepts Ride assignment:
{"id":1,"student":{"id":1,"sunet":"pb","first_name":"p","last_name":"b","email":"pb@stanford.edu","phone":123456789,"password":"pwd"},
"driver":{"id":1,"driver_license":"Y123","first_name":"Taxi","last_name":"Driver","email":"td@scorsese.com","phone":123456789,"password":"pwd","license_plate":null,"route":"[]","current_lat":38.2393,"current_long":-85.7598},
"current_address":"Okada",
"destination_address":"Suites",
"current_lat":0.0,
"current_long":0.0,
"dest_lat":0.0,
"dest_long":0.0,
"num_passengers":2,
"safety_lvl":2,
"priority":50.0,
"time_requested":"2021-03-18T22:10:05.338181Z",
"picked_up":null,
"dropped_off":null,
"assigned":true}


Driver picks up Ride assignment:
{"id":1,"student":{"id":1,"sunet":"pb","first_name":"p","last_name":"b","email":"pb@stanford.edu","phone":123456789,"password":"pwd"},
"driver":{"id":1,"driver_license":"Y123","first_name":"Taxi","last_name":"Driver","email":"td@scorsese.com","phone":123456789,"password":"pwd","license_plate":null,"route":"[]","current_lat":38.2393,"current_long":-85.7598},
"current_address":"Okada",
"destination_address":"Suites",
"current_lat":0.0,
"current_long":0.0,
"dest_lat":0.0,
"dest_long":0.0,
"num_passengers":2,
"safety_lvl":2,
"priority":50.0,
"time_requested":"2021-03-18T22:10:05.338181Z",
"picked_up":"2021-03-18T22:10:05.457832Z",
"dropped_off":null,
"assigned":true}


Wait 2 seconds



Driver drops off Ride assignment:
{"id":1,"student":{"id":1,"sunet":"pb","first_name":"p","last_name":"b","email":"pb@stanford.edu","phone":123456789,"password":"pwd"},
"driver":{"id":1,"driver_license":"Y123","first_name":"Taxi","last_name":"Driver","email":"td@scorsese.com","phone":123456789,"password":"pwd","license_plate":null,"route":"[]","current_lat":38.2393,"current_long":-85.7598},
"current_address":"Okada",
"destination_address":"Suites",
"current_lat":0.0,
"current_long":0.0,
"dest_lat":0.0,
"dest_long":0.0,
"num_passengers":2,
"safety_lvl":2,
"priority":50.0,
"time_requested":"2021-03-18T22:10:05.338181Z",
"picked_up":"2021-03-18T22:10:05.457832Z",
"dropped_off":"2021-03-18T22:10:07.505458Z",
"assigned":true}
```
