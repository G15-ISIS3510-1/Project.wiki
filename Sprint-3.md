## Features Implemented
### Kotlin
#### Sprint 2

#### Sprint 3

### Flutter
#### Sprint 2

#### Sprint 3


## Business Questions
### Kotlin

### Flutter

## Eventual Connectivity Strategies (ECn)
### Kotlin

### Flutter

## Local Storage Strategies
### Kotlin

### Flutter
#### Relational Local Database - SQLite with Drift
It used to keep a reliable offline copy of the most important information so the app feels fast and still works with poor or no internet.
**How it works in the app:**
* When you open a screen (cars, availability, prices, bookings, chats), the app may read from the local database first so the UI shows something immediately.
* In the background, the app refreshes from the server and then updates the local copy.
* Lists and conversations support paging, so we store pages locally and update them as you scroll or refresh.

**Typical data here:**
* Cars and their details, availability windows, pricing history/suggestions, bookings, conversations, and messages.
* Also small “sync notes” (like last page fetched or last update time) so we know what to refresh next.

**What happens on logout:**
* We clear these tables so the next user starts clean.

#### Key–Value Storage
To save small items by a key, without setting up full tables—think of it as labeled sticky notes you can store and read quickly.

**How it works in the app:**
* We save and read values with simple keys, e.g.,
* * draft:<userId>:<conversationId> → the text you typed but didn’t send.
* * suggest_price:<something> → a cached price suggestion with an expiration time (TTL).
* * reminders:<userId>:<window> → small reminder lists that can expire too.
* Great for drafts, tiny caches, and flags.

**Typical data here:**
* Chat drafts, short-lived caches (like price suggestions), and lightweight reminders.

**What happens on logout:**
* We wipe these keys, so drafts or cached snippets from one user don’t leak to another.

#### Local Files (images and downloads)
To handle images and file downloads without bloating the database—things like car photos or image previews.

**How it works in the app:**
* Images downloaded from the network are kept in a file cache so we don’t re-download the same photo again and again.
* If you pick a photo (e.g., to list a car), the app uses the device file path temporarily and then uploads it.

**Typical data here:**
* Cached car images, temporary files from the camera/gallery, and the local database file itself (as a file on device storage).

**What happens on logout:**
* We clear the file cache (and the in-memory image cache) so storage stays light and private.

#### Preferences & Secure Storage

**Preferences (light settings)**
To remember small user settings and timestamps—nothing sensitive.

**How it works in the app:**
* We store simple values like:
* * “Last read” markers in each conversation (time and last message seen) to show unread counts correctly.
* * Theme choices (auto/light/dark) or night-mode times, so the app looks how you left it.

**What happens on logout:**
* Preferences are cleared during a hard reset so the next session starts fresh.

**Secure Storage (Keychain/Keystore)**
To keep secrets safe, mainly the auth token.

**How it works in the app:**
* After you sign in, your token is saved in the device’s secure vault.
* API calls read this token to authenticate.
* On logout, we delete the token from secure storage.

## Multi-Threading Strategies
### Kotlin

### Flutter

## Caching Strategies
### Kotlin

### Flutter

## Ethics Video
[Video](https://drive.google.com/file/d/1tdlhrjG494MR9jOB2V7SuL7Fpx6EnHdX/view?usp=sharing)