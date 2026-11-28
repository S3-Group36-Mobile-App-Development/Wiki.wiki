# Sprint 4 Documentation

**Shortcuts for issues and kanban:**  
[Kanban Flutter Sprint 4](https://github.com/orgs/S3-Group36-Mobile-App-Development/projects/1/views/3)  
[Kanban Kotlin Sprint 4](https://github.com/orgs/S3-Group36-Mobile-App-Development/projects/3/views/3)  

---

# 2. Value Proposition 
Our value proposition promised university students an accessible, reliable and personalized tool to manage academic stress, build self-care habits and react to moments of anxiety. The implemented features deliver the core of that promise. Guided breathing gives an immediate calming mechanism, and alerts the user to their movement to encourage greater focus during the exercise. The daily check-in tracks emotional progress with streaks and recommends a flashcard based on the selected mood, which covers personalization and habit building. The flashcards give short, concrete actions without long lists of options. "Protocolos" offers psychological first aid content and lets users create their own protocols, and the attention games add a low-pressure way to release stress. The panic button stores the trusted contact in local storage and calls through the phone's dialer, so a student in crisis can reach someone even without internet. The offline-first strategy with eventual synchronization supports the "when they need it" part of the promise across the whole app.

The business questions show the value is also measurable. Type 2 questions (login, advice by mood, personalized protocols) are answered through user interaction. Type 3 and 4 questions (breathing frequency, check-in completion, usage by week and major) are answered in the dashboard. This supports the institutional side of our revenue model: universities can buy the app because it gives them anonymized trends for planning wellness campaigns. Usability testing also supports the design: 5 of 6 respondents would use the app, 5 of 6 found all functionalities relevant, and the palette scored 4.4/5. The support network and panic functionality were among the most valued features, although the sample is small and the test was done on a prototype.

Compared with the original proposal, the final implementation covers the main pillars: self-care activities, personalization, emergency access and analytics. What remains from the original proposal are the private journal, the daily reminders, the community features and the voluntary donations model, which were designed in Sprint 1 but are not part of the delivered features.

---

# 3. Micro-Optimizations
## Feature Flashcards (Kotlin)
<img width="1920" alt="Captura de pantalla (1329)" src="https://github.com/user-attachments/assets/f70805fa-1d8c-44ba-b61a-fded804629f0" />
<img width="1920" alt="Captura de pantalla (1331)" src="https://github.com/user-attachments/assets/c570c9fa-1c98-464b-b252-834815d3dde5" />

The flashcards feature shows the list of topics in a LazyColumn. This list is refreshed from the backend every time the screen is opened, and the order or contents of the topics can change between refreshes. Because it is one of the screens a student opens when looking for quick guidance, we wanted to avoid unnecessary work every time the list changes.

In the original implementation, the items were declared without a key:
<img width="665" alt="Captura de pantalla 2026-11-28 004129" src="https://github.com/user-attachments/assets/167d67ed-5e12-404b-91b1-529b0353cdb6" />

Without a key, Compose identifies each item by its position in the list. If the topics arrive in a different order, every position receives a different topic, so Compose runs the content of each item again even though the topics themselves have not changed.

Optimization

We gave each item a stable identity using the topic's id:
<img width="501" alt="Captura de pantalla 2026-11-28 011900" src="https://github.com/user-attachments/assets/e4622934-5884-46bb-b3e8-aa1d11eef119" />

With a key, Compose recognizes each item as the same one even when its position changes. It moves the existing item and skips its recomposition, since its tema parameter is unchanged.

How we measured it

We used the Layout Inspector of Android Studio with "Show recomposition counts" enabled, running the debug build on a physical Motorola edge 50. To force a reorder in a controlled way, we added a temporary debug button that reverses the displayed list. For each version we reset the counters, pressed the button once and recorded the counts of every FlashcardListItemCard. The only difference between the two runs is the key parameter. The debug button was removed afterwards.


| Version | FlashcardListItemCard recompositions | FlashcardListItemCard skips |
| :--- | :---: | :---: |
| Without key | 2 | 0 |
| With key | 0 | 2 |

Without the key, every visible item was recomposed each time the order changed. With the key, no item was recomposed and all of them were skipped, because Compose only had to reposition them.

Analysis

The change removes work that produced no visible difference: the same topic cards were being drawn again only because they moved. The cost is one lambda parameter and no extra memory or complexity. The id is already unique in our data model, which makes it a safe key. It also prevents state loss in items when the list changes, since each item keeps its identity.

To test this implementation we use a buttom like this:
| | |
|---|---|
|<img width="720" alt="2" src="https://github.com/user-attachments/assets/3e1dac6c-1562-4db3-add1-5de7ce1be61a" />|<img width="720" alt="1" src="https://github.com/user-attachments/assets/be7aaab5-06c9-4484-af1a-a3658190eb0e" />|

## Feature Home (Flutter)

For this optimization we focus on the home. The home is the first page the user sees once it already log in this page is important because it has six icons that need to be painted in orden to see them.

In the original implementation the images were loaded at their original size, this cause Flutter to keep an imageCache of this icons so the home screen missused memory.

<img width="610" height="1356" alt="WhatsApp Image 2026-11-28 at 12 35 55 AM" src="https://github.com/user-attachments/assets/ca6bd773-92a1-4c87-85dd-6f697bd2ed83" />

To measure this we used Flutter DevTools on a physical phone (Xiaomi 2406APNFAG) and used the tool "Highlight Oversized Images"

<img width="888" height="136" alt="Captura de pantalla 2026-11-27 194041" src="https://github.com/user-attachments/assets/ca6ba909-733c-478a-b7de-5e8d0909ca18" />

Once the tool is used it showed:

<img width="610" height="1356" alt="WhatsApp Image 2026-11-27 at 8 17 25 PM (1)" src="https://github.com/user-attachments/assets/d3dd523e-d081-46d7-a60b-e0c5836d4c33" />

The inverted images shown that the image was bigger than the used in the button, this affected the performance of the app as shown 

<img width="2190" height="1022" alt="Captura de pantalla 2026-11-27 200949" src="https://github.com/user-attachments/assets/41dccaac-3b6b-49c1-8ad4-b32201583ce6" />

To fix this we tell Flutter the sizze each image should be drawn at, calculated from the logical size and the device pixel ratio.

<img width="1122" height="182" alt="Captura de pantalla 2026-11-28 022816" src="https://github.com/user-attachments/assets/86114e6c-316a-458e-9bcb-58b6a5c52346" />

(At home_buttons.dart)

This way we control the size of the images, anchoLogico for width and altoLogico for height, once implemented we run the tool again and it shown:

<img width="610" height="1356" alt="WhatsApp Image 2026-11-28 at 1 04 50 AM" src="https://github.com/user-attachments/assets/eed482cc-e844-40bf-ad9a-bf2004ce828d" />

And finally:

<img width="610" height="1356" alt="WhatsApp Image 2026-11-28 at 2 47 04 AM" src="https://github.com/user-attachments/assets/449a0fc3-3d7a-42d1-aa54-d0d8b0d72681" />

The tool also tells us that the time that takes to paint the images is reduced:

<img width="1574" height="1226" alt="Captura de pantalla 2026-11-28 011832" src="https://github.com/user-attachments/assets/989e9b8d-0f81-4d7a-8791-280910a0b3fe" />

## Feature Home and Daily Check-in (Kotlin)

### 1. Home images and unused resources
The Home is the first screen after login and draws six button images. They were PNG files much larger than the size they are shown at, and Android decodes every image into a full-size bitmap in memory. Lint also reported 12 unused resources: five black-and-white copies of the images and seven template colors.

Optimization: we converted the six images to WebP at 512 px (the largest size they need) and removed the unused images and colors. The file names did not change, so the code did not change.

| Image | Before (PNG) | After (WebP) |
|---|---|---|
| panic_button | 135.5 KB | 9.2 KB |
| support_button | 142 KB | 4 KB |
| games_button | 113.6 KB | 4.1 KB |
| protocols_button | 106.5 KB | 6.4 KB |
| flashcards_button | 98 KB | 7.5 KB |
| breathing_button | 56.9 KB | 3.5 KB |

### 2. Object reuse in Check-in
Every time Check-in loaded, the repository created new SimpleDateFormat objects to compute today's date and the streak, and decoded the session token with a new JSONObject to get the user id.

Optimization: the three date formatters are created once and reused. Since SimpleDateFormat is not thread-safe, the functions that use them are @Synchronized. The user id is cached together with the token it came from, and is only decoded again if the token changes (another user or logout).

### How we measured it
Debug build on a physical phone, with the same steps before and after:
- Lint, "Unused resources".
- Memory Profiler on the Home after forcing garbage collection.
- Heap dump, filtering Bitmap (Native Size).
- Allocation tracking while entering Check-in three times with a logged-in user, filtering SimpleDateFormat and JSONObject.
- APK Analyzer on the debug APK.

| Measurement | Before | After |
|---|---|---|
| Lint unused resources | 12 | 0 |
| Memory Native / Graphics | 98.6 / 76.5 MB | 81.3 / 54.7 MB |
| Bitmap native size (heap dump) | 31.3 MB | 10.7 MB |
| SimpleDateFormat allocations (3 Check-ins) | 15 | 0 |
| JSONObject allocations (3 Check-ins) | 24 | 8 |
| APK size | 26.1 MB | 24.9 MB |
| drawable-nodpi folder | 1.3 MB | 75.6 KB |

**Before**

<img width="530" height="492" alt="Captura de pantalla 2026-11-28 023014" src="https://github.com/user-attachments/assets/cc793891-7768-45bc-ba39-bb6c5de38c79" />
<img width="1830" height="575" alt="Captura de pantalla 2026-11-28 024809" src="https://github.com/user-attachments/assets/fe9658df-cb4c-4da5-80f7-9bf0e628e3b9" />
<img width="1825" height="467" alt="Captura de pantalla 2026-11-28 024926" src="https://github.com/user-attachments/assets/1360576c-10cb-4b7c-917f-92a21610dfb6" />
<img width="1827" height="462" alt="Captura de pantalla 2026-11-28 025007" src="https://github.com/user-attachments/assets/c3c7a262-a798-43e3-b63c-eddfb55ac3fe" />
<img width="1832" height="507" alt="Captura de pantalla 2026-11-28 025510" src="https://github.com/user-attachments/assets/63431100-88ce-40c9-b6ab-b1e0b83cf03d" />
<img width="1337" height="857" alt="Captura de pantalla 2026-11-28 030233" src="https://github.com/user-attachments/assets/c3abc8be-d60d-4afb-ba69-9252eab28fb3" />
<img width="1330" height="425" alt="Captura de pantalla 2026-11-28 030345" src="https://github.com/user-attachments/assets/dc0769b7-c225-4bd4-832c-746aed8832a1" />

**After**

<img width="380" height="82" alt="Captura de pantalla 2026-11-28 031345" src="https://github.com/user-attachments/assets/ffb4ad26-91e0-459b-8d04-3e4885273bb8" />
<img width="1830" height="630" alt="Captura de pantalla 2026-11-28 031736" src="https://github.com/user-attachments/assets/9715fed9-55c7-487d-b5d5-79de6666d3d0" />
<img width="1830" height="365" alt="Captura de pantalla 2026-11-28 031943" src="https://github.com/user-attachments/assets/e2290aa6-fcb8-4874-8213-18ae8b820e84" />
<img width="1830" height="495" alt="Captura de pantalla 2026-11-28 032046" src="https://github.com/user-attachments/assets/937ab58f-28bd-42ea-b48e-9f1cb76e91e7" />
<img width="1825" height="470" alt="Captura de pantalla 2026-11-28 032233" src="https://github.com/user-attachments/assets/47b13f47-1a18-4199-ae0f-da934e85a8e2" />
<img width="1452" height="807" alt="Captura de pantalla 2026-11-28 032344" src="https://github.com/user-attachments/assets/1972a0d7-35f3-409e-a5f6-25eb9512558c" />
<img width="1157" height="370" alt="Captura de pantalla 2026-11-28 032408" src="https://github.com/user-attachments/assets/7d20eb7d-6f1b-457f-89c8-9a27a9a2e9c5" />

### Analysis
Bitmap memory dropped 66% and the image folder 94%, with no visible change on the Home. This matters most on low-end phones. In Check-in, no new formatters are created when the screen opens. The 8 remaining JSONObject come from other repositories that also read the token (Protocols, Games), which were not part of this change. The cost is a small lock on the date functions, which run only a few times per screen.

## Feature Profile (Kotlin)

**Contributor:** Alejandro Celis

In the profile screen, we show when the user joined ZenMind, for example, "November 2026". Before this change, Compose could call `joinedDate(profile.createdAt)` again when the screen recomposed. This function parses the date and creates date formatters even when the date is still the same.

Before:

```kotlin
val joined = joinedDate(profile.createdAt)
```

After:

```kotlin
val joined = remember(profile.createdAt) {
    joinedDate(profile.createdAt)
}
```

With `remember`, Compose keeps the formatted date while `createdAt` stays the same. If the date changes, the function runs again. This is a small change in `ProfileScreen.kt`; it does not change what the user sees.

**Measurement:** We did not run before-and-after profiling for this specific change because there was no device connected for the instrumented test. The unit tests and APK build passed, but we cannot give a measured speedup or percentage for this optimization.

[ProfileScreen.kt](https://github.com/S3-Group36-Mobile-App-Development/Kotlin/blob/bee4c77a7dbe9a686305b8f2986965a15244d996/app/src/main/java/com/zenmind/kotlin/features/profile/view/ProfileScreen.kt)

---

# 4. New Views
| View | Language(s) | Asignee(s) |
|---|---|---|
| Flashcard | Flutter and Kotlin | Laura Barrero and Estefanía Quijano |
| Panic Buttom | Flutter and Kotlin | Marlon Londoño and Leonardo Rueda|
| Support network | Flutter | Marlon Londoño and Estefanía Quijano|
| Protocols | Kotlin | Leonardo Rueda |
| Profile | Flutter and Kotlin | Germán Jimenez and Alejandro Celis |
| Edit Profile | Kotlin | Alejandro Celis |


# 5. Descriptions and specifications of implementation

## a. List of implemented features (Sprints 2, 3 and 4)
### Flutter
| Feature | Sprint | Description | Asignee |
|---|---|---|---|
| **Log-in and registration** with autentication | 2 | View with every option to log-in to the app as guest, register as new user or log-in with autentication for an existent user in the backend. | Marlon Londoño |
| **Guided breathing exercises** with movement sensor | 2 | Guided breathing view with animation, timer and pause, resume and finish controls. The accelerometer detects movement and restricts the session while is not still; if there is no movement, it allows the user to start. | Laura Barrero |
| **Daily check-in** | 2 | Daily survey where the user chooses how they feel and receives a recommended flashcard for that mood. It also keeps the current and longest streak of days with a check-in.| Germán Jimenez |
| **Breathing exercise catalog** and offline breathing sessions with sync | 3 | Catalog of different exercises served by the backend, available from a local copy. Completed sessions are saved locally and sent to the backend when there is connection. | Laura Barrero |
| **Favorite breathing exercise** | 3 | The user's favorite exercise is remembered, saved locally and opens first when it's desconected. | Laura Barrero |
| **Rate breathing session experience** | 3 | After the user has finished a breathing session, there is a posibility to rate his or her experience, giving us an important opinion about the actual help provided by the exercice. | Laura Barrero |
| **Protocols** | 3 | Group of different protocols that are certified and recomended profesionaly for psycological emergencies, displayed and saved locally if there is no connection. | Marlon Londoño |
| **Create personalized Protocol** and edit after created | 3 | The user is able to create a personalized protocol to adapt the different recomended steps to a step by step fully aligned with their needs and the strategies that work for them. This is saved in cache for fast and easy edit after creating it. | Marlon Londoño |
| **Games** | 3 | Game sessions with different patterns in the board to always surprise the user when playing a session. The results for every session are registerd in the backend, if the user is disconnected it will save locally and lates synchronized when connected. | Marlon Londoño |
|**Photos for the daily check in and eventual sync**| 3 |The user can take photos of the day and save them. Also, the daily check in is save locally in case the backend can not be reach| Germán Jimenez |
| **Flashcards** | 4 | Cards with helpful information about self-care, community care and good daily habbits for the users, fetched from the backend and kept in local storage. | Laura Barrero |
| **Save important flashcards** chosen by the user | 4 | The user can save locally the flashcard of his or her preference so they are always available, even when the user loses connectivity. | Laura Barrero |
| **Panic button** | 4 | A direct emergency button that stores a trusted contact in local storage and calls it through the phone's dialer, so a student in crisis can reach someone even without internet. The contact can be added, edited or removed, and the view warns when there is no connection. | Marlon Londoño |
| **Support network** | 4 | A network of trusted people and emergency hotlines. Personal support contacts are fetched from the backend and kept locally; the user can create and edit contacts, and chosen contacts are downloaded so they stay available offline. Hotlines and contacts can be called from the phone's dialer. Contacts created or edited without connection are saved as pending and synced when the internet returns.| Marlon Londoño |
| **Profile** | 4 |Shows the user's name, email, current and longest streak, institution and major. The user can edit their name, choose their institution and major, give or remove consent to share anonymous data, log out and delete their account. Edits made without internet are saved on the phone and sent when the connection returns. Guests see their local streak and an invitation to create an account. | Germán Jimenez |


### Kotlin
| Feature | Sprint | Description | Asignee |
|---|---|---|---|
| **Guided breathing exercises** with movement sensor | 2 |Guided breathing screen with timer and pause, resume and finish controls. The accelerometer detects movement and pauses the session; if there is no movement, it continues. | Estefania Quijano |
| **Breathing exercise catalog** and offline breathing sessions with sync | 3 | Catalog of different exercises served by the backend, available from a local copy. Completed sessions are saved locally and sent to the backend when there is connection. | Estefania Quijano |
| **Favorite breathing exercise** | 3 | The user's favorite exercise is remembered, saved locally and opens first. | Estefanía Quijano |
| **Support network** | 3 | The trusted contact is stored locally and the call goes through the phone's dialer. | Estefania Quijano |
| **Flashcards** | 4 | Cards with helpful information for the users, fetched from the backend and kept in cache. | Estefania Quijano |
| **Home** | 2 | Main screen with the buttons to every feature of the app. | Leonardo Rueda |
| **Daily check-in** | 2 | The user chooses how they feel once a day, sees their streak and gets a recommended flashcard. | Leonardo Rueda |
| **Offline daily check-in** with sync | 3 | Check-ins are saved in Room and sent to the backend when the connection returns. Guests keep everything on the phone. | Leonardo Rueda and Germán Jiménez |
| **Protocols** | 4 | Psychological first aid protocols from the backend, saved in Room and available offline. Opening a protocol registers a view. | Leonardo Rueda |
| **Create personalized protocol** | 4 | Users with an account create their own step-by-step protocol. Without connection it is saved as pending and synced later. | Leonardo Rueda |
| **Panic button** | 4 | One trusted contact saved only on the phone (Room). The big button opens the dialer, so it works without internet. The contact can be added, edited or removed. | Leonardo Rueda |
| **Flashcard by mood in Check-in** | 4 | Each mood maps to a backend flashcard topic. The card is kept in memory and in Room, so it shows offline. | Leonardo Rueda |
| **Profile and Edit Profile** | 4 | The user can see their name, email, institution, major and streak. They can edit their name, institution and major. The profile works offline using local data, and edits are saved as pending until they can be sent. Guests see their own local information and an option to log in. | Alejandro Celis |

## b. Business Questions for Sprint 4 (BQs)

| BQ | Type | Rationale | Asignee |
|---|---|---|---|
| How frequently is the guided breathing feature used? | Type 4 |  | Estefanía Quijano |
| Where can I find advices or recommended habits to care for my mental health? | Type 2 |  | Estefanía Quijano |
| Which information cards have the lowest usefulness ratings? | Type 3 | Ratings users give to each flashcard and aggregating them in the backend, so the team can identify which cards are least useful and improve them or eliminate them. | Estefanía Quijano |
| How many times are clicked the diferent wellness features buttons? | Type 3 | Knowing and understanding this number will give the team an idea about which bottons are being more used and which are falling behind with their purpose and therefore be able to make decisions about the placement of them in the home page or if the functionality behind them are truely contributing to the app. | Laura Barrero |
|Which majors experience the most anxiety and stress during the semester?|Type 4|The profile is where the student registers their major and gives consent to share anonymous data. The backend crosses the check-ins marked as Ansioso or Estresado with the major of each consenting student, grouped by week, and only shows groups of 5 or more students so nobody can be identified. This helps the university plan wellness campaigns for the majors and weeks with the most stress.|Germán Jiménez|
| How can I respond correctly to attend a psychological emergency? | Type 2 | It is answered inside the app by the Protocols feature: the user opens a step-by-step first aid protocol, even without internet, and can create their own. | Leonardo Rueda |
| How can I quickly contact someone for help when I'm struggling? | Type 2 | It is answered inside the app by the Panic button: one tap opens the dialer with the trusted contact saved on the phone, so it works without internet. | Leonardo Rueda |


## c. Eventual Connectivity Strategies

| Feature | Strategy | Why |
| :--- | :--- | :--- |
| **Breathing sessions (Sprint 3)** | Offline-first with Room. The session is saved locally as pending and uploaded when the connection returns. | A student may need to breathe without internet, and the usage record should not be lost. |
| **Flashcards (Sprint 4)** | Read-only. Each request tries the backend first and falls back to cache if it fails. | The cards stay available offline and refresh when the connection returns. There are no pending writes, so it is not a full sync strategy. |
|**Profile (Sprint 4, Flutter)**|Offline-first. Edits save on the phone first then are saved in the backend|A student may want to update their profile anywhere, and the change should not be lost.|
| **Protocols (Sprint 4, Kotlin)** | Offline-first. Shows Room first and refreshes from the backend. A protocol created offline is saved as pending and uploaded when the connection returns. | First aid content must be available in a crisis, and a created protocol should not be lost. |
| **Panic button (Sprint 4, Kotlin)** | Local only. The contact never leaves the phone and the call uses the dialer. | A call does not need internet, and the contact is private data of a third person. |
| **Check-in (Sprint 4, Kotlin)** | Pending check-ins are synced when the connection returns. If the server rejects one permanently, it stays on the phone and the user is told. | Avoids retrying forever and is honest with the user. |
| **Profile (Sprint 4, Kotlin)** | Offline-first. Profile edits are saved in Room first. After the session is verified and internet returns, the app sends the pending name and institution changes separately. | Users can edit their profile without losing changes when they lose internet. |


## d. Local Storage Strategies

| Strategy | Feature | Why |
| :--- | :--- | :--- |
| **Room** | Breathing sessions | Sessions survive without connection until they are synced. |
| **Room** | Panic button (Flutter) | The trusted contact must be available in a crisis without internet. |
| **SharedPreferences** | Favorite exercise | It is a single small value, so a database would be excessive. |
| **SharedPreferences** | Profile | The institutions and programs are save as small JSON documents that are deleted when the user logs out so the data does not get stored in the phone. |
| **Room** | Protocols (Kotlin) | List of protocols and pending created ones, with steps stored as JSON through a TypeConverter. |
| **Room** | Panic button (Kotlin) | A single contact row that is available without internet. |
| **Room** | Check-in recommended card (Kotlin) | The flashcard of the day is saved with the check-in, so it opens offline. |
| **Room** | Profile and pending profile changes (Kotlin) | Saves the user profile, institution list, majors and pending edits by account, even after closing the app. |
| **SharedPreferences and Android Keystore** | Profile session (Kotlin) | Keeps encrypted tokens and the current account id so the app can find the right local profile when offline. |


## e. Multi-Threading Strategies

| Strategy | Feature | Why |
| :--- | :--- | :--- |
| **Kotlin coroutines** | Breathing | Three concurrent tasks: the one that drives the interface animation, the accelerometer listener, and the one that pauses the session according to movement. None of them can block the main thread. |
|Isolates and futures| Profile | They are used do the main trhad keeps drawing the profile while its informations is being load on a list to show the personal data.|
| **Coroutines with Dispatchers.IO (async / withContext)** | Protocols and Check-in (Kotlin) | Room reads and network calls run in IO threads while the UI keeps showing loading or cached data. The UI updates on the main thread. A Mutex prevents two syncs of pending protocols at the same time. |
| **Kotlin coroutines (`viewModelScope`, `applicationScope`, `Dispatchers.IO`)** | Profile (Sprint 4, Kotlin) | The ViewModel starts tasks without freezing the screen. The Repository runs Room and network work on IO threads, and the app scope can try pending sync after the session is verified. |

## f. Caching Strategies

| Strategy | Feature | Why |
| :--- | :--- | :--- |
| **Catalog cache** | Breathing (Sprint 3) | The catalog opens without waiting for the network. |
| **Flashcards cache, network-first** | Flashcards (Sprint 4) | Each call updates from the backend and shows the cache if the update fails, so the user always sees cards. |
| **LruCache (size 5) + Room** | Protocols (Kotlin) | Recently opened protocols open instantly from memory, then from Room, without waiting for the network. |
| **LruCache + Room + network** | Check-in flashcard (Kotlin) | Two-level cache: memory first, then today's card in Room, and only then the backend. |
| **ArrayMap + Mutex + Room** | Profile (Sprint 4, Kotlin) | ArrayMap keeps departments grouped by institution in memory, so we do not read the same list from Room every time. Mutex protects the memory cache, and Room keeps the catalog after restarting the app. |

## g. Profile implementation (Sprint 4, Kotlin)

**Contributor:** Alejandro Celis

### What was added

We added a Profile screen and an Edit Profile screen in Jetpack Compose. The Profile screen shows the user's name, email, institution, major, current streak and best streak. Users can edit their name, institution and major. The guest profile uses local guest data and has a button to log in. The design follows the Flutter profile with similar cards, colors and icons.

### How the data works

`ProfileRepository` connects Retrofit and Room. The app downloads the profile from `GET /api/v1/usuarios/me` and stores a copy in Room. Later, the screen reads the local copy first, so it can open without internet. The institution catalog is also saved locally. For editing, the app uses the existing `PATCH /api/v1/usuarios/me` and `PUT /api/v1/usuarios/me/institucion` endpoints.

If the user edits the profile offline, the changes are stored in `pending_profile_changes`. The confirmed profile and pending edits are kept separately. When the connection returns, the app checks the session before sending private requests. It only removes a pending change when the server confirms it. Each record is linked to its account id, so two accounts do not use each other's profile data.

Room uses migrations 8 to 9, 9 to 10 and 10 to 11 for the profile tables and compatibility with the other Kotlin changes. These migrations add the required tables and columns without deleting existing game or check-in data.

### Code

- [ProfileRepository.kt](https://github.com/S3-Group36-Mobile-App-Development/Kotlin/blob/bee4c77a7dbe9a686305b8f2986965a15244d996/app/src/main/java/com/zenmind/kotlin/features/profile/data/ProfileRepository.kt) — local reads, ArrayMap and pending sync.
- [ProfileViewModel.kt](https://github.com/S3-Group36-Mobile-App-Development/Kotlin/blob/bee4c77a7dbe9a686305b8f2986965a15244d996/app/src/main/java/com/zenmind/kotlin/features/profile/viewmodel/ProfileViewModel.kt) — screen state, form validation and coroutines.
- [ProfileEntities.kt](https://github.com/S3-Group36-Mobile-App-Development/Kotlin/blob/bee4c77a7dbe9a686305b8f2986965a15244d996/app/src/main/java/com/zenmind/kotlin/features/profile/data/local/ProfileEntities.kt) and [ProfileDao.kt](https://github.com/S3-Group36-Mobile-App-Development/Kotlin/blob/bee4c77a7dbe9a686305b8f2986965a15244d996/app/src/main/java/com/zenmind/kotlin/features/profile/data/local/ProfileDao.kt) — local tables and queries.
- [AppDatabase.kt](https://github.com/S3-Group36-Mobile-App-Development/Kotlin/blob/bee4c77a7dbe9a686305b8f2986965a15244d996/app/src/main/java/com/zenmind/kotlin/core/database/AppDatabase.kt) — Room migrations.
- [ProfileScreen.kt](https://github.com/S3-Group36-Mobile-App-Development/Kotlin/blob/bee4c77a7dbe9a686305b8f2986965a15244d996/app/src/main/java/com/zenmind/kotlin/features/profile/view/ProfileScreen.kt) and [EditProfileScreen.kt](https://github.com/S3-Group36-Mobile-App-Development/Kotlin/blob/bee4c77a7dbe9a686305b8f2986965a15244d996/app/src/main/java/com/zenmind/kotlin/features/profile/view/EditProfileScreen.kt) — the new screens.

### Tests

The profile was tested on a real Android phone. We tested editing online and offline, restarting the app without internet, syncing after reconnection, guest mode, account separation and navigation. The Kotlin unit tests passed, and the debug APK built successfully. Instrumented tests compiled, but the latest migration tests could not run because the emulator ran out of memory. We do not report these tests as passed.
