[<< Back to Top level Requirements Doc](https://github.com/cooper-ece-366/david-steven-eric/wiki/Project-Requirements)

## US-1
### Assigned: Eric
As an engineer, I want a foundation of the backend of the application that performs the core functionality of the program. I will create a proof-of-concept Java application that given a VIN number, will pull down data from NHTSA’s VIN decoder tool and store that in a CSV database. This is to understand the data available to pull from an online source and the data I need to store.

### Status: Completed.

## US-2
### Assigned: David, Steven
As a general user, I want to create a navigation bar on the top of the site so that a user can easily navigate through multiple pages of the site as well as view the logo. I will create this navigation bar and connect it with routing to link to different pages of the site.

![image](https://user-images.githubusercontent.com/35153739/168411708-529df639-d379-41bb-a1f2-8f8911551f3a.png)

### Status: Completed.


## US-6
### Assigned: Steven
As a general user and engineer, I want to implement an Amazon RDS database to be able to store user login information as well as store car vehicle inventory information. I will implement and connect an RDS AWS database stored on the cloud so that the database can be accessed remotely by all users of the application.
### Status: Completed.

## US-10a
### Assigned: Eric
As a general user, I want to connect the proof-of-concept Java application to the front end so that users can easily enter a VIN and price information through a React page and consequently view the vehicles added to inventory in another React page. I will write custom API’s to connect the back-end to the front-end and use said APIs to pass information back and forth. I also want to transition from a CSV database to a SQL-based database (From US-1). This will be done via JPA so that a Vehicle object and its attributed is created as an entry in a mySQL database and can be queried with JPA. 

![image](https://user-images.githubusercontent.com/35153739/168411688-3125366e-5674-4279-a6d0-f115d3e3c5ec.png)

- **VehicleAPI** class takes the VIN, status, dealer/sale price, and mileage from the front-end. 
- Using the **VIN**, **VehicleAPI** calls **NHTSA's** VIN decoder tool, which returns a .csv file (below is an example for given VIN)
  ![example_nhtsa](https://user-images.githubusercontent.com/35153739/168455144-22a74b84-54d7-43a7-bc09-8fb263b90d2c.png)
- **VehicleAPI** parses the csv file:
  1) Checks that there is **no error code** returned.
  2) Creates an **array** with the **features (ie: "Element" column)** of interest.
  3) Matches **elements of that array** with **each row of "Element"**, then **parses the value** into another array.
  4) Creates a **Vehicle** class with those attributes from the aforementioned array.
- **Vehicle** class created from **VehicleAPI** class contains VIN, status, dealer/sale price, and mileage, which were parameters for VehicleAPI, and also has attributes of features and specifications pulled from **NHTSA's VIN decoder tool** from the VehicleAPI class.


### Status: Completed


## US-10b
### Assigned: Eric
As a general user, I want to quickly understand all the vehicles in the inventory as well as a brief description of the vehicle as a quick overview. I will use React Card Components to present a vehicle's basic information as a card on the 'Browse Vehicles' page. 

![image](https://user-images.githubusercontent.com/35153739/168411749-10f09055-6dba-44c6-9d96-f9b5a4e7ec6e.png)

### Status: Completed

## US-12
### Assigned: Eric
As a general user, I want to be able to remove vehicles from inventory as well as change the status of a vehicle in inventory. I will create a new attribute for a Vehicle object called 'Status' to allow the user to mark if the vehicle is for sale, sold, or in transit. I will also implement a tool to delete vehicle from the database with a VIN number OR do a batch delete if a vehicle is marked as sold. I will be using JPA to make API calls to remove vehicles. 

**API endpts:**
* http://localhost:8080/api/vehicle/remove/{vin} deletes vehicle by VIN
* http://localhost:8080/api/vehicle/remove/status/{stat} deletes vehicle by status

### Status: Completed. 

## US-13
### Assigned: David
As a general user, add and remove vehicles through an Excel file containing several VINs. I will use a React feature to read the VINs recorded in a speadsheet and add all the vehicles to the inventory, and remove from a batch of VINs. 
### Status: Completed

## US-14
### Assigned: Eric
As a general user, I want to be able to get a detailed view of each vehicle in inventory such as specifications, features, and sales information. I will implement dynamic routing so that each vehicle in inventory gets its own landing page with this information presented in a table. 

Example:
http://localhost:3000/browse/19UUB1F57KA003738 (performs API call http://localhost:8080/api/vehicle/getinfo/{vin})

![image](https://user-images.githubusercontent.com/35153739/168411825-1335445c-7058-4c09-9faa-f7dff2befa69.png)

### Status: Completed

## US-15
### Assigned: Steven
As a general user, I want to be able to sign up new accounts and login to the application to access the application. I will create a login/sign up page and connect this to the RDS database to be able to store user information when they sign up an account and log them in when they enter the correct credentials.

![image](https://user-images.githubusercontent.com/35153739/168411846-04c35204-a51d-426f-9f5c-4cb3694849af.png)

### Status: Completed

## US-16a
### Assigned: David
As a general user, I want to be able to filter through the vehicles in inventory to get exact vehicle results based on certain specifications a user is interested in.  I will be using React to filter components from all of the items in inventory from the database.

**Sorting Criteria:**

_Vehicle specification:_
- vehicle type
- body class
- primary fuel type
- electrification level
- drive type
- manufactured in

_Safety feature filtering:_
- anti-lock braking
- Electronic stability control
- traction control
- automatic crash notif
- backup cam
- parking assist
- rear-cross traffic
- rear auto emergency
- crash imminent braking
- forward collision warn
- dynamic brake support
- pedestrian
- blind spot warn
- lane depart
- lane keep assist
- blind spot intervene
- lane center assist
- adaptive cruise control
- adaptive driving beam

![image](https://user-images.githubusercontent.com/35153739/168411882-a2d9bc18-c42a-45f1-900a-a1b3e7b440ab.png)

### Status: Completed


## US-16b
### Assigned: Eric
As a general user, I want to be able to sort through the vehicles in inventory to get see the vehicles presented based on a sorting parameter such as profit, sale price, mileage, etc.  I will be using a JPA API call to conduct the sorting.

**Sorting criteria:**
- dealer/sale price
- profit
- date entered
- mileage 
- model year
- make/model name

**API calls:**
* http://localhost:8080/vehicles/sort/sale/{asc/desc}
* http://localhost:8080/vehicles/sort/dealer/{asc/desc}
* http://localhost:8080/vehicles/sort/profit/{asc/desc}
* http://localhost:8080/vehicles/sort/date/{asc/desc}
* http://localhost:8080/vehicles/sort/year/{asc/desc}
* http://localhost:8080/vehicles/sort/enginepower/{asc/desc}
* http://localhost:8080/vehicles/sort/horsepower/{asc/desc}
* http://localhost:8080/vehicles/sort/displacementCC/{asc/desc}
* http://localhost:8080/vehicles/sort/make/{asc/desc}
* http://localhost:8080/vehicles/sort/model/{asc/desc}

![image](https://user-images.githubusercontent.com/35153739/168411896-cf03fd2c-cde0-4a34-8b31-d2baad46f200.png)


### Status: Completed

## US-17
### Assigned: Steven
As a general user, I want to secure the current API endpoints by implementing that component with the login. I will make it so that only logged in admin users can access API endpoints to view, add, remove vehicles.
### Status: Completed

## US-18 
### Assigned: Steven
As a general user, I want confirmation that a vehicle has been removed when the submit button is clicked. I will use React Alerts to prompt a message to the webpage when this occurs. 

![image](https://user-images.githubusercontent.com/35153739/168413190-ab9c8b20-3e37-4f41-81e7-5e8660c87f84.png)

### Status: Completed

## US-19 
### Assigned: Steven
As a general user, I want confirmation that a vehicle has been added when the submit button is clicked. I will use React Alerts to prompt a message to the webpage when this occurs. 

![image](https://user-images.githubusercontent.com/35153739/168411912-a9f9c500-e37c-4462-aa84-d265adef2a18.png)

### Status: Completed

## US-20
### Assigned: Steven, David
As an engineer, I want to ensure that the backend source code is working properly and is fit for production. To that end, I will write Java unit tests for the Java classes pertaining to Vehicle and VehicleAPI to ensure that the core fundamental of the backend is functioning properly. 
### Status: Completed