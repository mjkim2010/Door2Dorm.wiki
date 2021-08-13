This page describes each model attribute in the database. There is only one database and it is kept with the Django web probject. The database is a `sqlite3`.

# Ride
Attribute | Type | Description 
--- | --- | --- |
`student` | `ForeignKey` that points to a `Student` object | contains all information about the person who requested the ride
`driver` | `ForeignKey` that points to a `Driver` object | contains all information about the assigned driver
`current_address` | `TextField` | the starting location of the requested ride
`destination_address` | `TextField` | the ending location of the requested ride
`current_lat` | `FloatField` | latitude of the starting location
`current_long` | `FloatField` | longitude of the starting location
`dest_lat` | `FloatField` | latitude of the ending location
`dest_lat` | `FloatField` | longitude of the ending location
`num_passengers` | `IntergerField` | number of passengers (1-4) who made this ride request
`safety_lvl` | positive `IntegerField` | rider's safety rating (0 - 10). 10 is emergency
`priority` | `FloatField` | will be used for priority queue purposes
`time_requested` | `DateTimeField` | date and time when the ride was requested
`picked_up` | `DateTimeField` | date and time when the rider was picked up
`dropped_off` | `DateTimeField` | date and time when the rider was dropped off
`assigned` | `BooleanField` | true if there is an assigned driver, used as a lock between driver receiving and accepting/rejecting assignment

# Student (Rider)
Attribute | Type | Description 
--- | --- | --- |
`sunet` | `StringField` | the "abc133" of abc133@stanford.edu 
`first_name` | `StringField` | student's first name
`last_name` | `StringField` | student's last name
`email` | `EmailField` | student's email
`phone` | positive `IntegerField` | student's phone number
`password` | `StringField` | maximum 30 characters

# Driver
Attribute | Type | Description 
--- | --- | --- |
`driver_license` | `StringField` | required
`first_name` | `StringField` | driver's first name
`last_name` | `StringField` | driver's last name
`email` | `EmailField` | driver's email
`phone` | positive `IntegerField` | driver's phone number
`password` | `StringField` | maximum 30 characters
`license_plate` | `StringField` | license plate of the 5Sure car the driver is driving
`route` | `TextField` | contains list of location objects. Using a `TextField` because Django model field does not have an array data structure
`current_lat` | `FloatField` | provides current location of the 5Sure car being driven
`current_long` | `FloatField` | provides current location of the 5Sure car being driven

# Location
Attribute | Type | Description 
--- | --- | --- |
`is_picked_up` | `IntegerField` | if true, driver goes to picked_up location. Else, driver goes to dropped_off location
`student` | `ForeignKey` to `Student` object | the rider who requested the ride