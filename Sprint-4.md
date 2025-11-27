## Value Proposition
### Main
With our app we give car owners the possibility to put their car on rent so that people that can not afford a car and need one have the opportunity to use one. We focus on giving our users the best experience as they can find huge variety of cars and have direct contact with the owner of the car, in case they need anything. For our car owners, we give him the security that their vehicle is in safe hands and in case something happens, the renter should answer in case the insurance does not cover the damage. We aim to give both our costumers the satisfaction and tranquility that their are taking part in an exchange in which both sides are benefitted.

### Secondary
1. Smart pricing & matching – algorithms recommend fair rental prices and match users with cars that fit their needs, maximizing trust and convenience.
2. Fraud & risk reduction – smart features detect anomalies (unusual booking patterns) to protect owners and renters.
3. Context-Aware Adaptation – the app uses CAS to adjust availability based on environment (location, time, weather, traffic) so offers are always relevant.
4. Dynamic insurance options – CAS suggests the right insurance tier depending on trip context (long trip, night use, risky zones).
5. Seamless experience – together, smart + CAS features make the service safer, more reliable, and uniquely personalized compared to traditional rental companies.

### How our App Justify the Value Proposition?
#### Implemented Features
* LLM Price Suggestion: When a host is listing a car, the LLm takes the details and features and suggests a competitive rental price.
* Authentication: Each user has a different and personalized app depending on his interactions inside the app.
* External Services: Use of google maps for giving the user an easier way to locate vehicles.
* Context Aware: The app adjust according to the context of the user, this gives it a more personal touch and makes it that even the app is the same each user can have a different UI and thus make it more personal and different from the rest.
* Metrics Analytics: This helps us as we can understand the patterns that our users are shaping towards to and by that we can either create or update features and screens that can be of the user interest.
* Use of Local Device Storage: This makes the app safer as the user private files are stored locally and the app does not move that data to avoid possible data leaks.
* Use of Ecn Strategies: This makes that the user can use the app even though he has no connection, this can be crucial when the user wants to consult about a specific data or historic data and he has no connectivity.
* Use of MultiThreading and Feature Optimization: This makes the app faster and more dynamic to use, so that the user is not stuck on eternal loading pages, but that time instead he can spend it on another functionality, this means that there is no app dead time.

#### BQ
* Type1: These questions helps us to clarify doubts about app behaviour in general. Our aim is to make that behavior as simple and friendly as possible so that the user wants to interact with our app.
* Type2: These questions help us to identify all the users patterns and tendencies, so that we can shape our app to improve their experience. Some of the tendencies we aim to identify are the most common characteristics on rented vehicles, as well as the highest rental areas on a city.
* Type3: These questions help us to understand how to improve the User Experience by understanding possible setbacks that need to be fixed so that the user can have a more suitable User Interaction with our app. Inside these questions we aim to identify loading times and blockages that difficult the user app usage.
* Type4: These questions help us to comprehend how we can monetize our app, we can identify which data is of interest to outside companies and by that we can be able to obtain that data, shape it and showcase it to interested companies such as insurance companies.
* Type*: These questions cover all of the above, yet the main objective is to be able to understand the user experience and improve it as this proves to be a cycle. Bad App → Bad User Experience → No Users → No Data to Showcase 

#### Revenue Model
* Ad based revenue model - The ads are placed depending on the most viewed screens
* Collected Data Analysis - These analysis can include the common characteristics on the rented vehicles

It is important to understand what the users are spending most of their time, in order to display ads on those screens and improve the functionalities they spent less time on. By improving this functionalities we can give the user an app that is more satisfactory to use. Additionally, it is important that the collected data analysis is shared to external providers and companies as an analysis and not the raw data, by that we avoid exposing our users confidentiality.

#### Collected Data
* Location Data - GPS or Map Vehicles Coordinates
* Historic Prices - LLM Feature and Daily Pricing Historial
* Vehicle Data - Pricing and Vehicle Availability, many options to chose
* User Data - Credentials and User Driving Status
* Booking Data - Host Income Data
* Functionalities Usage - Analysis for BQ, most and least frequently used features
* Messaging Data - User interactions and Connectivity Check

In general, the collected data helps to personalize the app for every user as we can understand all of the patterns and behaviours our users are taking inside our app and by that we can know what the user will expect from us, improving over the competence.

## Micro-Optimization Strategies
## Kotlin

### Feedback Form View before 
<img width="1280" height="740" alt="image" src="https://github.com/user-attachments/assets/7047d07a-9e51-4ea8-8e53-a22716d80d74" />
<img width="1280" height="352" alt="image" src="https://github.com/user-attachments/assets/f6a0eb1b-fa2a-4eb4-a693-429135408a55" />
<img width="1280" height="351" alt="image" src="https://github.com/user-attachments/assets/c67f88a8-8605-4c6f-bdfc-43bcc83cf41b" />

### Feedback Form View after
<img width="1280" height="503" alt="image" src="https://github.com/user-attachments/assets/63aa6773-e778-4e46-8377-d7954d1d5ef9" />
<img width="1280" height="570" alt="image" src="https://github.com/user-attachments/assets/ca1b50de-ef79-46c5-ba47-f8b1c5954184" />
<img width="1280" height="650" alt="image" src="https://github.com/user-attachments/assets/f8fd96c0-16ba-4c5f-80bd-b4e79147e5f1" />

### **Strategies Applied**

#### Threading & Concurrency Optimization
- All Room database operations were moved to `Dispatchers.IO` using `withContext()` to avoid blocking the main UI thread.  
- The combination of `viewModelScope.launch` and `IO` context ensures responsive execution and smoother UI updates.

#### Lazy Initialization
- The DAO, Repository, and ViewModel are initialized using Kotlin’s `by lazy` delegate.  
- This avoids unnecessary memory allocation and improves fragment load time.

#### Error Handling & Async Callbacks
- Added structured callbacks (`onSuccess`, `onError`) in `FeedbackViewModel` for robust asynchronous control.  
- UI feedback is provided instantly through `Snackbar` instead of blocking `Toast` messages.  
- The submit button is disabled while saving, preventing duplicate entries.

#### WorkManager Optimization
- Implemented `enqueueUniqueWork("FeedbackSync", ExistingWorkPolicy.KEEP)` to prevent duplicate background sync jobs.  
- Reduces redundant API calls, battery usage, and thread contention.

#### UI Responsiveness
- Improved UX flow with real-time status messages and better visual feedback.  
- Safe state clearing ensures no memory leaks or redundant object references.


#### Currency View before
<img width="1280" height="572" alt="image" src="https://github.com/user-attachments/assets/1aac881c-097c-4e15-b4ba-6d76461e4214" />
<img width="1280" height="330" alt="image" src="https://github.com/user-attachments/assets/3173cd48-6cae-47e3-91e8-369b66a4bbbf" />
<img width="1280" height="336" alt="image" src="https://github.com/user-attachments/assets/b6659994-07ce-424d-84fc-fd1ef0ec0858" />


#### Currency View after
<img width="1280" height="470" alt="image" src="https://github.com/user-attachments/assets/f9146310-92bf-4d6b-a514-8179bd7b3721" />
<img width="1280" height="478" alt="image" src="https://github.com/user-attachments/assets/a46ba91d-bd58-409b-adc3-043f3f82baa2" />
<img width="1280" height="756" alt="image" src="https://github.com/user-attachments/assets/b77f5013-b5bb-4bd2-82b3-c746f02e49c5" />

### **Strategies Applied**

#### Persistent + Time-Based Caching Strategy
- Implemented caching via `DataStore` to save the last currency suggestion and avoid redundant lookups.  
- Added time validation (24-hour TTL) to refresh suggestions only when the cache expires.

#### Multi-Threading / Coroutine Optimization
- Heavy I/O operations (geocoder, SIM, and locale lookups) now run on `Dispatchers.IO` or `Dispatchers.Default`.  
- Prevents main-thread blocking and ensures smooth UI animations during background computation.

#### Strategy Pattern Refactor
- Refactored logic into modular strategies:
  - `GeoCurrencyStrategy`  
  - `SimCardCurrencyStrategy`  
  - `LocaleCurrencyStrategy`
- Allows sequential fallback and easier future extensions (e.g., IP-based or manual override).

#### UI Rendering Efficiency
- Improved highlighting performance using density-based stroke width and dynamic color selection.  
- Reuses cached preferences to instantly update the selected currency on launch.


### Flutter

## New Features
### Kotlin
* Insurance selector and recomendation

### Flutter
* Add Credit Cards
* Time Analytics

## New Views
### Kotlin
#### Insurance View
<img width="463" height="720" alt="image" src="https://github.com/user-attachments/assets/edceb93c-35be-4a4d-8a64-2776c08fccfa" />

### Flutter
#### About Us View
<img width="468" height="720" alt="About Us View" src="https://github.com/user-attachments/assets/841c0538-3ee2-42ad-bd5e-b80a5ac39217" />

#### Payments View
<img width="460" height="729" alt="Payment View" src="https://github.com/user-attachments/assets/8a512b29-3a20-4108-a6bb-9a35851c2d02" />

#### Fees and Taxes View
<img width="463" height="719" alt="BQ View 1" src="https://github.com/user-attachments/assets/d47daea8-86ab-462a-b921-4e51c3a791d0" />

## BQ
### Kotlin
* How long does the user spend on the chat section before switching to another section inside the app? - Type 2

* How many times does the user passes page from one to another while looking up for vehicles? - Type 3 - Jairo Fierro

* What is the average daily cost of all active insurance plans? - Type 4 - Juan F Puig
<img width="463" height="720" alt="image" src="https://github.com/user-attachments/assets/edceb93c-35be-4a4d-8a64-2776c08fccfa" />

The new Insurance Selection feature was implemented within the Payments section of the car rental app.
It allows users to explore and choose among three types of insurance coverage, receive a smart recommendation based on their rental duration, and persist their choice across sessions — even without internet connectivity.

### Flutter
* What is the average daily price for vehicles who have had their price updated in the previous week? - Type 2

* What is the average amount of money collected from fees and taxes across all bookings? - Type 4
<img width="463" height="719" alt="BQ View 1" src="https://github.com/user-attachments/assets/d47daea8-86ab-462a-b921-4e51c3a791d0" />

This view lets you see the the average fees and taxes collected across all bookings.

* How is the user spending time inside the app, and how does this time can help to decide about the ad placement decisions? - Type * - Juan E Diaz
<img width="463" height="720" alt="BQ View #1" src="https://github.com/user-attachments/assets/9998d57f-f2d5-42bd-8cb1-cb7fc5adae7e" />
<img width="463" height="719" alt="BQ View #2" src="https://github.com/user-attachments/assets/ae9e1216-1c86-4274-81ad-915c5ee30fb1" />

With this view the user can have a record of the time he has spend on Qovo and focusing on the most and least viewed screens. With this it is possible to identify the screens the users are consuming more and decide where to put ads.

## List of Functionalities & Design Details - Do not Touch Juan Diaz Edits it Later
### Features List
#### Kotlin
##### Sprint 2
- Authentication (login, registration).
- Dark/light theme support.
- Top 5 vehicles rated
- Notifications feature
- Smart feature (recommend the currency)
- Google Maps to view vehicle locations( external service)
- Camera to upload vehicle photos ( sensor)

##### Sprint 3
- Basic chat list and conversation view connected with the backend.
- Analytics of metrics of usage.
- Forms of improvements
- Price per kilometer analysis
- Coroutine with dispatcher
- Multiple nested coroutines with I/O 
- Vehicle Memory Cache (LRU Memory Cache)
- Database of rooms for local vehicle storage
- Occasional connectivity: Complete offline synchronization system

##### Sprint 4


#### Flutter
##### Sprint 2
- Authentication (login, registration).
- View vehicles (search and category filter).
- Create bookings.
- Google Maps integration for previous destinations.
- Camera usage for uploading vehicle photos.
- Basic chat list and conversation view.
- Dark/light theme support.

##### Sprint 3
- Booking reminder notifications and countdown timer.
- Local pricing suggestion with LLM integration.
- Visited places history view.
- Enhanced chat with unread badge counts.
- Vehicle listing creation with suggested prices.
- Multi-threaded parsing and real-time chat updates (see **Multi-Threading Strategies**).
- LRU caches for vehicle details and paginated lists (see **Caching Strategies**).
- Analytics For User Income
- Analytics For Car Demand
- Analytics For User Trends

##### Sprint 4

### Business Questions (BQ)
#### Kotlin
##### Sprint 2
###### Which are the top three highest-rated vehicles available for the user’s selected dates and location?
- Type 2 
- Marcos España 
- Description: Retrieves and displays the top-rated vehicles filtered by the user’s selected date range and area.

###### Has one hour elapsed since the user’s successful sign-in without initiating a booking, and should the app now send a one-time reminder that deep-links into the booking flow? 
- Type 2 
- Juan Felipe Puig 
- Description: Analyzes when the user accesses and authenticates to the application, and if they do not make a reservation, then triggers an alert after one hour.

###### Which payment methods (credit card, PSE, digital wallets) have shown the lowest adoption among users in the past 3 months? 
- Type 3 
- Jairo Fierro 
- Description: Compute and show the least-used payment methods (credit card, PSE, wallets, etc.) over the last 90 days.

##### Sprint 3
###### Which app funcionalities are reported more often for being incomplete, and what do the app users report they want to see in these functionalities?
- Type 3 
- Juan Felipe Puig 
- Description: This functionality allows users to report incomplete or missing features directly from the app. When the user fills out the feedback form (feature name and comment) and submits it, the information is first stored locally using Room Database, ensuring data persistence even without Internet connection. Then, through an Eventual Connectivity Strategy implemented with WorkManager, the app automatically detects when a network connection is available and uploads the pending feedback entries to a Google Form, which stores them in a linked Google Sheet for later analysis. This approach combines offline storage and background synchronization to guarantee reliable feedback collection, prevent data loss, and provide developers with centralized insights into which functionalities users want improved.


###### Which app functionalities (e.g., search filters, chat with owner, damage report) are used on average fewer than 2 times per week per user? 
- Type 3 
- Marcos España
- Description: Every time a user interacts with a feature (e.g., searching vehicles, booking, sending messages), the backend automatically logs it using a decorator. Each log stores the user ID, feature name, and timestamp in the `feature_usage_log` table. Analytics queries then calculate the **average weekly usage per user**. Features used less than the threshold (e.g., twice per week) are flagged as low usage. On the admin side, when the Metrics screen opens, the app makes two parallel API calls: one for low-usage features and another for general stats. The ViewModel updates the UI reactively using `StateFlow`, and Compose displays the results in cards — allowing admins to quickly identify which features are underused.

###### What is the current average rental price and price range of available vehicles within a configurable radius of the user's location? 
- Type 2 
- Jairo fierro 
- Description: This feature provides users with real-time information on vehicle rental prices in their geographic area. Upon accessing the Price Analysis screen, the application obtains the user's current location using GPS coordinates and allows them to set a search radius via an interactive slider (from 1 to 20 kilometers). The system then queries all available vehicles within that radius through the server API, which returns vehicle data, including coordinates and daily rental rates. The application performs local aggregation calculations to determine the average price, minimum and maximum price range, and the total number of vehicles in the selected area. This analysis is displayed on a visually organized card that automatically updates as the user adjusts the search radius. The implementation leverages geolocation filtering, real-time data processing, and Jetpack Compose's reactive user interface to deliver actionable pricing information. This helps users make informed rental decisions by understanding market rates in their immediate environment, while supporting the Eventual Connectivity architecture by caching the last known location and price data locally using Room Database, ensuring the feature remains partially functional even without an internet connection with the results cached.

##### Sprint 4


#### Flutter
##### Sprint 2
###### How much time remains before the user’s active booking starts, and has it reached the threshold (of 1 hour) to trigger a reminder notification? 
- Type 2 
- Juan Esteban Diaz C 
- Description: Focuses on determining how much time a user has before their booking starts; when the time is below 1 hour it sends a notification.

###### What is the average loading time of the chats page on Android and iOS, and does it meet the 3-second performance goal? 
- Type 1 
- Juan Camilo Lopez 
- Description: Measures the mean loading time of the conversations screen across both platforms and validates whether the performance target of three seconds is achieved.

###### What is the average loading time of the vehicle search screen on Android and iOS, and does it meet the 2-second goal defined by the development team? 
- Type 1 
- Juan Pablo Baron 
- Description: Calculates the average time taken to load the vehicle search screen on both mobile platforms and checks if it satisfies the two-second benchmark agreed by the team.

##### Sprint 3
###### Which areas of the city generate the highest rental demand? 
- Type 2 
- Juan Camilo Lopez
- Description: For this question we considered important to generate a bar char for checking the amount of rentals that are done in a city. For that the front will recieve the coordinates for the bookings and translate them into their exact places with the help of an external function. With that it would be possible to check all the information for the places and their rentals quantity.

###### What is the average monthly income generated by an owner renting out their car? 
- Type 4 
- Juan Pablo Baron
- Description: For this question we considered important to have the information for the owners, the average amount of money the make by month and their total income to the date. Additionally to that it was important to show the total owners registeres, the total money generated and the average income by owner. It also shows information about the month and shows the owners income.

###### In which geographical zones and time slots does vehicle rental demand peak, information that could be valuable for insurance companies and mobility partners? 
- Type 4 
- Juan Esteban Diaz C 
- Description: For this question we wanted to focus on not just the places, we wanted to focus mainly on the type of vehicles that are rented, for that we take out the information for the rented vehicles, included their maker/brand, model year, transmission type, amount of trips/rentals, fuel type and more metrics which helps to understand possible patterns inside the customers.

##### Sprint 4


### Eventual Connectivity Strategies (Ecn)
#### Kotlin

#### Flutter

### Local Storage Strategies
#### Kotlin

#### Flutter

### Multi-threading Strategies
#### Kotlin

#### Flutter

### Caching Strategies
#### Kotlin

#### Flutter

## APK
### Kotlin

### Flutter

## Ethics Video
