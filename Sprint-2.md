## Implemented Business Questions

## Analytics Pipeline

## Architectural Design

### Backend Design
<img src="https://github.com/user-attachments/assets/0a521917-12a5-49ee-afa5-33c3fdbc08ff" alt="Backend Design" width="600"/>

### Kotlin Design
<img src="https://github.com/user-attachments/assets/ae04d3f3-e351-421c-839b-df838e463a7d" alt="Kotlin Design" width="600"/>

## Implemented Functionalities

## Documentation of Kotlin Team

### Patterns:
 
- *Repository Pattern* – Implemented by: Marcos España  
  Manages data operations and abstracts the data source layer to improve code organization and maintainability.

- *Strategy Pattern* - Implemented by: Juan Felipe Puig 
  Allows an object to dynamically choose and change its behavior at runtime from a family of interchangeable algorithms.

Pendiente - Jairo Fierro

###  Bussines Question:
1. Which are the top three highest-rated vehicles available for the user’s selected dates and location?  
   Owner: Marcos España  
   Description: Retrieves and displays the top-rated vehicles filtered by the user’s selected date range and area.

2. How much time remains before the user’s active booking starts, and has it reached the threshold (of 1 hour) to trigger a reminder notification?
   Owner: Juan Felipe Puig
   Description: Analyzes when the user accesses and authenticates to the application, and if they do not make a reservation, then triggers an alert after one hour.

BQ Jairo Fierro


### Features implemented:

- Context-Aware Feature: Automatic Dark Theme activation based on the user’s local time (enables dark mode during late hours for better user experience).

- Authentication:
  Secure JWT-based authentication to protect API endpoints and maintain user session integrity.

- Vehicle Ranking: 
  Functionality to retrieve and display the top three highest-rated vehicles for a given area and selected dates.

- Currency Suggestion:
  Smart functionality that detects the location of the cell phone or device using different methods in case one does not work and suggests a currency to use.

<img width="199" height="445" alt="image" src="https://github.com/user-attachments/assets/78adf33a-569b-4817-ae4e-b8ea349ea711" />


- Notification for booking:
  Functionality that detects whether the user has successfully authenticated in the backend and, after one hour, sends a notification if they have not made a reservation in the application.

<img width="402" height="894" alt="image" src="https://github.com/user-attachments/assets/a595c480-e7c2-4d22-8a03-147c87918ada" />




