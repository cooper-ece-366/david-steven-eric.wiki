[<< Back to Top level Requirements Doc](https://github.com/cooper-ece-366/david-steven-eric/wiki/Project-Requirements)

## US-1
### Assigned: Eric
As an engineer, I want a foundation of the backend of the application. I will create a proof-of-concept Java application that given a VIN number, will pull down data from NHTSA’s VIN decoder tool and store that in a CSV database. This is to understand the data available to pull from an online source and the data I need to store.
### Status: Completed.

## US-2
### Assigned: David, Steven
As a general user, I want to create a navigation bar on the top of the site so that a user can easily navigate through multiple pages of the site as well as view the logo. I will create this navigation bar and connect it with routing to link to different pages of the site.
### Status: Completed.


## US-6
### Assigned: Steven
As a general user and engineer, I want to implement an Amazon RDS database to be able to store user login information as well as store car vehicle inventory information. I will implement and connect an RDS AWS database stored on the cloud so that the database can be accessed remotely by all users of the application.
### Status: Completed.

## US-10a
### Assigned: Eric
As a general user, I want to connect the proof-of-concept Java application to the front end so that users can easily enter a VIN and price information through a React page and consequently view the vehicles added to inventory in another React page. I will write custom API’s to connect the back-end to the front-end and use said APIs to pass information back and forth. I also want to transition from a CSV database to a SQL-based database (From US-1). This will be done via JPA so that a Vehicle object and its attributed is created as an entry in a mySQL database and can be queried with JPA. 
### Status: Completed


## US-10b
### Assigned: Eric
As a general user, I to quickly understand all the vehicles in the inventory. I will use React Card Components to present a vehicle's basic information as a card on the 'Browse Vehicles' page. 
### Status: Completed

## US-12
### Assigned: Eric
As a general user, I want to be able to remove vehicles from inventory as well as change the status of a vehicle in inventory. I will create a new attribute for a Vehicle object called 'Status' to allow the user to mark if the vehicle is for sale, sold, or in transit. I will also implement a tool to delete vehicle from the database with a VIN number OR do a batch delete if a vehicle is marked as sold. I will be using JPA to make API calls to remove vehicles. 
### Status: Remove single vehicle done. Working on batch remove and status. 

## US-13
### Assigned: David
As a general user, add and remove vehicles through an Excel file containing several VINs. I will use a React feature to read the VINs recorded in a speadsheet and add all the vehicles to the inventory, and remove from a batch of VINs. 
### Status: Completed

## US-14
### Assigned: Eric
As a general user, I want to be able to get a detailed view of each vehicle in inventory such as specifications, features, and sales information. I will implement dynamic routing so that each vehicle in inventory gets its own landing page with this information presented in a table. 
### Status: Completed

## US-15
### Assigned: Steven
As a general user, I want to be able to sign up new accounts and login to the application to access the application. I will create a login/sign up page and connect this to the RDS database to be able to store user information when they sign up an account and log them in when they enter the correct credentials.
### Status: Completed

## US-16a
### Assigned: David
As a general user, I want to be able to filter through the vehicles in inventory to get exact vehicle results based on certain specifications a user is interested in.  I will be using React to filter components from all of the items in inventory from the database.

Sorting Criteria: 
Vehicle specification:
- vehicle type
- body class
- primary fuel type
- electrification level
- drive type
- manufactured in

Safety feature filtering:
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
### Status: Completed


## US-16b
### Assigned: Eric
As a general user, I want to be able to sort through the vehicles in inventory to get see the vehicles presented based on a sorting parameter such as profit, sale price, mileage, etc.  I will be using a JPA API call to conduct the sorting.

Sorting criteria:
- dealer/sale price
- profit
- date entered
- mileage 
- model year
- make/model name
### Status: Completed

## US-17
### Assigned: Steven
As a general user, I want to secure the current API endpoints by implementing that component with the login. I will make it so that only logged in admin users can access API endpoints to view, add, remove vehicles.
### Status: Completed

## US-18 
### Assigned: Steven
As a general user, I want confirmation that a vehicle has been removed when the submit button is clicked. I will use React Alerts to prompt a message to the webpage when this occurs. 
### Status: Completed

## US-19 
### Assigned: Steven
As a general user, I want confirmation that a vehicle has been added when the submit button is clicked. I will use React Alerts to prompt a message to the webpage when this occurs. 
### Status: Completed