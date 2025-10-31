## Features Implemented
### Kotlin
#### Sprint 2
- (List the Kotlin features implemented in Sprint 2 here…)

#### Sprint 3
- (List the Kotlin features implemented in Sprint 3 here…)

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

## Business Questions
### Kotlin
*(Describe your Kotlin business questions here…)*

### Flutter
- How much time remains before the user’s active booking starts, and does it meet the 1‑hour notification threshold?
- What is the average loading time of the chats page on Android and iOS, and does it meet the 3‑second goal?
- What is the average loading time of the vehicle search screen on Android and iOS, and does it meet the 2‑second goal?
- Which vehicles are top‑rated for the user’s selected dates and location? *(Implemented on the backend.)*
- What are the least‑used payment methods in the past 90 days? *(Calculated on the backend.)*

## Eventual Connectivity Strategies (ECn)
### Kotlin
*(Describe Kotlin eventual connectivity strategies here…)*

### Flutter
The app gracefully handles intermittent network connections:
- **Offline-first lists and details:** Lists of vehicles, availability windows, pricing histories, bookings, conversations and messages read from a local SQLite database first.  This provides instant feedback even when offline.  In the background, the app refreshes from the server and updates the database.
- **Background connectivity monitoring:** The app listens to network changes and, when connectivity is restored, automatically retries failed requests and re-syncs data.
- **Draft caching:** Chat drafts, reminders, and other transient data are saved in key–value storage, so if the user goes offline mid‑session nothing is lost.

## Local Storage Strategies
### Kotlin
*(Describe Kotlin local storage strategies here…)*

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
*(Document Kotlin concurrency strategies here…)*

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
*(Describe Kotlin caching strategies here…)*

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

[Video](https://drive.google.com/file/d/1tdlhrjG494MR9jOB2V7SuL7Fpx6EnHdX/view?usp=sharing)
