# Door2Dorm
<img src="https://github.com/mjkim2010/Door2Dorm/blob/dc7f5bf5d7d5c67ff6a131b6e92f209bb409b044/assets/images/Door2Dorm2.png" height="230" width="230">

There are three main components to our application: 

1. The rider view that students use to request a 5SURE.
2. The [dispatcher view and backend](https://github.com/StanfordCS194/Team12/wiki/Dispatcher-view) that gives 5SURE a look into who has requested rides as well as matching riders with drivers.
3. The driver view that guides drivers to the next rider to pick up.

## Table of Content
### Overview of the technologies
This section contains a summary of all the technologies we used to build Door2Dorm.
- [Tools](https://github.com/StanfordCS194/Team12/wiki/Tools)

### Setup Guides
This section contains instructions on running the mobile application that includes the rider and driver apps. It also contains information on how to run the dispatcher Django project and deploy it with EC2. In addition, it also includes Maps API guide for the map interfaces in each of the two mobile apps. 
- [Door2Dorm mobile app](https://github.com/StanfordCS194/Team12/wiki/Mobile-App-Set-Up)
- [Door2Dorm dispatcher app](https://github.com/StanfordCS194/Team12/wiki/Dispatcher-Setup)
- [Deploying with EC2](https://github.com/StanfordCS194/Team12/wiki/Deploying-with-EC2)
- [Maps API](https://github.com/StanfordCS194/Team12/wiki/Maps-on-Rider-and-Driver-App)

### Testing
This section contains instructions on how to locally test the dispatcher and rider/driver API endpoints.
- [Testing guide](https://github.com/StanfordCS194/Team12/wiki/Testing)

### User Guides
This section contains information on how to use each of our apps as a driver, rider, or dispatcher.
- [Driver app guide](https://github.com/StanfordCS194/Team12/wiki/Driver-App-Guide)
- [Rider app guide](https://github.com/StanfordCS194/Team12/wiki/Rider-App-Guide)
- [Dispatcher web app guide](https://github.com/StanfordCS194/Team12/wiki/Dispatcher-Web-App-Guide)

### Backend 
This section contains information on the design of the backend API endpoints used to communicate between the mobile app and the server. It also contains a documentation on the database attributes.
- [API endpoints design](https://github.com/StanfordCS194/Team12/wiki/API-Design)
- [Database model](https://github.com/StanfordCS194/Team12/wiki/Database-Model)

### Frontend
This section contains categorized summary of the frontend components of the Door2Dorm app. These bullet points are linked to more detailed information about specific screens/pages within the app.
- [Logo and theme color](https://github.com/StanfordCS194/Team12/wiki/Logo-and-Color)
- [Home screen](https://github.com/StanfordCS194/Team12/wiki/Home-Screen)
#### Rider app
- [Login screen](https://github.com/StanfordCS194/Team12/wiki/Rider-Login-Screen)
- [Registration screen](https://github.com/StanfordCS194/Team12/wiki/Rider-Registration-Screen)
- [Ride request screen](https://github.com/StanfordCS194/Team12/wiki/Ride-Request--Screen)
- [ETA screen](https://github.com/StanfordCS194/Team12/wiki/Estimated-Time-Arrival-Screen)
#### Driver app
- [Login screen](https://github.com/StanfordCS194/Team12/wiki/Driver-Login-Screen)
- [Registration screen](https://github.com/StanfordCS194/Team12/wiki/Driver-Registration-Screen)
- [Waiting for ride assignment screen](https://github.com/StanfordCS194/Team12/wiki/Waiting-for-Rider-Assignment-Screen)
- [New ride notification screen](https://github.com/StanfordCS194/Team12/wiki/New-Ride-Assignment-Notification-Screen)
- [Pick up screen](https://github.com/StanfordCS194/Team12/wiki/Picking-Up-A-Rider-Screen)
- [Drop off screen](https://github.com/StanfordCS194/Team12/wiki/Dropping-Off-A-Rider-Screen)
#### Dispatcher web app
- [Dispatcher web view](https://github.com/StanfordCS194/Team12/wiki/Dispatcher-Web-Screen)