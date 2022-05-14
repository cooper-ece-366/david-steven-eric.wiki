[< back to wiki top <](https://github.com/cooper-ece-366/david-steven-eric/wiki)
# Business Outcomes
## User Requirements
### Overall Architecture 
![image](https://user-images.githubusercontent.com/35153739/168402500-b7281cba-1295-4f7a-967d-63b29f5f3cf6.png)

_in no particular order_

* (UR-1) The user (employees of dealership) can sign into their account, or register if they do not have an account
* (UR-2) The dealer will enter a VIN number into the application which will auto-fill information about the vehicle. 
* (UR-3) The user can view all the cars available from a “Browse models” page
* (UR-4) The user will be able to view specific information regarding each car in the dealer’s lot that is available (advanced safety features, miles driven, engine specifications, etc)
* (UR-5) The user will be able to filter for specific cars by feature (safety feature, body type, energy source)
* (UR-6) The user will be able to sort vehicles by criteria (sale price, mileage, profit)
* (UR-7) The application will calculate the net profit of a certain vehicle.
* (UR-8) The application will calculate the amount of time a vehicle has been sitting in inventory. 

## System Requirements
* (SR-1) The user will use the app via a web or mobile browser
* (SR-2) Database service that holds user information (mySQL)
* (SR-3) Information about a vehicle from its VIN number are obtained through automated API calls
* (SR-4) Have API endpoint for adding, removing vehicles, as well as sorting. 
* (SR-5) Have API endpoint for sorting by parameters.
* (SR-6) Mechanism to allow user to upload a CSV file with vehicle VIN and pertaining information. 
* (SR-6) Exposed functions for API i/f interface

# User Profiles (Role)
* Employees of the car dealer

# Functional Requirements
* (FR-1) Requirement from (UR-1): The user (employee of car dealer) will sign in or create an account to access the application. 
* (FR-2) Requirement from (UR-2): User can manually enter a VIN number and sales information or upload a CSV with that information and the service will conduct API calls to gather information about the vehicle and store it in a database. 
* (FR-3) Requirement from (UR-3): All the vehicles from the database will be presented in a 'Browse Vehicles' page as a card for easy readability and to quickly understand all the vehicles available on one page. 
* (FR-4) Requirement from (UR-4): Each 'card' representing a vehicle on the 'Browse Vehicles' page will link to a dynamically routed landing page that shows in a table all the information about that vehicle including specifications, features, and sales information. 
* (FR-5) Requirement from (UR-5): On the 'Browse Vehicles' page, dropdowns on the top of the page allow the user to filter by vehicle specs (type, body, make, fuel type, electrification level, drive type, country manufacturers, year), and filter by safety features (adaptive cruise control, rear parking camera, and many more)
* (FR-6) Requirement from (UR-6): On the 'Browse Vehicles' page, dropdowns on the top of the page allow the user to choose what parameters to sort by (price, date added, profit, mileage, and more). 
* (FR-7) Requirement from (UR-7): Under each 'card' representing a vehicle in inventory as well as its dynamically routed landing page, a field automatically presents the profit of the vehicle (sale-dealer price).
* (FR-8) Requirement from (UR-8): Under each 'card' representing a vehicle in inventory as well as its dynamically routed landing page, a field presents when a vehicle was updated in inventory as well as a sorting option by updated date. 


# Non-Functional Requirements
* (FR-1) Requirement from (UR-1): API endpoints are secured to prevent man-in-the-middle attacks if a user is not logged in.
* (FR-2) General: Material UI is used throughout the front-end for a seamless, easy-to-use, and easy-to-navigate interface. 
* (FR-3) General: A search bar in the 'Browse Vehicles' page allows the user to search for a car by make or model, even after selecting filtering or sorting criteria. 
* (FR-4) General: Because the solution is targeted toward small car dealers (expected less than 1000 vehicles in inventory),  filtering is done by the React component (front-end) level to avoid multiple API calls and query finds. Also, it was decided that all the vehicles are presented on one page as opposed to using pagination so that the user can easily filter and sort through all the vehicles without going through multiple pages. 

# Use Cases
* (UC-1): From FR-2, the user will go to the address https://CooperCars.com, choose sign-up to create their account and register.
** Assumption(s): The domain name is selected, owned, and configured for this app's use.
** Link to definition page
* (UC-2): From FR-1, the user will be presented with available vehicles at the dealer, particularly those that may fit their needs.
* (UC-3): From FR-3, the user will be able to maintain a list of vehicles they are interested in
* (UC-4): From FR-5 to FR-7, the user can access a chat to inquire about specific vehicles and chat with the dealer
* (UC-5): From FR-8, the user is able to narrow their browsing results by choosing one or more filters to apply
* (UC-6): From FR-9, the user will be able to edit their personal profile information
* (UC-7): From FR-10 and FR-14, the employees can enter in a vehicle’s info or get it automatically through a VIN number to add the vehicle to the inventory.
* (UC-8): From FR-11, the employees will be presented with the profit the dealer will gain for each vehicle.
* (UC-9): From FR-12, the employees will be presented with the date the vehicle was added to the inventory.
* (UC-10): From FR-13, the employee accounts can register new employees of the dealer.
* (UC-11): From FR-4, the user or employee will be able view all available information about a particular vehicle (accident history, recall history, etc.)

# User Stories <AGILE BACKLOG> <be>
## TODO: rewrite all of these to align with user stories from board.
* ([US-1](https://github.com/cooper-ece-366/david-steven-eric/wiki/User-Stories-from-Functional-Requirements)): Create Proof-of-Concept Java back-end application.
* ([US-2](https://github.com/cooper-ece-366/david-steven-eric/wiki/User-Stories-from-Functional-Requirements#us-2)): Create navigation bar to switch through different tabs.
<br><br>---------------below: these are OLD!!!!! redo this--------------------
* (US-?): From UC-7, implement a CSV source or an API for vehicle specification information.
* (US-?): From UC-11, scrap information on vehicle history from online sources.
* (US-?): From UC-2, develop an algorithm that provides a vehicle recommendation to the user based on previous browsing history.
* (US-?): From UC-5, build a filtering tool by vehicle features.
* (US-?): From UC-6, implement dashboard GUI, css packages.
* (US-?): From UC-3, implement a database that stores vehicles and info pertaining to each one
* (US-?): From UC-4, implement a chat system between customer and employee accounts.
* (US-?): From UC-8, add a “profit” data field to the vehicle model
* (US-?): From UC-9, add a “date added” data field to the vehicle model

Convert each User Story above [here](https://github.com/cooper-ece-366/david-steven-eric/wiki/User-Stories-from-Functional-Requirements)