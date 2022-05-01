[<< Back to Top level Requirements Doc](https://github.com/cooper-ece-366/david-steven-eric/wiki/Project-Requirements)

User Story Template = “As a [persona], I [want to], [so that].”

## US-1
### Assigned: Eric
As an engineer, I want a foundation of the backend of the application. I will create a proof-of-concept Java application that given a VIN number, will pull down data from NHTSA’s VIN decoder tool and store that in a CSV database. This is to understand the data available to pull from an online source and the data I need to store.
### Status: Completed.

## US-2
### Assigned: David, Steven
As a general user, I want to create a navigation bar on the top of the site so that a user can easily navigate through multiple pages of the site as well as view the logo. I will create this navigation bar and connect it with routing to link to different pages of the site.
### Status: Completed.

## US-5
### Assigned: Steven
As a general user, I want to be able to sign up new accounts and login to the application to access the application. I will create a login/sign up page and connect this to the RDS database to be able to store user information when they sign up an account and log them in when they enter the correct credentials.
### Status: In-Progress, sign-up working.

## US-6
### Assigned: Steven
As a general user and engineer, I want to implement an Amazon RDS database to be able to store user login information as well as store car vehicle inventory information. I will implement and connect an RDS AWS database stored on the cloud so that the database can be accessed remotely by all users of the application.
### Status: Completed.

## US-7
### Assigned: David
As a general user, I want to be able to sort and filter through the vehicles in inventory to get exact vehicle results based on certain specifications a user is interested in.  I will be using React to sort components from all of the items in inventory from the database API.
### Status: In Progress, search by name working.

## US-8, US-10
### Assigned: Eric
As a general user, I want to connect the proof-of-concept Java application to the front end so that users can easily enter a VIN and price information through a React page and consequently view the vehicles added to inventory in another React page. I will write custom API’s to connect the back-end to the front-end and use said APIs to pass information back and forth.
I also want to transition from a CSV database to a SQL-based database.
### Status: Completed

## US-10
### Assigned: Eric
As a general user, I want to connect the proof-of-concept Java application to the front end so that users can easily enter a VIN and price information through a React page and consequently view the vehicles added to inventory in another React page. I will write custom API’s to connect the back-end to the front-end and use said APIs to pass information back and forth.
I also want to transition from a CSV database to a SQL-based database.
### Status: Completed

## US-12
### Assigned: Eric
As a general user, I want to be able to remove vehicles from inventory as well as change the status of a vehicle in inventory. I will create a new attribute for a Vehicle object called 'Status' to allow the user to mark if the vehicle is for sale, sold, or in transit. I will also implement a tool to delete vehicle from the database with a VIN number OR do a batch delete if a vehicle is marked as sold.
### Status: Remove single vehicle done. Working on batch remove and status. 

## US-13
### Assigned: David
As a general user, add and remove vehicles through an Excel file containing several VINs. I will use an API to read the VINs recorded in a speadsheet and add all the vehicles to the inventory, and remove from a batch of VINs. 
### Status: Completed

## US-14
### Assigned: Eric
As a general user, I want to be able to get a detailed view of each vehicle in inventory such as specifications, features, and sales information. I will implement dynamic routing so that each vehicle in inventory gets its own landing page with this information presented in a table. 
### Status: Completed

## US-15
### Assigned: Steven
As a general user, I want to be able to sign up new accounts and login to the application to access the application. I will create a login/sign up page and connect this to the RDS database to be able to store user information when they sign up an account and log them in when they enter the correct credentials.
### Status: Completed

## US-16
### Assigned: David
As a general user, I want to be able to sort and filter through the vehicles in inventory to get exact vehicle results based on certain specifications a user is interested in.  I will be using React to sort components from all of the items in inventory from the database API.
### Status: Search by make and year working.

## SDE-merged-US-16
### Assigned: Eric
As a general user, I want to be able to remove vehicles from inventory as well as change the status of a vehicle in inventory. I will create a new attribute for a Vehicle object called 'Status' to allow the user to mark if the vehicle is for sale, sold, or in transit. I will also implement a tool to delete vehicle from the database with a VIN number OR do a batch delete if a vehicle is marked as sold.
### Status: Works but want to fix UI

## US-17
### Assigned: Steven
As a general user, I want to secure the current API endpoints by implementing that component with the login. I will make it so that only logged in admin users can access API endpoints to view, add, remove vehicles.
### Status: In-Progress