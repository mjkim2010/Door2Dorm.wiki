## Background 
The following views on the mobile apps display a map:
* Ride Request Page (Rider App)
* ETA Page (Rider App)
* Pickup Page (Driver App)
* Dropoff Page (Driver App)

To display the maps and the map markers, these pages make use of the [react-native-maps](https://github.com/react-native-maps/react-native-maps) module. Additionally, the ETA, Pickup, and Dropoff pages also display routes between map markers. In order to generate these routes, we make use of the [Directions API](https://developers.google.com/maps/documentation/directions/start)Directions API provided by [Google Maps Platform](https://developers.google.com/maps/gmp-get-started). Please follow the setup instruction below.

## Setting Up Directions API (Provided by Google Maps Platform)
The setup involves the following steps:
1. [Creating a Billing Account](https://developers.google.com/maps/gmp-get-started#create-project) on Google Cloud Platform. (New users get $300 of free credits for free trial, and users also gets $200 monthly free credit. This should be more than enough for development.)
2. [Setting up a project](https://developers.google.com/maps/gmp-get-started#create-project) on Google Cloud Platform and attach the billing account to this project.
3. Enable Google Maps API. For this project, we will need to specifically [enable the "Directions API"](https://developers.google.com/maps/gmp-get-started#enable-api-sdk). 
4. [Generate an API key](https://developers.google.com/maps/gmp-get-started#api-key) and add restriction of usage.
5. Finally, replace the API key in our code with your API key.  

## Using Maps 
The map on the ETA, Pickup, and Dropoff pages are static. The map on the Ride Request page of the Rider App, however, is interactive.
 
### Initial state:
When the Ride Request page first opens up, we automatically fetch the student's current latitude and longitude after getting the user's permission to access his/her/their location. Given the current latitude and longitude, our app automatically converts this to an address, which is displayed in the "Pickup Address" field. With the current latitude and longitude of the student, the map marker "Origin" is also set on the map.

### Addresses --> Map Markers
The user can enter addresses in the "Pickup Address" and "Dropoff Address" fields, and this should automatically changes the locations of the markers on the map if the address entered is valid. Otherwise, an alert message is shown.

### Map Markers --> Addresses
The student can drag the "pickup" and "dropoff" pins, and moving the pins will automatically sets the latitude and longitude, and this is reflected also in the change of the address in the corresponding input field. 