## Implemented Business Questions

### Kotlin

1. Which are the top three highest-rated vehicles available for the user’s selected dates and location?  
   Owner: Marcos España  
   Description: Retrieves and displays the top-rated vehicles filtered by the user’s selected date range and area.

2. Has one hour elapsed since the user’s successful sign-in without initiating a booking, and should the app now send a one-time reminder that deep-links into the booking flow?  
   Owner: Juan Felipe Puig  
   Description: Analyzes when the user accesses and authenticates to the application, and if they do not make a reservation, then triggers an alert after one hour.

3. Which payment methods (credit card, PSE, digital wallets) have shown the lowest adoption among users in the past 3 months?  
   Owner: Jairo Fierro  
   Description: Compute and show the least-used payment methods (credit card, PSE, wallets, etc.) over the last 90 days.

<img width="402" height="894" alt="image" src="https://github.com/user-attachments/assets/5ee6d91b-ec1f-4eca-9798-bdf1a359824e" />

### Flutter

1. How much time remains before the user’s active booking starts, and has it reached the threshold (of 1 hour) to trigger a reminder notification?  
   Implemented By: Juan Esteban Diaz C  
   Description: Focuses on determining how much time a user has before their booking starts; when the time is below 1 hour it sends a notification.

2. What is the average loading time of the chats page on Android and iOS, and does it meet the 3-second performance goal?  
   Type: 1  
   Implemented By: Juan Camilo Lopez  
   Description: Measures the mean loading time of the conversations screen across both platforms and validates whether the performance target of three seconds is achieved.

3. What is the average loading time of the vehicle search screen on Android and iOS, and does it meet the 2-second goal defined by the development team?  
   Type: 1  
   Implemented By: Juan Pablo Baron  
   Description: Calculates the average time taken to load the vehicle search screen on both mobile platforms and checks if it satisfies the two-second benchmark agreed by the team.


## Analytics Pipeline

The Analytics Pipeline is centered on developing an answer to the BQ type 2: How much time remains before the user’s active booking starts, and has it reached the threshold (of 1 hour) to trigger a reminder notification? Thanks to the pipeline we can get the confirmed bookings for a user, and it helps to sort them according to the time left for them to begin, and for the case when a booking has a time of 1 hour or less, it helps to implement a notification system. The data is taken out from the postgres database, so basically it is a get for all the bookings, later in the back there is a calculation of the time a booking has left from beginning at the actual time. For example, if the booking is for 19:20 and the current system time is 18:00 the back will respond with 1h20 because it is the time left for the booking to start. Later this response is received at the front and the bookings are sorted according to the time it has before starting, giving the most importance to the ones that are more close to begin. So basically the pipeline takes the raw booking data and outputs the time left for everyone of them and if there is need for a notification or not.

The following diagram represents the pipeline procedure:

<img width="600" alt="ANALYTICS PIPELINE" src="https://github.com/user-attachments/assets/d69f49ea-afb5-4e24-9fee-c4684826a962" />


## Architectural Design

### Backend Design
<img src="https://github.com/user-attachments/assets/0a521917-12a5-49ee-afa5-33c3fdbc08ff" alt="Backend Design" width="600"/>

### Kotlin Design
<img src="https://github.com/user-attachments/assets/ae04d3f3-e351-421c-839b-df838e463a7d" alt="Kotlin Design" width="600"/>

### Flutter Design
<img width="600" alt="FLUTTER APP ARCHITECTURE" src="https://github.com/user-attachments/assets/a8deac96-a57d-448d-8cd7-36bcda06cab1" />


## Implemented Functionalities

### Documentation of Flutter Team

#### Patterns:

- *Factory* – Implemented by: Juan Esteban Diaz C  
  The factory pattern is used on the frontend for creating data models from the JSON responses from the back. Inside the models for booking there is a presence of factory constructors for being able to map the response JSON obtained from the back (Analytic Pipeline Services). This makes it easy that on the frontend the JSON answer can be interpreted as an instance of bookings model.

- *MVVM (Model–View–ViewModel)* – Implemented by: Juan Pablo Baron.
  In the Flutter app we adopted the MVVM architecture. Each feature under `lib/presentation/features` is separated into `view` and `viewmodel` subpackages. Views (widgets) such as the login screen depend on their corresponding ViewModel via the Provider package and bind to reactive state. View models extend `ChangeNotifier`, hold a reference to a repository (e.g., an `AuthRepositoryImpl`), expose state variables (status, errors, tokens) and notify listeners when state changes. Data models live in `lib/data/models` and provide factory constructors to create domain objects from JSON responses. The data access layer (`lib/data/repositories`) defines abstract repositories and their implementations that wrap remote sources. This folder structure decouples views from business logic and data sources and follows MVVM principles.  
  Using MVVM improved the Flutter application's modularity and testability. By isolating UI code in the `view` layer and placing stateful logic in `ChangeNotifier` view models, the team achieved a clear separation of concerns. Repository abstractions allow unit testing of view models without relying on concrete network implementations, and models with factory constructors simplify mapping of JSON to domain objects. Overall, the architecture makes screens easier to maintain and extend, and it encourages reusability across features.

- *Singleton* – Implemented by: Juan Camilo Lopez.
  The Flutter codebase also uses the Singleton pattern to manage shared services. A prime example is the API client in `lib/data/sources/remote/api_client.dart`. It uses a private constructor and a static instance so the factory returns the same configured HTTP client (single `Dio` instance with base URL and token), ensuring one shared entry point for network access and secure-storage token handling across the app.  
  Employing a Singleton for the API client centralizes configuration and avoids multiple instantiations of network clients, which conserves resources. It also guarantees that all parts of the app use the same token and interceptors, preventing inconsistent behavior. The pattern simplifies dependency injection by providing a single point of access to remote services and reduces the risk of accidentally creating multiple clients that could lead to socket exhaustion.


#### Features implemented:

- Context Aware:  
  <img width="406" height="721" alt="image" src="https://github.com/user-attachments/assets/f1c85720-3424-4692-91f0-4706c0f40ed6" />

- Registration:  
  <img width="397" height="717" alt="image" src="https://github.com/user-attachments/assets/11aa2c5a-9c4d-4c42-8962-0ea96a459c54" />  
  <img width="397" height="715" alt="image" src="https://github.com/user-attachments/assets/a3e2a93b-8a37-4c2e-a906-7317a2b84fb0" />

- Login:  
  <img width="406" height="716" alt="image" src="https://github.com/user-attachments/assets/8c1d03f8-ec3c-4996-8774-b6e1f9358c89" />  
  <img width="396" height="717" alt="image" src="https://github.com/user-attachments/assets/38b9157b-0301-4cd3-8261-845d4ee553cc" />  
  <img width="399" height="715" alt="image" src="https://github.com/user-attachments/assets/699c2735-18b1-483b-8be8-d187af65d4bc" />

- Camera for uploading pictures of vehicles: When creating a vehicle the user can use the android physical camera for taking a picture of it.  
  <img width="397" height="717" alt="image" src="https://github.com/user-attachments/assets/a7da479a-3d4f-4cfc-97e2-0ab731ea12c0" />

- Google Map for Looking at Previous Destinations: When the user checks his previous destinations, google map will open for him to look at them.  
  This is what the user sees in his visited places screen:  
  <img width="341" height="711" alt="image" src="https://github.com/user-attachments/assets/0154570a-826c-4c82-8153-05dceb14b61b" />  
  And when he clicks in one of the previous destinations:  
  <img width="600" alt="previousDestination" src="https://github.com/user-attachments/assets/99abd759-376a-4c6d-ab22-445efa4e745c" />  
  The app automatically opens Google Maps for looking at the previous destination.

- Booking Notificator: When the user looks at his bookings he will see the information related to it.  
  If the user does not have any booking this is the screen:  
  <img width="353" height="709" alt="image" src="https://github.com/user-attachments/assets/749fba5a-39a8-4a1f-9307-7c336a695b93" />  
  However if he has confirmed bookings:  
  <img width="394" height="715" alt="image" src="https://github.com/user-attachments/assets/d249e190-2da1-41fb-9654-3ccfdd22961f" />

- **Context-Aware Feature – Automatic Dark Mode:**  
  The app’s theme controller automatically switches between light and dark themes based on the device’s local time. By default, dark mode is enabled during the night window from **19:00 to 06:00**. The controller maintains user preferences (`auto`, `light`, `dark`) and a configurable night window, and it recalculates the theme periodically so the UI flips seamlessly at the boundary.

- **Sensor Usage – Camera for Uploading Vehicle Pictures:**  
  To fulfill the requirement of using a phone sensor, the Flutter app integrates the device’s physical camera. When hosts create a new vehicle listing, they can take photos with the built-in camera and upload them directly from the app.

- **Type 2 Questions (Analytics Pipeline):**  
  Type-2 business questions are answered through data collected and processed by our analytics pipeline. This pipeline derives insights into user behavior and app performance—e.g., computing the time remaining for upcoming bookings and triggering notifications when thresholds are reached.

- **Smart Feature – LLM Price Suggestion:**  
  We integrated LangChain to connect to a Large Language Model (LLM). When a host lists a car, the feature analyzes the vehicle’s details (model, year, features) and suggests a competitive rental price, simplifying pricing decisions.

- **External Service Usage – Google Maps for Visited Places:**  
  The application uses the Google Maps API to display a user’s previously visited trip destinations. The “Visited Places” screen embeds a map and shows pins of the locations, providing a visual history of activity.


### Documentation of Kotlin Team

#### Patterns:

- *Repository Pattern* – Implemented by: Marcos España  
  Manages data operations and abstracts the data source layer to improve code organization and maintainability.

- *Strategy Pattern* – Implemented by: Juan Felipe Puig  
  Allows an object to dynamically choose and change its behavior at runtime from a family of interchangeable algorithms.

- *Use Case / Interactor* – Implemented by: Jairo Fierro  
  It encapsulates business logic into reusable, testable units that orchestrate data flow between the presentation layer and data sources, ensuring a clear separation of concerns and allowing the application to remain independent of the details of the framework.

  How the use case/interactor was implemented??  
  The pattern was applied to the payment method analysis functionality (PaymentAnalytics), following the Clean Architecture with the following flow:  
  **UI → ViewModel → Use Case → Repository → API**  
  Main components:  
  • **GetPaymentMethodAdoption (Use Case):** Executes the business logic  
  • **PaymentsRepository (Interface):** Defines the data contract  
  • **PaymentAnalyticsRepository (Implementation):** Obtains data from the API  
  • **PaymentAnalyticsViewModel:** Coordinates execution and manages UI state

  Benefits achieved:  
  • **Separation of Concerns:** Each layer has a single responsibility  
  • **Dependency Inversion:** ViewModel depends on abstractions, not implementations  
  • **Single Responsibility:** Use Case executes only one business operation  
  • **Testability:** Decoupled layers allow unit testing with mocks  
  • **Reusability:** The same Use Case can be used in multiple contexts without duplicating code


#### Features implemented:

- Context-Aware Feature: Automatic Dark Theme activation based on the user’s local time (enables dark mode during late hours for better user experience).

  White theme:  
  <img width="199" height="445" alt="Screenshot 2025-10-04 at 8 59 42 PM" src="https://github.com/user-attachments/assets/0dbc74fc-e13f-43e8-b0be-681b7e397c12" />

  Dark theme:  
  <img width="199" height="445" alt="Screenshot 2025-10-04 at 9 04 02 PM" src="https://github.com/user-attachments/assets/97ca8b88-fccd-4cff-bf91-b4878163cb7a" />

- Authentication:  
  Secure JWT-based authentication to protect API endpoints and maintain user session integrity.

- Vehicle Ranking:  
  Functionality to retrieve and display the top three highest-rated vehicles for a given area and selected dates.  
  <img width="199" height="445" alt="Screenshot 2025-10-04 at 9 00 06 PM" src="https://github.com/user-attachments/assets/83717cdf-be7a-4681-baae-4892711ef9ef" />  
  Filters:  
  <img width="199" height="445" alt="Screenshot 2025-10-04 at 9 00 19 PM" src="https://github.com/user-attachments/assets/77fa07c0-907f-4dc2-9784-f7de9921ddaa" />

- Currency Suggestion:  
  Smart functionality that detects the location of the cell phone or device using different methods in case one does not work and suggests a currency to use.  
  <img width="199" height="445" alt="image" src="https://github.com/user-attachments/assets/78adf33a-569b-4817-ae4e-b8ea349ea711" />

- Notification for booking:  
  Functionality that detects whether the user has successfully authenticated in the backend and, after one hour, sends a notification if they have not made a reservation in the application.  
  <img width="402" height="894" alt="image" src="https://github.com/user-attachments/assets/a595c480-e7c2-4d22-8a03-147c87918ada" />

- Google Maps to view vehicle locations:  
  The vehicle location feature uses a third-party service, the Google Maps API, to display active vehicles on an interactive map. This allows users to view nearby options based on their GPS location and make more informed rental decisions.  
  <img width="402" height="894" alt="image" src="https://github.com/user-attachments/assets/60599e88-632f-4330-af60-b021d822d3ed" />

- Camera to upload vehicle photos:  
  With this functionality, two sensors are used: the camera and the phone’s GPS. When creating a new vehicle, the user can use the device's built-in camera to take a photo directly from the app. This image is uploaded and stored along with the vehicle's license plate, allowing for a more complete visual record of each vehicle in the system.  
  <img width="402" height="894" alt="image" src="https://github.com/user-attachments/assets/882006f2-3940-474c-a723-56da5f453a0a" />  
  <img width="402" height="894" alt="image" src="https://github.com/user-attachments/assets/3f9fc966-d732-4e75-9ec8-0d38c7eb750b" />

## Ethics Video

[Video](https://drive.google.com/file/d/1tdlhrjG494MR9jOB2V7SuL7Fpx6EnHdX/view?usp=sharing)