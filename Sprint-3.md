## Features Implemented
### Kotlin
#### Sprint 2
- Authentication (login, registration).
- Dark/light theme support.
- Top 5 vehicles rated
- Notifications feature
- Smart feature (recommend the currency)
- Google Maps to view vehicle locations( external service)
- Camera to upload vehicle photos ( sensor)


#### Sprint 3
- Basic chat list and conversation view connected with the backend.
- Analytics of metrics of usage.
- Forms of improvements
- Price per kilometer analysis
- Coroutine with dispatcher
- Multiple nested coroutines with I/O 
- Vehicle Memory Cache (LRU Memory Cache)
- Database of rooms for local vehicle storage
- Occasional connectivity: Complete offline synchronization system



### Flutter
#### Sprint 2
- Authentication (login, registration).
- View vehicles (search and category filter).
- Create bookings.
- Google Maps integration for previous destinations.
- Camera usage for uploading vehicle photos.
- Basic chat list and conversation view.
- Dark/light theme support.

#### Sprint 3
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

## Business Questions
### Kotlin
#### Which app funcionalities are reported more often for being incomplete, and what do the app users report they want to see in these functionalities? - Type 3 - Juan Felipe Puig
This functionality allows users to report incomplete or missing features directly from the app. When the user fills out the feedback form (feature name and comment) and submits it, the information is first stored locally using Room Database, ensuring data persistence even without Internet connection. Then, through an Eventual Connectivity Strategy implemented with WorkManager, the app automatically detects when a network connection is available and uploads the pending feedback entries to a Google Form, which stores them in a linked Google Sheet for later analysis. This approach combines offline storage and background synchronization to guarantee reliable feedback collection, prevent data loss, and provide developers with centralized insights into which functionalities users want improved.

#### Which app functionalities (e.g., search filters, chat with owner, damage report) are used on average fewer than 2 times per week per user? - Type 3 - Marcos España
Every time a user interacts with a feature (e.g., searching vehicles, booking, sending messages), the backend automatically logs it using a decorator. Each log stores the user ID, feature name, and timestamp in the `feature_usage_log` table. Analytics queries then calculate the **average weekly usage per user**. Features used less than the threshold (e.g., twice per week) are flagged as low usage. On the admin side, when the Metrics screen opens, the app makes two parallel API calls: one for low-usage features and another for general stats. The ViewModel updates the UI reactively using `StateFlow`, and Compose displays the results in cards — allowing admins to quickly identify which features are underused.

<img width="420" height="630" alt="Screenshot 2025-10-31 at 9 19 50 PM" src="https://github.com/user-attachments/assets/b9d48c56-a23f-49c6-b7bd-428ce70bca04" />

#### What is the current average rental price and price range of available vehicles within a configurable radius of the user's location?
Type 2 - Jairo fierro 
This feature provides users with real-time information on vehicle rental prices in their geographic area. Upon accessing the Price Analysis screen, the application obtains the user's current location using GPS coordinates and allows them to set a search radius via an interactive slider (from 1 to 20 kilometers). The system then queries all available vehicles within that radius through the server API, which returns vehicle data, including coordinates and daily rental rates. The application performs local aggregation calculations to determine the average price, minimum and maximum price range, and the total number of vehicles in the selected area. This analysis is displayed on a visually organized card that automatically updates as the user adjusts the search radius. The implementation leverages geolocation filtering, real-time data processing, and Jetpack Compose's reactive user interface to deliver actionable pricing information. This helps users make informed rental decisions by understanding market rates in their immediate environment, while supporting the Eventual Connectivity architecture by caching the last known location and price data locally using Room Database, ensuring the feature remains partially functional even without an internet connection with the results cached.

<img width="420" height="630" alt="image" src="https://github.com/user-attachments/assets/8dd33c5f-1492-4599-8646-271c4ec90a58" />

### Flutter
#### Which areas of the city generate the highest rental demand? - Type 2 - Juan Camilo Lopez

For this question we considered important to generate a bar char for checking the amount of rentals that are done in a city. For that the front will recieve the coordinates for the bookings and translate them into their exact places with the help of an external function. With that it would be possible to check all the information for the places and their rentals quantity.

<img width="503" height="724" alt="image" src="https://github.com/user-attachments/assets/222c6545-ed44-4188-aa9f-06a0f50d30fe" />

#### What is the average monthly income generated by an owner renting out their car? - Type 4 - Juan Pablo Baron

For this question we considered important to have the information for the owners, the average amount of money the make by month and their total income to the date. Additionally to that it was important to show the total owners registeres, the total money generated and the average income by owner.

<img width="496" height="721" alt="image" src="https://github.com/user-attachments/assets/11baa3e3-420b-482f-b24c-faf91bb5739b" />

It also shows information about the month and shows the owners income.

<img width="502" height="724" alt="image" src="https://github.com/user-attachments/assets/d696b185-2622-4b55-aa91-e6e592e4234c" />

#### In which geographical zones and time slots does vehicle rental demand peak, information that could be valuable for insurance companies and mobility partners? - Type 4 - Juan Esteban Diaz C
For this question we wanted to focus on not just the places, we wanted to focus mainly on the type of vehicles that are rented, for that we take out the information for the rented vehicles, included their maker/brand, model year, transmission type, amount of trips/rentals, fuel type and more metrics which helps to understand possible patterns inside the customers.

So the first part shows the most frequently used vehicles, their characteristics and their amount of trips.

<img width="458" height="715" alt="image" src="https://github.com/user-attachments/assets/e78869c1-5c5c-48f4-8131-8a806a05ae4f" />

The next part consists on all the graphs required for understanding the trends in the customers, it is important to note that the bar graphs contain the percentages and the amount of trips, this for understanding the frequency of an attribute inside the vehicles.

<img width="452" height="722" alt="image" src="https://github.com/user-attachments/assets/62c42075-cfab-465f-9ddf-f71d73a09bc8" />

<img width="470" height="740" alt="image" src="https://github.com/user-attachments/assets/2181b2f5-3dd9-4dc1-8e7f-f8905efb439b" />

<img width="462" height="722" alt="image" src="https://github.com/user-attachments/assets/634cff67-4ebd-4c02-9fa5-ac074670c828" />

## Eventual Connectivity Strategies (ECn)
### Kotlin

<img width="699" height="546" alt="Screenshot 2025-10-31 at 9 45 06 PM" src="https://github.com/user-attachments/assets/635cb9c9-e0ad-4123-ac3e-e30a2dcda527" /> (Marcos España)

<img width="686" height="322" alt="Screenshot 2025-10-31 at 9 45 16 PM" src="https://github.com/user-attachments/assets/bb4ea06d-3bd0-4d36-8ccb-1f9745cf700c" /> (Marcos España)

<img width="687" height="539" alt="Screenshot 2025-10-31 at 9 45 27 PM" src="https://github.com/user-attachments/assets/68326ec5-7f29-48d4-81cf-b3074d0e83fd" /> (Marcos España)

Jairo Fierro - Add vehicle functionality
<img width="687" height="539" alt="image" src="https://github.com/user-attachments/assets/732b4158-ff35-44b8-a731-943a80486e3b" />

<img width="687" height="539" alt="image" src="https://github.com/user-attachments/assets/a4fe8bb0-7a4b-42f4-957d-3888dc353bb7" />

<img width="687" height="539" alt="image" src="https://github.com/user-attachments/assets/76995b61-6c4d-4b9d-9d52-6a94190ad6dd" />

Jairo Fierro - vehicles on the map

<img width="687" height="539" alt="image" src="https://github.com/user-attachments/assets/6c1fb3f9-a516-4d88-9b5c-5db66385713b" />






### Flutter

The main strategy used is the Cache (Permanent) on Network response. This is because it was important to access the data from the external DB and as soon as the system responds store it on the Device Cache so in case it is disconnected the data can still be load locally. Also, we decided to implement an advice message for the user to know the data is not real time, it is instead the Cached data obtained from the previous call of the endpoints. This was considered as the main strategy because we realized that the data that needs to be loaded should be all the data that comes from the GET services, because post services are hard to store all the data. So the focus was to implement the Cache strategy for the get data, but with an advice of the version.

## Local Storage Strategies
### Kotlin
### Relational Local Database – Room  (Juan Felipe Puig)
The app uses **Room**, an abstraction layer over SQLite, as the main local persistence solution for structured data.  
In the **Feedback Form**, this implementation supports the **Eventual Connectivity Strategy**, ensuring that user feedback can still be submitted when the device is offline.

### Room Database (SQLite) + DataStore (Marcos España)
The *Messages* feature implements a **three-layer local storage architecture** to support offline messaging, synchronization, and user preferences.

**How it works:**

- Messages and conversations are stored in a local **Room Database**, which maintains two entities: `ConversationEntity`and `MessageEntity`.
- Each message includes fields such as `needsSync`, `syncedAt`, and `isDeleted` to manage offline states, synchronization, and soft deletes.
- When the user sends a message offline, it’s saved locally with `needsSync = true`.
- A background worker later detects connectivity and uploads unsynced messages, updating them with the server ID and marking them as synced.
- **DataStore** keeps sync metadata and user settings (e.g., last sync timestamp, message retention days).

**How it works:**
- When the user submits feedback offline, the entry is stored in the local Room database with a `synced = false` flag.  
- Each record includes fields such as `feature`, `comment`, `timestamp`, and `isSynced`.  
- A background coroutine (or Worker) periodically checks for network availability.  
- Once reconnected, unsynced records are sent to the backend and marked as synchronized.  
- Tables are cleared upon logout to maintain privacy and avoid data leakage.  

### Jairo Fierro 
- **Room Database:**  
  - `VehicleLocationDao` caches vehicle and coordinate data.  
  - `PendingVehicleEntity` works as an **outbox** for pending offline operations.  
  - Keeps minimal historical data for faster startup.  
- **App-specific files:**  
  - Temporary **image storage** (`savePhotoLocally()`) before uploads.  
- **Key-Value store (planned addition):**  
  - `LocationKVStore` stores the user’s **last known location**.  
  - **Next step:** integrate **DataStore / SharedPreferences** for UI flags, last-sync timestamps, and user preferences (e.g., *auto-refresh map*).

### Flutter
#### Relational Local Database – SQLite with Drift
The app uses a local SQLite database for structured data.  It keeps an offline copy of essential information—vehicles, availability windows, pricing suggestions/history, bookings, conversations, and messages.  
- **How it works:** Screens read from the local database first to display cached data instantly.  A silent refresh then pulls updated data from the server and updates the tables.  Paging is supported; as the user scrolls, pages are loaded from local storage and subsequently refreshed.
- **Sync metadata:** The app stores “last fetch” timestamps or next page cursors to know which pages need updating.
- **Logout:** The local tables are cleared on logout to prevent data leakage between users.

#### Key–Value Storage
Key–value storage (e.g. shared preferences or secure storage) handles small items without creating tables.
- **Use cases:** Chat drafts, short‑lived caches (such as price suggestions with expiration), flags for reminders, and theme preferences.
- **Logout:** Keys are wiped on logout so data doesn’t leak across sessions.

#### Local Files (images and downloads)
Images and downloads are stored as files, not in the database.
- **How it works:** Downloaded images are cached so they aren’t fetched repeatedly.  When listing a car, the selected photo is temporarily stored on device before uploading.
- **Logout:** File caches are cleared on logout to save space and maintain privacy.

#### Preferences & Secure Storage
- **Preferences:** For non‑sensitive settings like the last-read time in each chat or theme/nigh‑mode preferences.
- **Secure Storage:** For sensitive information like the auth token.  The token is stored using the device’s keystore/keychain and is deleted on logout.

## Multi-Threading Strategies
### Kotlin
### WorkManager + CoroutineWorker (Juan Felipe Puig) 
The **Notification for Booking** feature uses **WorkManager** with a `CoroutineWorker` to apply a **Multithreading and Concurrency Strategy**.  
This ensures that notifications are sent asynchronously without freezing the main UI thread.

**How it works:**
- When a user logs in, the app schedules a `OneTimeWorkRequest` using WorkManager.  
- The Worker runs in the background (on `Dispatchers.IO`), waiting 60 minutes before execution.  
- If the user hasn’t made a booking, it creates and shows a notification.  
- The task runs even if the app is closed or the device restarts.  
- On logout or re-login, the task is canceled to prevent duplication.  

This design provides **reliable background execution**, **thread isolation**, and **performance optimization** through Kotlin coroutines.

### WorkManager + CoroutineWorker + NetworkMonitor (Marcos España)
The **Automatic Message Synchronization** feature uses **WorkManager with CoroutineWorker** combined with **NetworkMonitor** to apply a Multithreading and Concurrency Strategy.

This ensures that messages are synchronized automatically in the background when internet connectivity is available, without freezing the main UI thread.

**How it works:**
- On login, MessagesSyncScheduler starts monitoring connectivity and schedules a sync every 15 minutes.
- When the network becomes available, it triggers an immediate sync.
- The MessagesSyncWorker runs on Dispatchers.IO, performing two concurrent tasks: uploading offline messages and downloading new ones.
- WorkManager ensures the task only runs under proper conditions (network available, battery not low) and even after restarts.
- On logout, all pending sync jobs are canceled.

### Jairo Fierro

**Coroutines** with **structured concurrency**.

- **UI safety:** all UI-related operations run in `viewModelScope.launch` on the Main thread (non-blocking).  
- **I/O dispatch:** network and database tasks run inside `withContext(Dispatchers.IO)` to avoid ANRs.  
- **Parallelism:** uses `async/await` to execute concurrent jobs (e.g., current vs historical pricing) and combine results on the main thread.  
- **Background work:** `WorkManager` handles retries and scheduled tasks with defined conditions (network, battery).  
- **Lifecycle awareness:** coroutine scopes are tied to ViewModel/Fragment lifecycle to prevent leaks.  
- **Monitoring:** logs measure task durations and retry counts. 

### Flutter
Sprint 3 required at least one asynchronous or multi‑threaded strategy in the Flutter client.  Our app now uses **three** concurrency techniques, which improve performance and satisfy the rubric:

1. **Future with handler**  
   - Some functions that return a `Future` are handled using `.then()` callbacks instead of being awaited at the call site.  
   - *Example:* In the `uploadVehiclePhoto` method, the code chains the asynchronous steps—creating a multipart request, sending it, converting the stream to a response, and decoding JSON—without marking the method `async`.  Each step is in a `.then()` handler.  This demonstrates explicit control of the future pipeline while keeping the UI thread free.

2. **Future with handler + async/await**  
   - For slightly more complex flows, a `.then()` handler is combined with `async/await` inside the callback.  
   - *Example:* When creating a vehicle, the repository sends the POST request with `.then()`.  Inside the `.then()` handler, the JSON is decoded and the result is awaited if necessary (e.g. pre-warming the cache).  This hybrid pattern shows how to sequence network calls and further asynchronous work.

3. **Streams for real‑time updates**  
   - Chat messages update in real time.  `ChatRepositoryImpl` exposes a `watchThread()` method that returns a broadcast `Stream<List<MessageModel>>`.  Internally, it polls the backend at intervals and pushes the latest message list to all subscribers.  
   - `MessagesViewModel` subscribes to this stream only when the user opens a conversation, then updates the preview and unread count as messages arrive.  This continuous stream avoids manual refresh calls and meets the concurrency requirement by keeping an active listener outside the main UI thread.

4. **Isolate (compute) for heavy JSON parsing**  
   - Parsing large JSON payloads can block the UI isolate.  We moved this work off the main thread using Flutter’s `compute()` helper.  
   - *Example:* When listing vehicles, the repository calls `compute(_parseVehiclePage, res.body)` where `_parseVehiclePage` is a top‑level function that decodes the JSON and maps it to a `Paginated<Vehicle>` object.  This isolates CPU‑heavy parsing and keeps the UI responsive.  Similar parsing functions can be isolated for bookings and messages.

These techniques collectively demonstrate Futures with handlers, streams, and isolates—all satisfying the multi‑threading rubric for Flutter.

## Caching Strategies
### Kotlin
### Persistent Cache – Jetpack DataStore  (Juan Puig)
**Currency Suggestion** feature implements a **Caching Strategy** using **Jetpack DataStore**.  
This allows the app to reuse the last suggested currency instead of recalculating it each time.

### Cache-Aside with TTL (Time-To-Live) (Marcos España)
The *Top Rated Vehicles* feature implements a **Cache-Aside strategy** with dual-layer caching (in-memory + disk) to optimize performance and reduce redundant API calls.

**How it works:**

- When a user searches for top-rated vehicles, the app first checks the cache using the search parameters as the key.
- Cache Hit: If data exists and is still valid (within the 15-minute TTL), it’s returned immediately from memory or disk.
- Cache Miss: If no valid entry exists, the app fetches fresh data from the API, stores it in cache, and returns it to the user.
- Fallback: If the API request fails, the last cached version is returned (if available), ensuring continuity in degraded network conditions.
- The cache automatically expires entries after **15 minutes**, maintaining both performance and freshness of data.


**How it works:**
- When the screen loads, it first checks the cached value in DataStore.  
- If the cached data is less than 24 hours old, it’s reused immediately.  
- If expired or missing, a new suggestion is generated using detection strategies (location, SIM, locale).  
- The new suggestion and timestamp are saved back to DataStore.  

This reduces redundant computations, saves battery, and improves app responsiveness.

### Jairo Fierro

**Three-layer caching model:** **Memory → Room → Network**, with clear invalidation rules.

- **In-memory cache:** `VehicleMemoryCache` (LRU) handles frequent queries; exposes `get/put` and `getCacheStatistics()`.  
- **Persistent cache (Room):** fallback when network or memory cache is unavailable; enables instant UI rendering.  
- **Network layer:** single source of truth, fetched only when required or cache expired.  
- **Pattern:** *Cache-then-network* — shows cached data first, then refreshes in background and updates both cache + UI.  
- **Invalidation:** short TTL (2–5 min) for map data; cleans stale entries and temporary files after uploads.  
- **Optimization:** deterministic cache keys and *ETag/lastUpdated* comparison when backend supports it.  


### Flutter
The app implements several caching layers to avoid redundant requests and keep data fresh:

- **LRU cache for paginated vehicle lists:**  
  The `VehicleRepositoryImpl` maintains an LRU (least‑recently‑used) cache keyed by the page’s `skip` parameter.  When the user requests a page of vehicles (100 entries), the repository first checks the LRU cache.  If the page is cached, it is returned immediately; otherwise it fetches from the API, stores the page in the LRU, and returns it.  This reduces network calls when users navigate back and forth through pages.

- **LRU cache for vehicle details:**  
  Another LRU cache stores specific vehicle detail objects keyed by `vehicle_id`.  When a detail screen is opened, the repository checks this cache before making a network call.  The cache holds the last ~20 vehicles viewed, ensuring quick display when users revisit the same car.  New vehicles evict the least recently viewed ones.

- **Image caching and file cache:**  
  Images downloaded from the network are cached in a file cache.  This ensures that photos (e.g., car pictures) are not re-downloaded unnecessarily.  The cache is cleared on logout to free space and protect privacy.

- **Drift/SQLite database as offline cache:**  
  As described in **Local Storage**, the SQLite database acts as a durable cache for lists (vehicles, pricing, bookings, chats).  It stores pages locally and refreshes them asynchronously, offering a fast, offline-first experience.

These layers combine to form a robust caching strategy that covers lists, details, images, and local persistence.  They fulfill the requirement to implement at least one caching method and demonstrate effective use of an LRU approach alongside persistent storage.

## Ethics Video
We recorded a short reflection video on the ethical considerations of our work.  Each team member discusses the importance of privacy, data security, environmental impact, and how our features (like offline mode and efficient caching) contribute to a responsible and user‑friendly product.

[Video](https://drive.google.com/file/d/1LmLia6CfGtzBA13fHp3LNPxuCwYOg8Ei/view?usp=sharing)
