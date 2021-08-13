The communication between the mobile app contained in `driverapp/` and the Django webserver in `door2dorm/` is mediated via HTTP requests. The web application uses `axios` to send `POST` and requests to the Django server, which handles them using the [Django REST framework](https://www.django-rest-framework.org). All requests use JSON as the body of requests. This page contains a high-level overview of the webserver design and specifications for the expected behavior and guarantees of each endpoint. For testing information, see [this page](https://github.com/StanfordCS194/Team12/wiki/Testing). For more information on the models (`Student`, `Driver`, and `Ride`), see the [database model](https://github.com/StanfordCS194/Team12/wiki/Database-Model).

# High-level overview
We can break the endpoints up into two main categories. 

The first are for creating objects on the backend. The three types of objects in the database (`Student`, `Driver`, and `Ride`) each have their own endpoints.

The second have to do with the core task of assigning a ride. Four steps are covered by the API:

| Client (Driver)  | Server |
| ------------- | ------------- |
| Requests an assignment of a ride | Returns a ride or tells the driver no rides are currently available. |
| Accepts or denies an assignment | The server either links the driver to the ride on acceptance, or removes the hold that the driver has on an assignment on rejection  |
| Picks up the student | Updates the pick up time field of the model  |
| Drops off student | Updates the drop off time field of the model |

# Endpoints
## Create endpoints
### Create student
| Property  | Information |
| ------------- | ------------- |
| Local URL | `http://127.0.0.1:8000/students/placeholder/cr-student/` |
| Mobile app location | `driver_app/components/rider/registerRider.js`  |
| Backend location | `door2dorm/dispatcher_controller/views.py/StudentViewSet.cr_student_func`  |

**Payload format**:
```
{ "first": firstName,
  "last": lastName,
  "sunet": sunet,
  "password": password,
  "phone": phone}
```

**Return value**: Serialized `Student` object created

**Errors**: The only explicitly handled is if the payload is missing a field, which will return `400 Bad Request`. All other errors internal to the server will return `500 Internal Service Error`.

### Create ride
| Property  | Information |
| ------------- | ------------- |
| Local URL | `http://127.0.0.1:8000/rides/placeholder/cr-ride/` |
| Mobile app location | `driver_app/components/rider/ridePage.js`  |
| Backend location | `door2dorm/dispatcher_controller/views.py/RideViewSet.cr_ride_func`  |

**Payload format**:
```
sunet: sunet, #SUNet of requesting Student used to link ride to Student
num_riders: numRiders,
safety_level: safetyLevel,
origin: origin,
origin_lat: originLat,
origin_long: originLong,
dest: dest,
dest_lat: destLat, 
dest_long: destLong,
```

**Return value**: Serialized `Ride` object created

**Errors**: Two forms of `400 Bad Request`: the payload is missing a field or the `sunet` field does not match a `Student` in the database. All other errors internal to the server will return `500 Internal Service Error`.

### Create driver
| Property  | Information |
| ------------- | ------------- |
| Local URL | `http://127.0.0.1:8000/drivers/placeholder/cr-driver/` |
| Mobile app location | `driver_app/components/driver/register.js`  |
| Backend location | `door2dorm/dispatcher_controller/views.py/DriverViewSet.cr_driver_func`  |

**Payload format**:
```
"first": firstName,
"last": lastName,
"email": emailAddress,
"password": password,
"phone": phoneNumber,
"license": driverLicense
```

**Return value**: Serialized `Driver` object created

**Errors**: `400 Bad Request` if the payload is missing a field. All other errors internal to the server will return `500 Internal Service Error`.

## Ride assignment endpoints
### Ask for assignment
| Property  | Information |
| ------------- | ------------- |
| Local URL | `http://127.0.0.1:8000/drivers/placeholder/ask-assignment/` |
| Mobile app location | `driver_app/components/driver/loading.js`  |
| Backend location | `door2dorm/dispatcher_controller/views.py/DriverViewSet.ask_for_assignment`  |

**Payload format**:
```
"driver_phone": phoneNumber # to identify Driver
```

**Return value**: If no ride is available, will return `No currently available ride` with code `202`. Otherwise, returns a serialized `Ride` object with code 200.

**Errors**: `400 Bad Request` if the payload is missing a field or no `Driver` with "driver_phone" exists. All other errors internal to the server will return `500 Internal Service Error`.

### Accept an assignment
| Property  | Information |
| ------------- | ------------- |
| Local URL | `http://127.0.0.1:8000/drivers/placeholder/accept-assignment/` |
| Mobile app location | `driver_app/components/driver/loading.js`  |
| Backend location | `door2dorm/dispatcher_controller/views.py/DriverViewSet.accept_assignment`  |

**Payload format**:
```
"driver_phone": phoneNumber # to identify Driver
"ride_id": rideId # identify ride that was assigned to `Driver`
```

**Return value**: Returns a serialized `Ride` object with code `200`.

**Errors**: `400 Bad Request` if the payload is missing a field, no `Driver` with `driver_phone` exists, or no `Ride` with id `ride_id` exists. All other errors internal to the server will return `500 Internal Service Error`.

### Reject an assignment
| Property  | Information |
| ------------- | ------------- |
| Local URL | `http://127.0.0.1:8000/drivers/placeholder/reject-assignment/` |
| Mobile app location | Not used, Driver accepts all rides  |
| Backend location | `door2dorm/dispatcher_controller/views.py/DriverViewSet.reject_assignment`  |

**Payload format**:
```
"ride_id": rideId # identify ride that was assigned to `Driver`
```

**Return value**: Returns a serialized `Ride` object with code `200`.

**Errors**: `400 Bad Request` if the payload is missing a field or no `Ride` with id `ride_id` exists. All other errors internal to the server will return `500 Internal Service Error`.

### Driver has picked up student
| Property  | Information |
| ------------- | ------------- |
| Local URL | `http://127.0.0.1:8000/drivers/placeholder/picked-up/` |
| Mobile app location | `driver_app/components/driver/pickup.js` |
| Backend location | `door2dorm/dispatcher_controller/views.py/DriverViewSet.picked_up`  |

**Payload format**:
```
"ride_id": rideId # identify ride that was assigned to `Driver`
```

**Return value**: Returns a serialized `Ride` object with code `200`.

**Errors**: `400 Bad Request` if the payload is missing a field or no active `Ride` with id `ride_id` exists. All other errors internal to the server will return `500 Internal Service Error`.

### Driver has dropped off student
| Property  | Information |
| ------------- | ------------- |
| Local URL | `http://127.0.0.1:8000/drivers/placeholder/dropped-off/` |
| Mobile app location | `driver_app/components/driver/dropoff.js` |
| Backend location | `door2dorm/dispatcher_controller/views.py/DriverViewSet.dropped_off`  |

**Payload format**:
```
"ride_id": rideId # identify ride that was assigned to `Driver`
```

**Return value**: Returns a serialized `Ride` object with code `200`.

**Errors**: `400 Bad Request` if the payload is missing a field or no active `Ride` with id `ride_id` exists. All other errors internal to the server will return `500 Internal Service Error`.