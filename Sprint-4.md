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

### View cars on Map - Jairo Fierro

Before
<img width="921" height="476" alt="image" src="https://github.com/user-attachments/assets/a68b837b-bfe3-4413-862a-792a9b10a54d" />

After
<img width="921" height="343" alt="image" src="https://github.com/user-attachments/assets/e822f7a2-d7a1-4667-8d1a-4544f424edeb" />

Significant improvements were observed in the profiler after the optimizations were implemented. Before optimization, memory usage peaked at 256 MB when loading the map view, while after optimization, this value was reduced to 192 MB, representing a decrease of 64 MB. This improvement is primarily due to the implementation of viewport filtering and marker grouping, which allow only the vehicles visible in the user's geographic area to be loaded instead of keeping all vehicles in memory simultaneously. Regarding the number of threads, a reduction from 132 to 126 threads was achieved, resulting from the efficient use of `withContext(Dispatchers.Default)` for CPU-intensive operations, thus avoiding the unnecessary creation of additional threads. The most noticeable change was in CPU usage before optimization; the graph showed continuous spikes with prolonged peaks throughout the interaction with the view, indicating high consumption even after the initial load due to the main thread being blocked during filtering operations. After optimization, CPU peaking is concentrated only during view opening, exhibiting a brief and controlled spike that quickly disappears, demonstrating that heavy operations are now executed in background threads without impacting UI fluidity.

Code snippet before: Renderiza todos los markers sin importar si están visibles
<img width="1046" height="252" alt="image" src="https://github.com/user-attachments/assets/617bba9d-15b9-4005-945a-f3b4320ebae3" />

Code snippet after
<img width="921" height="343" alt="image" src="https://github.com/user-attachments/assets/79524a46-4f43-451f-8dce-2024c457c3ab" />

<img width="921" height="343" alt="image" src="https://github.com/user-attachments/assets/1402d0d7-e1b8-42ce-9065-7fcb92e5404d" />

PROBLEMA: Sin límite de vehículos
<img width="921" height="343" alt="image" src="https://github.com/user-attachments/assets/bd0184ac-ad77-48d4-bdbb-bd3a0d2ae54b" />

Optimización
<img width="921" height="373" alt="image" src="https://github.com/user-attachments/assets/15a58878-1043-4448-af64-f7525279638f" />

<img width="921" height="373" alt="image" src="https://github.com/user-attachments/assets/e927e708-ddfd-42a9-845d-4ad59cc741f0" />






### View Price Analytics - Jairo Fierro
Before
<img width="921" height="288" alt="image" src="https://github.com/user-attachments/assets/6d5e5e51-e843-4828-adb5-7a830fa7d4d5" />

After 
<img width="921" height="348" alt="image" src="https://github.com/user-attachments/assets/8e88c94c-3660-465d-b193-a4f789a7a6cb" />

Problems Identified

Three main performance problems were identified on the price analysis screen. The first problem involved unnecessary recompositions. The entire component was recomposed every time the user moved the search radius slider, including static elements that didn't require updating, such as the title, buttons, and initial states. This resulted in approximately 50 to 70 recompositions when adjusting the slider from 1km to 20km, when in reality only one component needed updating, generating unnecessary rendering and additional memory consumption. The second problem identified was duplicate calculations to display the price range (minimum and maximum). The vehicle list was iterated over twice consecutively, once with minOf and once with maxOf, and these calculations were repeated with each recomposition of the results component without any memory allocation.

Implemented Solutions

To address these issues, five specific optimizations were implemented. Optimization 1 involved wrapping all filtering and distance calculation logic within `withContext(Dispatchers.Default)`, moving CPU-intensive work off the main thread. Haversine distance calculations now run in an optimized thread pool, while the main thread only receives the final result. This maintains a fully responsive UI during analysis, reduces main thread blocking, and achieves a frame rendering time of less than 16ms. Optimization 2 separated components into independent `@Composable` functions with limited scope, allowing only the parts affected by state changes to be recomposed. This reduces unnecessary recompositions, as only `RadiusControl` is recomposed when the slider is moved, while the rest of the components remain stable. Optimization 3 disabled the "Analyze" button during the loading state to prevent multiple simultaneous requests, avoiding race conditions and multiple API calls, while providing better visual feedback to the user. Finally, Optimization 4 created the reusable ResultRow component to eliminate duplicate code, resulting in cleaner, more maintainable code.

Optimization 1

<img width="921" height="558" alt="image" src="https://github.com/user-attachments/assets/bc77f5ed-fb4b-4177-b29b-290d0617d575" />

Optimization 2:
<img width="921" height="257" alt="image" src="https://github.com/user-attachments/assets/33a853d6-6f6c-489d-8a09-e027228d0ff8" />

Optimization 3:
<img width="921" height="713" alt="image" src="https://github.com/user-attachments/assets/5cc81f59-6f9a-49a8-a37d-a311471d798d" />

Optimization 4:
<img width="921" height="512" alt="image" src="https://github.com/user-attachments/assets/cfb4bc9d-7a4f-44ef-b250-4a0d231d3d11" />


### Feedback Form View before - Juan Felipe Puig
<img width="1280" height="740" alt="image" src="https://github.com/user-attachments/assets/7047d07a-9e51-4ea8-8e53-a22716d80d74" />
<img width="1280" height="352" alt="image" src="https://github.com/user-attachments/assets/f6a0eb1b-fa2a-4eb4-a693-429135408a55" />
<img width="1280" height="351" alt="image" src="https://github.com/user-attachments/assets/c67f88a8-8605-4c6f-bdfc-43bcc83cf41b" />

### Feedback Form View after - Juan Felipe Puig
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


#### Currency View before - Juan Felipe Puig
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


### MessagesFragment - Marcos España

#### Messages view before
![WhatsApp Image 2025-11-28 at 10 03 51](https://github.com/user-attachments/assets/38eda660-dd34-45b4-a2df-0483f97e88d3)

#### Messages view after

![WhatsApp Image 2025-11-28 at 12 06 34](https://github.com/user-attachments/assets/61333ec0-d5f3-4cfa-bdc0-c203523ea889)


#### ViewHolder Pattern Migration (RecyclerView Refactor)
- Replaced legacy list rendering with a RecyclerView-powered ViewHolder architecture.  
- Reduces repeated view inflation and minimizes layout passes.  
- Improves scroll smoothness and lowers memory pressure by recycling UI components efficiently.

![Imagen de WhatsApp 2025-11-28 a las 19 52 15_ed1c4154](https://github.com/user-attachments/assets/6a342140-7fe2-4546-a540-7d76af81e1a8)

#### DiffUtil for Incremental UI Updates
- Integrated `DiffUtil.Callback` to compute minimal differences between old and new message lists.  
- Avoids full list refreshes, performing only granular updates (insert, remove, move, change).  
- Significantly improves rendering speed when new messages arrive or filters change.

![Imagen de WhatsApp 2025-11-28 a las 19 52 35_7be7568e](https://github.com/user-attachments/assets/3554cf71-d6e5-47ed-b775-020462b021a7)

#### Debounced Message Search
- Implemented input debounce to delay search queries until the user stops typing (e.g., 300–400 ms).  
- Prevents excessive recomputation and improves responsiveness during fast text input.  
- Results in smoother search interactions and reduced CPU usage.


![Imagen de WhatsApp 2025-11-28 a las 19 52 47_48f1d8d2](https://github.com/user-attachments/assets/7a948ae3-f3fb-4a55-8321-6dd25e7b71ea)

![Imagen de WhatsApp 2025-11-28 a las 19 52 58_609b29c2](https://github.com/user-attachments/assets/d74c820d-2635-45ee-8710-dc1bbf00b409)



### TopRatedVehiclesScreen - Marcos España

#### TopRatedVehiclesScreen view before
![WhatsApp Image 2025-11-28 at 10 06 00](https://github.com/user-attachments/assets/5f83eceb-06e6-43f4-b8ab-ad063ea6fb8f)

#### TopRatedVehiclesScreen view after

![WhatsApp Image 2025-11-28 at 12 07 15](https://github.com/user-attachments/assets/a427dff1-4336-44c7-9b86-55b65b7742f0)

#### Memoization of Filters and Formatters
- Cached filter computations and text formatters to avoid repeated recalculation on each recomposition.  
- Reduces overhead during user interactions (sorting, filtering, scrolling).  
- Ensures predictable performance even with large data sets.

![Imagen de WhatsApp 2025-11-28 a las 19 49 57_c82bce9b](https://github.com/user-attachments/assets/d68f0641-1b3a-49bd-a587-9cfce767e9c3)


#### Optimized Lazy Loading of Vehicle Cards
- Used `LazyColumn` with item-level composition isolation to minimize recomposition cost.  
- Ensures that only visible cards are composed while off-screen elements remain lightweight.  
- Improves memory efficiency and keeps scrolling fluid on mid-range devices.

![Imagen de WhatsApp 2025-11-28 a las 19 50 08_1971c5af](https://github.com/user-attachments/assets/2ce91ebb-852f-43d8-9f0a-bbce2fd32a50)


#### Memoized Formatting & Aggregation Logic
- Stored results of expensive formatting operations (ratings, prices, summaries) using `remember` or custom caches.  
- Avoids repeated heavy processing when the UI recomposes or data is partially updated.  
- Leads to consistently fast render times and smoother user experience.

![Imagen de WhatsApp 2025-11-28 a las 19 50 38_748ca334](https://github.com/user-attachments/assets/8a87f322-43af-4033-9197-c35f7bf2be2f)

### Flutter

Profilling document:
[Images](https://docs.google.com/document/d/1VmSzab6BDxflAKhlDPEX01kh4TR12U2M/edit?usp=sharing&ouid=103237350227392076446&rtpof=true&sd=true)

Optimized Views:

1. VisitedPlacesView
- Replacemente of consumer for watch and select for reducing renders
- Removal of static widgets for reducing the number of rebuilds
- Calculations were moved to viewmodel
- Reduced visual overhead for graphical components

Before:

<img width="975" height="36" alt="image" src="https://github.com/user-attachments/assets/81cbfbd0-b689-4900-b976-fedfe9dcb60b" />
<img width="975" height="144" alt="image" src="https://github.com/user-attachments/assets/5967636d-4ce5-4860-b25f-6b7d5b760db4" />
<img width="975" height="151" alt="image" src="https://github.com/user-attachments/assets/dac2ec4d-2153-4c46-b7e8-5179ef8502f4" />
<img width="975" height="96" alt="image" src="https://github.com/user-attachments/assets/2351624f-c4aa-4255-b392-4a9a5d24cd9e" />
<img width="975" height="122" alt="image" src="https://github.com/user-attachments/assets/ea08371e-e25d-4532-b90a-05959a368ada" />
<img width="975" height="554" alt="image" src="https://github.com/user-attachments/assets/55c17744-8fd9-48ee-83b0-86b221519474" />
<img width="975" height="301" alt="image" src="https://github.com/user-attachments/assets/95e07f1f-db20-476f-bc12-1a87afe175fe" />

After:
<img width="1238" height="395" alt="image" src="https://github.com/user-attachments/assets/90b34a9e-0163-4e45-89cd-a86838d69e49" />
<img width="2475" height="415" alt="image" src="https://github.com/user-attachments/assets/c854c8a2-55dd-4c52-87ae-c90914b19122" />

2. BookingRemindersView
- Assignation of heavy calculations to the viewmodel
- Independent comnponents for separating rebuilds from the rest of the app
- Removal of repeated data types inside the view
- Reduced painting cost by using simplied designs

Before:
<img width="975" height="34" alt="image" src="https://github.com/user-attachments/assets/561a5f9c-1416-4f9a-9a9f-09cd25090ce0" />
<img width="975" height="148" alt="image" src="https://github.com/user-attachments/assets/e28f088e-a79e-4edb-92b0-ff7ca8c78dc1" />
<img width="975" height="146" alt="image" src="https://github.com/user-attachments/assets/7c1ce725-fce4-4afc-9464-8a8f59362d49" />
<img width="975" height="100" alt="image" src="https://github.com/user-attachments/assets/f33dc2bd-9f56-4ff7-aadf-7aa6178fc68d" />
<img width="975" height="115" alt="image" src="https://github.com/user-attachments/assets/c0ba17da-2178-474a-81ab-7ef32ff0b860" />
<img width="975" height="181" alt="image" src="https://github.com/user-attachments/assets/bf959923-5cde-4a3d-8c18-602a7ffd7853" />

After:
<img width="1235" height="380" alt="image" src="https://github.com/user-attachments/assets/eaa067f8-6cab-4f89-9364-cb770e8efe6d" />
<img width="1471" height="341" alt="image" src="https://github.com/user-attachments/assets/11ab46a5-112d-42f9-b9bf-9c248db2781a" />


3. Vehicles View 
- Removal of cobntext watch for a context read
- Removal of unecesarry reconstructions
- Avoid the use of simultaneous calls to the endpoint
- Reduced widgets constructions
- Simplification of viewmodel work

Before:
<img width="975" height="32" alt="image" src="https://github.com/user-attachments/assets/5f818af9-613d-42cd-a3f6-a73502b2d1dd" />
<img width="975" height="143" alt="image" src="https://github.com/user-attachments/assets/d990174d-da35-4c20-a755-cbf85d39455b" />
<img width="975" height="145" alt="image" src="https://github.com/user-attachments/assets/ca4bed79-557b-4a6a-9c7d-31857a4f66e1" />
<img width="975" height="94" alt="image" src="https://github.com/user-attachments/assets/3a7d7d5e-2ee0-4b32-93aa-286e6f50ef53" />
<img width="975" height="169" alt="image" src="https://github.com/user-attachments/assets/b94121f0-a688-4b96-8ce5-29eeaa4e8704" />
<img width="975" height="537" alt="image" src="https://github.com/user-attachments/assets/99af8a4f-1635-4d5e-bccf-6afb7bf7418f" />


After:
<img width="1234" height="66" alt="image" src="https://github.com/user-attachments/assets/5120198e-5510-4a83-8115-2fa2bd974815" />
<img width="2476" height="445" alt="image" src="https://github.com/user-attachments/assets/79727951-f53a-4d68-9c8a-81d70041450c" />


## New Features
### Kotlin
* Insurance selector and recomendation

* Aggregated Batch Ratings: enables analysis of multiple vehicles at once by fetching ratings in parallel batches (50 IDs per chunk), computing a weighted average, aggregating the 1–5 star distribution, and displaying three sections: an overall summary card, a star-distribution bar chart, and per-vehicle statistics. All processing is handled in the ViewModel, and the UI updates automatically once the data is ready. - Marcos España

* Owner Availability Manager is a comprehensive system that allows vehicle owners to manage the availability calendar of their vehicles. Owners can block dates when their vehicles are unavailable (maintenance, personal use, etc.) or mark them as available for rental, providing real-time control over their fleet's booking calendar. Jairo Fierro




### Flutter
* Add Credit Cards
* Time Analytics
* Referral Program With Copy Code
* Referral Program With Share Code Via WhatsApp
* Price Analytics
* Fees & Taxes Analytics
* Rate Us Form
* Contact Form


## New Views
### Kotlin
#### Insurance View
<img width="463" height="720" alt="image" src="https://github.com/user-attachments/assets/edceb93c-35be-4a4d-8a64-2776c08fccfa" />

### Agregated Batch ratings - Marcos España

<img width="463" height="720" alt="Screenshot 2025-11-27 at 9 42 24 PM" src="https://github.com/user-attachments/assets/d11fad62-dee6-4f9a-a11e-152c2921356b" />

### Manage Vehicle Availability - Jairo Fierro
<img width="468" height="720" alt="image" src="https://github.com/user-attachments/assets/65d10062-3aa0-4f32-b4d2-b819a91c27a3" />

<img width="468" height="720" alt="image" src="https://github.com/user-attachments/assets/0eac329f-ec31-4bce-b83f-3ca3db6c185b" />

### Flutter
#### About Us View
<img width="468" height="720" alt="About Us View" src="https://github.com/user-attachments/assets/841c0538-3ee2-42ad-bd5e-b80a5ac39217" />

#### Payments View
<img width="460" height="729" alt="Payment View" src="https://github.com/user-attachments/assets/8a512b29-3a20-4108-a6bb-9a35851c2d02" />

#### Fees and Taxes View
<img width="463" height="719" alt="BQ View 1" src="https://github.com/user-attachments/assets/d47daea8-86ab-462a-b921-4e51c3a791d0" />

#### Recent Price Updates View
<img width="458" height="723" alt="image" src="https://github.com/user-attachments/assets/29e536ad-1632-48b4-bacf-6bd7100069f1" />

#### Help & Support View
<img width="450" height="728" alt="image" src="https://github.com/user-attachments/assets/c75a11ad-de88-4ab4-b340-e1222b1d559c" />


#### Contact Us View
<img width="467" height="726" alt="image" src="https://github.com/user-attachments/assets/21d473de-2541-41b9-b139-13aae4142362" />
<img width="456" height="727" alt="image" src="https://github.com/user-attachments/assets/b9893ec4-72e9-480c-b88c-7b69c3158f44" />
<img width="452" height="728" alt="image" src="https://github.com/user-attachments/assets/292594ba-3fd1-49a2-b68f-d9a888981ad7" />


#### Referral Program View
<img width="454" height="722" alt="image" src="https://github.com/user-attachments/assets/76667631-df89-416d-9795-49c179028765" />
<img width="398" height="138" alt="image" src="https://github.com/user-attachments/assets/2019087e-7d38-4580-a87d-6cba18985394" />

Copied Code: "QOVO-676906"

#### Rate Us View
<img width="451" height="731" alt="image" src="https://github.com/user-attachments/assets/d8fb13d0-62b2-496b-a6b8-cf104c87cc6c" />
<img width="465" height="736" alt="image" src="https://github.com/user-attachments/assets/9516b240-9ec6-4581-b010-abbc7495da19" />


## BQ
### Kotlin

* How many times does the user passes page from one to another while looking up for vehicles? - Type 3 - Jairo Fierro

<img width="463" height="720" alt="image" src="https://github.com/user-attachments/assets/6d38af93-56df-4d5c-8fb1-3eff8f1423c3" />


* What is the average daily cost of all active insurance plans? - Type 4 - Juan F Puig
<img width="463" height="720" alt="image" src="https://github.com/user-attachments/assets/edceb93c-35be-4a4d-8a64-2776c08fccfa" />

* How long does the user spend on the chat section before switching to another section inside the app? - Type 2 - Marcos España

<img width="463" height="720" alt="Screenshot 2025-11-27 at 9 44 54 PM" src="https://github.com/user-attachments/assets/fe5b2f6b-ebb1-4992-a3dd-3ed7d60b561e" />


### Flutter
* What is the average daily price for vehicles who have had their price updated in the previous week? - Type 2 - Juan Pablo Baron
<img width="458" height="723" alt="image" src="https://github.com/user-attachments/assets/29e536ad-1632-48b4-bacf-6bd7100069f1" />

This view helps us to see the average daily price of cars in the time span of 1 week.

* What is the average amount of money collected from fees and taxes across all bookings? - Type 4 - Juan Camilo Lopez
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
* Insurance selector and recomendation
* Aggregated Batch Ratings
* Owner Availability Manager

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
- Add Credit Cards
- Time Analytics
- Referral Program With Copy Code
- Referral Program With Share Code Via WhatsApp
- Price Analytics
- Fees & Taxes Analytics
- Rate Us Form
- Contact Form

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
###### How many times does the user passes page from one to another while looking up for vehicles? 
- Type 3 
- Jairo Fierro
- Description: This view allows the user to check how many times does he swap pages while looking for renting a car.

###### What is the average daily cost of all active insurance plans? 
- Type 4 
- Juan F Puig
- Description: This view allows the user to check on the average daily cost of all insurance plans

###### How long does the user spend on the chat section before switching to another section inside the app? 
- Type 2 
- Marcos España
- Description: This view allows the user to check how much time does he spend on the chat page before swapping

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
###### What is the average daily price for vehicles who have had their price updated in the previous week? 
- Type 2
- Juan Pablo Baron
- Description: This view helps us to see the average daily price of cars in the time span of 1 week

###### What is the average amount of money collected from fees and taxes across all bookings?
- Type 4
- Juan Camilo Lopez
- Description: This view lets you see the the average fees and taxes collected across all bookings.

###### How is the user spending time inside the app, and how does this time can help to decide about the ad placement decisions? 
- Type * 
- Juan E Diaz
- Description: With this view the user can have a record of the time he has spend on Qovo and focusing on the most and least viewed screens. With this it is possible to identify the screens the users are consuming more and decide where to put ads.

### Eventual Connectivity Strategies (Ecn)
#### Kotlin
<img width="1055" height="696" alt="image" src="https://github.com/user-attachments/assets/f9467a3c-ce52-46ab-bba3-02debcaa7ea3" />

<img width="963" height="656" alt="image" src="https://github.com/user-attachments/assets/6252203f-f8ec-4c96-88c7-56fa456ac9d9" />

<img width="977" height="656" alt="image" src="https://github.com/user-attachments/assets/b1296324-09c5-4324-a594-3a25cd874b12" />

<img width="1046" height="699" alt="image" src="https://github.com/user-attachments/assets/0233ba3c-d9d0-4202-8392-f7b39171de49" />

<img width="766" height="699" alt="image" src="https://github.com/user-attachments/assets/752db34a-e0c1-422a-bcf7-43a759ca03b3" />

#### Flutter
The main strategy used is the Cache (Permanent) on Network response. This is because it was important to access the data from the external DB and as soon as the system responds store it on the Device Cache so in case it is disconnected the data can still be load locally. Also, we decided to implement an advice message for the user to know the data is not real time, it is instead the Cached data obtained from the previous call of the endpoints. This was considered as the main strategy because we realized that the data that needs to be loaded should be all the data that comes from the GET services, because post services are hard to store all the data. So the focus was to implement the Cache strategy for the get data, but with an advice of the version.

<img width="621" height="591" alt="image" src="https://github.com/user-attachments/assets/27e0db2f-6bb4-4e55-90f4-d8cd724f7aa7" />

<img width="619" height="591" alt="image" src="https://github.com/user-attachments/assets/4446dc57-7a77-445e-8585-535992361161" />

<img width="636" height="597" alt="image" src="https://github.com/user-attachments/assets/239aa731-69a2-4b2c-98f9-232973129796" />


### Local Storage Strategies
#### Kotlin
##### Relational Local Database – Room
The app uses **Room**, an abstraction layer over SQLite, as the main local persistence solution for structured data.  
In the **Feedback Form**, this implementation supports the **Eventual Connectivity Strategy**, ensuring that user feedback can still be submitted when the device is offline.

##### Room Database (SQLite) + DataStore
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

##### Room Database 
- **Room Database:**  
  - `VehicleLocationDao` caches vehicle and coordinate data.  
  - `PendingVehicleEntity` works as an **outbox** for pending offline operations.  
  - Keeps minimal historical data for faster startup.  
- **App-specific files:**  
  - Temporary **image storage** (`savePhotoLocally()`) before uploads.  
- **Key-Value store (planned addition):**  
  - `LocationKVStore` stores the user’s **last known location**.  
  - **Next step:** integrate **DataStore / SharedPreferences** for UI flags, last-sync timestamps, and user preferences (e.g., *auto-refresh map*).

#### Flutter
##### Relational Local Database – SQLite with Drift
The app uses a local SQLite database for structured data.  It keeps an offline copy of essential information—vehicles, availability windows, pricing suggestions/history, bookings, conversations, and messages.  
- **How it works:** Screens read from the local database first to display cached data instantly.  A silent refresh then pulls updated data from the server and updates the tables.  Paging is supported; as the user scrolls, pages are loaded from local storage and subsequently refreshed.
- **Sync metadata:** The app stores “last fetch” timestamps or next page cursors to know which pages need updating.
- **Logout:** The local tables are cleared on logout to prevent data leakage between users.

##### Key–Value Storage
Key–value storage (e.g. shared preferences or secure storage) handles small items without creating tables.
- **Use cases:** Chat drafts, short‑lived caches (such as price suggestions with expiration), flags for reminders, and theme preferences.
- **Logout:** Keys are wiped on logout so data doesn’t leak across sessions.

##### Local Files (images and downloads)
Images and downloads are stored as files, not in the database.
- **How it works:** Downloaded images are cached so they aren’t fetched repeatedly.  When listing a car, the selected photo is temporarily stored on device before uploading.
- **Logout:** File caches are cleared on logout to save space and maintain privacy.

##### Preferences & Secure Storage
- **Preferences:** For non‑sensitive settings like the last-read time in each chat or theme/nigh‑mode preferences.
- **Secure Storage:** For sensitive information like the auth token.  The token is stored using the device’s keystore/keychain and is deleted on logout.

### Multi-threading Strategies
#### Kotlin
##### WorkManager + CoroutineWorker
The **Notification for Booking** feature uses **WorkManager** with a `CoroutineWorker` to apply a **Multithreading and Concurrency Strategy**.  
This ensures that notifications are sent asynchronously without freezing the main UI thread.

**How it works:**
- When a user logs in, the app schedules a `OneTimeWorkRequest` using WorkManager.  
- The Worker runs in the background (on `Dispatchers.IO`), waiting 60 minutes before execution.  
- If the user hasn’t made a booking, it creates and shows a notification.  
- The task runs even if the app is closed or the device restarts.  
- On logout or re-login, the task is canceled to prevent duplication.  

This design provides **reliable background execution**, **thread isolation**, and **performance optimization** through Kotlin coroutines.

##### WorkManager + CoroutineWorker + NetworkMonitor
The **Automatic Message Synchronization** feature uses **WorkManager with CoroutineWorker** combined with **NetworkMonitor** to apply a Multithreading and Concurrency Strategy.

This ensures that messages are synchronized automatically in the background when internet connectivity is available, without freezing the main UI thread.

**How it works:**
- On login, MessagesSyncScheduler starts monitoring connectivity and schedules a sync every 15 minutes.
- When the network becomes available, it triggers an immediate sync.
- The MessagesSyncWorker runs on Dispatchers.IO, performing two concurrent tasks: uploading offline messages and downloading new ones.
- WorkManager ensures the task only runs under proper conditions (network available, battery not low) and even after restarts.
- On logout, all pending sync jobs are canceled.

##### **Coroutines** with **structured concurrency**.
- **UI safety:** all UI-related operations run in `viewModelScope.launch` on the Main thread (non-blocking).  
- **I/O dispatch:** network and database tasks run inside `withContext(Dispatchers.IO)` to avoid ANRs.  
- **Parallelism:** uses `async/await` to execute concurrent jobs (e.g., current vs historical pricing) and combine results on the main thread.  
- **Background work:** `WorkManager` handles retries and scheduled tasks with defined conditions (network, battery).  
- **Lifecycle awareness:** coroutine scopes are tied to ViewModel/Fragment lifecycle to prevent leaks.  
- **Monitoring:** logs measure task durations and retry counts. 

#### Flutter
##### **Future with handler**  
   - Some functions that return a `Future` are handled using `.then()` callbacks instead of being awaited at the call site.  
   - *Example:* In the `uploadVehiclePhoto` method, the code chains the asynchronous steps—creating a multipart request, sending it, converting the stream to a response, and decoding JSON—without marking the method `async`.  Each step is in a `.then()` handler.  This demonstrates explicit control of the future pipeline while keeping the UI thread free.

##### **Future with handler + async/await**  
   - For slightly more complex flows, a `.then()` handler is combined with `async/await` inside the callback.  
   - *Example:* When creating a vehicle, the repository sends the POST request with `.then()`.  Inside the `.then()` handler, the JSON is decoded and the result is awaited if necessary (e.g. pre-warming the cache).  This hybrid pattern shows how to sequence network calls and further asynchronous work.

##### **Streams for real‑time updates**  
   - Chat messages update in real time.  `ChatRepositoryImpl` exposes a `watchThread()` method that returns a broadcast `Stream<List<MessageModel>>`.  Internally, it polls the backend at intervals and pushes the latest message list to all subscribers.  
   - `MessagesViewModel` subscribes to this stream only when the user opens a conversation, then updates the preview and unread count as messages arrive.  This continuous stream avoids manual refresh calls and meets the concurrency requirement by keeping an active listener outside the main UI thread.

##### **Isolate (compute) for heavy JSON parsing**  
   - Parsing large JSON payloads can block the UI isolate.  We moved this work off the main thread using Flutter’s `compute()` helper.  
   - *Example:* When listing vehicles, the repository calls `compute(_parseVehiclePage, res.body)` where `_parseVehiclePage` is a top‑level function that decodes the JSON and maps it to a `Paginated<Vehicle>` object.  This isolates CPU‑heavy parsing and keeps the UI responsive.  Similar parsing functions can be isolated for bookings and messages.

### Caching Strategies
#### Kotlin
##### Persistent Cache – Jetpack DataStore
**Currency Suggestion** feature implements a **Caching Strategy** using **Jetpack DataStore**.  
This allows the app to reuse the last suggested currency instead of recalculating it each time.

##### Cache-Aside with TTL (Time-To-Live)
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

##### **Three-layer caching model:** **Memory → Room → Network**.
- **In-memory cache:** `VehicleMemoryCache` (LRU) handles frequent queries; exposes `get/put` and `getCacheStatistics()`.  
- **Persistent cache (Room):** fallback when network or memory cache is unavailable; enables instant UI rendering.  
- **Network layer:** single source of truth, fetched only when required or cache expired.  
- **Pattern:** *Cache-then-network* — shows cached data first, then refreshes in background and updates both cache + UI.  
- **Invalidation:** short TTL (2–5 min) for map data; cleans stale entries and temporary files after uploads.  
- **Optimization:** deterministic cache keys and *ETag/lastUpdated* comparison when backend supports it.

#### Flutter
##### **LRU cache for paginated vehicle lists:**  
  The `VehicleRepositoryImpl` maintains an LRU (least‑recently‑used) cache keyed by the page’s `skip` parameter.  When the user requests a page of vehicles (100 entries), the repository first checks the LRU cache.  If the page is cached, it is returned immediately; otherwise it fetches from the API, stores the page in the LRU, and returns it.  This reduces network calls when users navigate back and forth through pages.

##### **LRU cache for vehicle details:**  
  Another LRU cache stores specific vehicle detail objects keyed by `vehicle_id`.  When a detail screen is opened, the repository checks this cache before making a network call.  The cache holds the last ~20 vehicles viewed, ensuring quick display when users revisit the same car.  New vehicles evict the least recently viewed ones.

##### **Image caching and file cache:**  
  Images downloaded from the network are cached in a file cache.  This ensures that photos (e.g., car pictures) are not re-downloaded unnecessarily.  The cache is cleared on logout to free space and protect privacy.

##### **Drift/SQLite database as offline cache:**  
  As described in **Local Storage**, the SQLite database acts as a durable cache for lists (vehicles, pricing, bookings, chats).  It stores pages locally and refreshes them asynchronously, offering a fast, offline-first experience.

## APK
### Kotlin
[Invitation](https://appdistribution.firebase.dev/i/8ca7450c126eeb6a)

[Download](https://drive.google.com/file/d/1YpsaLyukZdHtEDRm00OmelhkmkFt-vfX/view?usp=sharing)

### Flutter
[Invitation](https://appdistribution.firebase.dev/i/91b147eb3dabfeae)

[Download](https://drive.google.com/file/d/1rz6kXwoNLikZm47GNNwbcDMGU7e8uVSN/view?usp=sharing)

<img width="2489" height="1268" alt="image" src="https://github.com/user-attachments/assets/f0d81fb6-2616-47d1-b3d9-d9be6c523693" />

## Ethics Video

[Video](https://drive.google.com/file/d/1YiEaAflH7OBgHZWxKt8106vtHzSCrfPz/view?usp=sharing)
