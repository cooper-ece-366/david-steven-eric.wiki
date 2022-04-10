[< back to wiki top <](https://github.com/cooper-ece-366/david-steven-eric/wiki)
# Business Outcomes
## User Requirements

![image](https://user-images.githubusercontent.com/35153739/155907157-ad1fb209-2b0d-4bf9-97ad-8534a7ce8828.png)
![image](https://user-images.githubusercontent.com/35153739/155907166-fb4bba93-c9cc-4dac-bfa3-2fb4f8d283f4.png)


_in no particular order_

* (UR-1) The user can view all the cars available from a “View all models” page
* (UR-2) The user can sign into their account, or register if they do not have an account
* (UR-3) The user will be able to save vehicles they are interested in
* (UR-4) The user will be able to view specific information regarding each car in the dealer’s lot that is available (advanced safety features, miles driven, vehicle history reports, etc)
* (UR-5) The user will be able to send the dealer a message regarding a specific car
* (UR-6) The user will be able to view all messages from the dealer to them
* (UR-7) The user will be able to filter for specific cars (price range, color, brand, new/used)
* (UR-8) The user will be able to modify user information from an accounts page
* (UR-9) The dealer will scan/enter a VIN number into the application which will auto-fill information about the vehicle. 
* (UR-10) The dealer can change and add information about the vehicles in the database.
* (UR-10) The application will calculate the net profit of a certain vehicle.
* (UR-11) The application will calculate the amount of time a vehicle has been sitting in inventory. 
* (UR-12) Employees of the dealer can sign into their account, or register a new employee if they do not have an account. 
* (UR-13) The dealer can create custom lists of vehicles based on their recommendations and supply
* (UR-14) The application will recommend similar vehicles based on a user’s browsing history.


## System Requirements
* (SR-1) The user will use the app via a web or mobile browser
* (SR-2) Database service that holds user information (mySQL and/or noSQL)




# User Profiles (Role)
* The consumer (general public)
* Employees of the car dealer


# Functional Requirements
* (FR-1) Requirement from (UR-1): All cars that are available in that specific store should be listed 
* (FR-2) Requirement from (UR-2): Landing page for users to sign in or register
* (FR-3) Requirement from (UR-3): Page for specific car should have a “like / follow” feature
** Assumption: User is logged in
* (FR-4) Requirement from (UR-4): API calls to Vehicle model
* (FR-5) Requirement from (UR-5): A button on a vehicle page to send a message
* (FR-6) Requirement from (UR-5): The message should automatically note which vehicle the user is querying for (e.g. a small note on the top of the message box) 
* (FR-7) Requirement from (UR-6): A button located on a base template for all pages (e.g. a navbar that appears on every page) for message notifications
* (FR-8) Requirement from (UR-7): The user can specify which filter they would like to apply
** Assumption: Default is by some metric (date posted) 
* (FR-9) Requirement from (UR-8): The user can access a settings page for their account
* (FR-10) Requirement from (UR-9): Employee accounts can access a "add vehicle" button which brings up a page with text boxes to enter in vehicle info. Can also enter in VIN and application will auto fill info.
* (FR-11) Requirement from (UR-10): Vehicle pages viewed by employee account have a line displaying profit from selling vehicle
* (FR-12) Requirement from (UR-11): Vehicle page contains a short text line showing the date vehicle was obtained by dealer
* (FR-13) Requirement from (UR-12): Landing page to register new employee account
* (FR-14) Requirement from (UR-13): Button for employee account that brings up list to which vehicles can be added



# Non-Functional Requirements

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
<br>
---------------below: these are OLD!!!!! redo this--------------------
<br>
* (US-?): From UC-7, implement a CSV source or an API for vehicle specification information.
* (US-?): From UC-11, scrap information on vehicle history from online sources.
* (US-?): From UC-2, develop an algorithm that provides a vehicle recommendation to the user based on previous browsing history.
* (US-?): From UC-5, build a filtering tool by vehicle features.
* (US-?): From UC-6, implement dashboard GUI, css packages.
* (US-?): From UC-3, implement a database that stores vehicles and info pertaining to each one
* (US-?): From UC-4, implement a chat system between customer and employee accounts.
* (US-?): From UC-8, add a “profit” data field to the vehicle model
* (US-?): From UC-9, add a “date added” data field to the vehicle model
* (US-?): From UC-10, write a proof of concept Java application that accepts a VIN number, pulls data from an online source, and adds vehicles specifications into a database (CSV for now). 
Convert each User Story above [here](https://github.com/cooper-ece-366/david-steven-eric/wiki/User-Stories-from-Functional-Requirements)