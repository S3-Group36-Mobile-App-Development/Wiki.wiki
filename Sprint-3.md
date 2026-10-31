**Shortcuts for issues and kanban:**  
[Kanban Flutter Sprint 3](https://github.com/orgs/S3-Group36-Mobile-App-Development/projects/1/views/2)  
[Kanban Kotlin Sprint 3](https://github.com/orgs/S3-Group36-Mobile-App-Development/projects/3/views/2)  

# Eventual Connectivity strategy
Across ZenMind we adopted a single, consistent connectivity strategy: **offline-first with eventual synchronization**. We made this choice because mental health support is often needed regardless of whether there is a network connection or not, so we treat the network as optional rather than guaranteed and let the local device be the source of truth the user interacts with, more importantly when facing difficult situations. In practice, every user action is served and persisted locally first through SQLite, so the app always responds instantly and nothing is lost when the signal drops; user-generated data such as game sessions and protocols is written immediately and tagged as pending, and remote content like the breathing catalog is read from a local copy whenever the network is unavailable. Synchronization then happens eventually in the background: a shared connectivity service exposes a reactive stream that every ViewModel listens to, so the moment the device comes back online the app automatically pushes pending data to the backend, marks it synced, and refreshes its local cache, without the user having to retry anything. To make that sync reliable over unstable mobile networks, we only treat the server as consistent after a confirmed response and use a bounded retry with exponential backoff on transient failures, which keeps the device and the server eventually consistent while the UI stays fully usable offline.  

## Eventual connectivity scenarios

| ID | Title | Event Description | System Response | Possible Antipatterns | Caching and Retrieving Strategy | Stored Data Type |
|---|---|---|---|---|---|---|
| 1 | Complete a breathing session offline | The user finishes a full breathing exercise while the device has no internet connection (Wi-Fi or mobile). | The session is written to the local Room database first and marked as pending (synced = 0). The exercise finishes normally and the user is not blocked. A sync task is queued to run later. | Anti-pattern: data loss on network failure. Avoided by writing locally before any network call, so the usage record is never lost. | Write-local-first. The completed session is stored in Room immediately; the upload is deferred to a background worker with a network constraint. | A breathing session record: local id, ejercicioId, completedAt (timestamp), synced flag. |
| 2 | Connection comes back when finishing a breathing exercice | After one or more sessions were saved offline, the device regains connectivity. | WorkManager detects the network and runs the sync worker automatically, with no action from the user and even if they left the breathing screen. Each pending session is sent (create + complete) and then marked synced = 1. The exercise's global usage count is updated in the backend. | Anti-pattern: redirection/sync without connectivity check. Avoided by a NetworkType.CONNECTED constraint so the worker only runs when there is a real connection. | Deferred sync with retrieval of pending rows: the worker queries all rows where synced = 0, uploads them, and updates their state on success. | Same breathing session records read from Room (the pending ones) and sent to the backend. |
| 3 | Upload of data from breathing fails or is interrupted | The worker is running but the backend call fails (server error) or the connection drops mid-sync. | The failed record is kept as pending (it is only marked synced = 1 when both backend calls succeed). The worker returns retry(), so WorkManager retries later with exponential backoff. No session is duplicated locally and nothing is lost. | Anti-pattern: marking data as synced before confirmation. Avoided by marking synced only after a successful response. | Retry with backoff. Pending rows remain in Room until confirmed; unique work (KEEP) prevents queuing duplicate sync tasks for the same data. | Pending breathing session records remaining in Room until successfully uploaded. |

### Check-in (Kotlin) — Leonardo Rueda

| Scenario description | How the app behaves | Diagram |
|---|---|---|
| The user opens Check-in without internet | A banner at the top tells the user there is no connection, and they can close it. The screen still works: the user can choose how they feel and save it, or see the check-in they already did today. | [Screenshot](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin1.jpeg?raw=true) |
| The user saves a check-in without internet | The check-in is saved on the phone, so nothing is lost. A message tells the user it will be sent when the internet comes back, and the screen shows it is pending. | [Screenshot 1](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin3.jpeg?raw=true) · [Screenshot 2](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin4.jpeg?raw=true) |
| The internet comes back | The user does not have to do anything: the check-in is sent automatically, even if they are in another screen. A message confirms it was sent. | [GIF](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin5.gif) |
| Guest user | The guest can still do their check-in. It is saved only on their phone, and they can see their streak. | [Screenshot 1](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin8.jpeg?raw=true) · [Screenshot 2](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin6.jpeg?raw=true) |

### Games (Kotlin) — Alejandro Celis

| ID | Title | Event Description | System Response | Possible Antipatterns | Caching and Retrieving Strategy | Stored Data Type |
|---|---|---|---|---|---|---|
| 4 | Playing without internet | The user plays and finishes a game without internet. | The game works normally. When the user finishes, the result is saved in the local Room database and stays pending. | Losing game results when there is no internet. We avoid this by saving locally first. | Offline-first. The game result is saved on the phone before trying to send it. | Game ID, time, errors, correct taps, date and sync status. |
| 5 | Internet comes back | The user has games saved offline and the internet comes back. | The app tries to send the pending games to the backend automatically. When the server confirms, they are marked as synchronized. | Sending the same game more than once. We avoid this by using the same UUID for every retry. | WorkManager sends pending games when there is a connection. | Pending game sessions stored in Room. |
| 6 | Server error | The user finishes a game, but the server is not working or the request fails. | The game is still saved on the phone. It stays pending and the app can try again later. | Losing a game or marking it as synchronized before the server confirms it. | Local storage and automatic retries for temporary errors. | Game results and sync status. |
| 7 | Playing as a guest | A guest user finishes a game without logging in. | The result is saved locally. It is not sent to the server or added to another user's account. | Mixing guest games with another user's data. | Local-only storage for guest users. | Guest game sessions stored in Room. |

# List, justifications and design details implemented

##  Features delivered
| Feature | Small description | Status |
|---|---|---|
| "Respira" | Feature that provides guided excercises for users in stress or anxiety situations. | Corrected (taking into account Sprint 2 feedback)|
| Authentication | Feature that allows users to regirster, log-in and authenticate in the app.  | Corrected (taking into account Sprint 2 feedback)|
| Check-in | Feature that allows users to answer a daily survey to check-in and register their status and emotions.  | Corrected (taking into account Sprint 2 feedback)|
| "Protocolos" | Feature that provides the users usefull and certified protocols with information about correct response in difficult situations and strategies like the PAP (primeros auxilios psigológicos). | New |
| "Juegos" | Feature that provides focusing games for the users. | New |


## Business Questions
| BQ | Type and Rational | Asignee (subgroup) |
|---|---|---|
| How can I get advice based on the way I'm feeling? | Type 2: because it is answered through the interaction of the user with the app, specifically with the check-in page. | Germán Jiménez (Flutter) and Leonardo Rueda (Kotlin) |
| Does the user truly complete the daily check-in every single day? | Type 3: answered in the dashboard with the % of days with a check-in and the current/longest streak. | Alejandro Celis (Kotlin) and Leonardo Rueda (Kotlin) |
| How frequently is the guided breathing feature used? | Type 3: This question is answered by connecting the backend so that it keeps track of how many times the feature is used, and the session is completed.  | Laura Barrero (Flutter) and Estefania (Kotlin) |
| How does the users perceive how useful are the breathing exercices provided in the app? | Type 4: because the information collected interests educational and health institutions, useful for them when focusing their efforts on mental health care based on usage data. | Laura Barrero (Flutter)|
| How can I create and save my personalized protocols so I can use them whenever I need them? | Type 2: because it is answered through the interaction of the user with the app, specifically with one of the functionalities. | Marlon Londoño (Flutter) and Alejandro Celis (Kotlin)|

**Note**: Some of the questions above were not defined in Sprint 1, but were implemented and analized to be able to complete the asigments for this sprint.

## Eventual connectivity strategies
For all the features we decided to implement: **Ofline-First + eventual synchronization with Sync Queue**
| Feature | Why? |
|---|---|
| Check-in| It made sense to have this strategy in this feature because the best moment to register how you feel is the moment you feel it, and that can happen anywhere, even without internet. If the check-in depended on the connection, the user could lose what they wrote or give up and not register their day. With this strategy the check-in is saved on the phone and sent later, so the user never loses their record or their streak. |
| Breathing | It made sense to have this trategy in this feature because it is a way to guarantee that the user will have access to at least one of the guided exercices, so if it is ofline it has one locally, and it can still use the feature, and when it goes back online it will bring the other options from the backend. Also because we want to register the usage and sometimes rating of the feature which, if is done ofline, it will temporaly be saved locally and when back online it will be sent to backend. |
| Games | For this functionality it made sense to have this strategy because we want to be able to save information about each session played by the user. The game itself does not need conectivity, but to save the time of the session and eventually calculate the avarage time of the user, eventual connectivity asures us that even if the user is ofline, the data will be stored locally and when it's back online it will be synchronized in the backend.|
| Protocols | In this feature the strategy made sense because it is important for the user to be able to consult the principal protocols in case of an emergency and not having connection. This is why the first five protocols and the ones created by themselves are locally and the rest are brought when the app is back online. Also when creating a new personalized protocol, if the user is ofline, the protocol is saved locally and then saved in the backend when back online.|

## Local storage strategies
| Strategy | Feature with it | Why? |
|---|---|---|
|Local Data Base (Room) | Check-in | It made sense to apply this strategy in this feature because we want the user to always know if they already did their check-in today and to see their card, even without internet. Saving the check-ins on the phone also lets guest users use the feature and keep their streak, and makes sure a check-in made offline is not lost before it is sent. |
| Local Data Base (SQLite) | Breathing | It made sense to apply this trategy in this feature because we want to guarantee that the user will have access to at least one of the guided exercices, idealy its prefered exercice. If it is locally, the user does not depend on being online to be able to do an exercice. As well, it is important to guarantee this access in case of an emergency or situation of stress in which it is necessary immediate response of the app. |
| Local Data Base (SQLite) | Games | It made sense to apply this strategy to the games feature because we want to ensure that users can access and play the attention games whenever they need them, regardless of their internet connection. By storing the games locally, users can start and complete a session without depending on the availability of the backend. This is particularly important because these games are designed to support users' mental well-being, helping them manage stress and improve their focus. Additionally, storing completed sessions locally ensures that their results and progress are not lost when the device is offline, allowing the information to be synchronized with the server once connectivity is restored.| 

## Multi-threading strategies
| Strategy | Language | Feature with it | Why? |
|---|---|---|---|
| Corrutinas | Kotlin | Breathing | This strategy is implemented using Kotlin's coroutines, which allow us to establish a logical flow between the callbacks sent by the accelerometer and those received by the coroutine. Three simultaneous processes are running: a timer, a sensor, and a third process that detects movement to determine whether to restart the session. This is important because these processes cannot pause the main thread; they run simultaneously with different delays. |
| Isolates | Flutter (Dart) | Breathing | Implementing Isolate for one of the calculus related in the breathing feauture made sense because during a session the main thread is occupated mainly with the animation, the countdown of the seconds and the view it self of the breathing exercice. Therefore, having a subprocess that calculates the movement involving the sensor of acelerometer helps execute the complex calculus and communicating to the main thread without interrumping the mainn process. |
| Kotlin Coroutines | Kotlin | Games | We use Kotlin coroutines to calculate the game statistics in the background with Dispatchers.Default. This includes the average time, best time, total errors and accuracy. This way, the calculations do not block the main thread, and the user can still use the app normally. We also use viewModelScope to manage the work when the screen is active. |
| Isolates | Flutter (Dart) | Games | We used isolates in the games feature to generate the bubble positions for each round. Before a game starts, we need to place several bubbles on the screen without letting them overlap, and finding valid spots means trying random positions and checking the distance to the others many times. Running all those attempts on the main thread could make the screen freeze for a moment, so we moved that work to a separate isolate with Isolate.run. The isolate calculates all the positions and returns them, so the UI stays smooth and the game starts without any lag.|

## Caching strategies
| Strategy | Feature with it | Why? |
|---|---|---|
|LRU Cache (in memory)| Check-in | It made sense to apply this strategy in this feature because the recommended card is the same for the same mood, so the user should not have to wait for it every time. Keeping it in memory makes the card appear right away, saves mobile data, and lets the user still see their recommendation if they lose the connection.|
| LRU Cache (in memory) | Protocols | We used an in-memory LRU cache in the protocols feature because users often open the same protocols more than once. The cache keeps the most recently used protocols in memory (up to a fixed capacity), and every time a protocol is read it moves to the front, so the least recently used one is dropped when the cache is full. This way the app doesn't have to read from the local database every time, the protocols load faster, and the user gets a smoother experience when going back to them.|
| Local Cache (Room) | Games (Kotlin) | We use the local database to show the game history and statistics without waiting for the server. When the user has internet, the app tries to get the latest games from the backend and saves them locally. If there is no internet, the user can still see the saved games. This also helps the app avoid loading the same information every time. |

# Ethics Video
[Video Link](https://www.youtube.com/watch?v=5EDWl9OAKzI)
