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

# 4. New Views
| View | Language(s) | Asignee(s) |
|---|---|---|
| Flashcard | Flutter and Kotlin | Laura Barrero and Estefanía Quijano |
| Panic Buttom | Flutter and Kotlin | Marlon Londoño and Estefanía Quijano |
| Support network | Flutter | Marlon Londoño |
| Protocols | Kotlin | Leonardo Rueda |
| Profile | Flutter and Kotlin | Germán Jimenez and Alejandtro Celis |


# 5. Functionalities per teammate

## a. List of implemented features (Sprints 2, 3 and 4)
### Flutter
| Feature | Sprint | Description | Asignee |
|---|---|---|---|
| **Log-in and registration** with autentication | 2 | | Marlon Londoño |
| **Guided breathing exercises** with movement sensor | 2 |Guided breathing screen with timer and pause, resume and finish controls. The accelerometer detects movement and restricts the session while is not still; if there is no movement, it allows the user to start. | Laura Barrero |
| **Daily check-in** | 2 | | Germán Jimenez |
| **Breathing exercise catalog** and offline breathing sessions with sync | 3 | Catalog of different exercises served by the backend, available from a local copy. Completed sessions are saved locally and sent to the backend when there is connection. | Laura Barrero |
| **Favorite breathing exercise** | 3 | The user's favorite exercise is remembered, saved locally and opens first when it's desconected. | Laura Barrero |
| **Rate breathing session experience** | 3 | After the user has finished a breathing session, there is a posibility to rate his or her experience, giving us an important opinion about the actual help provided by the exercice. | Laura Barrero |
| **Protocols** | 3 | | Marlon Londoño |
| **Create personalized Protocol** and edit after created | 3 | | Marlon Londoño |
| **Games** | 3 | | Marlon Londoño |
|| 3 || Germán Jimenez |
| **Flashcards** | 4 | Cards with helpful information for the users, fetched from the backend and kept in local storage. | Laura Barrero |
| **Save important flashcards** chosen by the user** | 4 | | Laura Barrero |
| **Panic button* | 4 | | Marlon Londoño |
| **Support network** | 4 | | Marlon Londoño |
| **Profile** | 4 | | Germán Jimenez |

### Kotlin
| Feature | Sprint | Description | Asignee |
|---|---|---|---|
| **Guided breathing exercises** with movement sensor | 2 |Guided breathing screen with timer and pause, resume and finish controls. The accelerometer detects movement and pauses the session; if there is no movement, it continues. | Estefania Quijano |
| **Breathing exercise catalog** and offline breathing sessions with sync | 3 | Catalog of different exercises served by the backend, available from a local copy. Completed sessions are saved locally and sent to the backend when there is connection. | Estefania Quijano |
| **Favorite breathing exercise** | 3 | The user's favorite exercise is remembered, saved locally and opens first. | Estefanía Quijano |
| **Panic button** | 3 | The trusted contact is stored locally and the call goes through the phone's dialer. | Estefania Quijano |
| **Flashcards** | 4 | Cards with helpful information for the users, fetched from the backend and kept in cache. | Estefania Quijano |



### 5.2 Business Questions (BQs)

What is the approval rate for each card? (Type 4)
| BQ | Made by | Type | Rationale |
| :--- | :--- | :--- | :--- |
| **How can I practice breathing exercises so I can be calm and relax?** | Estefanía Quijano (Kotlin) and Laura Barrero (Flutter) | Type 2 | Answered through the guided breathing view the user interacts with. *(Sprint 2)* |
| **How frequently is the guided breathing feature used?** | Estefanía Quijano (Kotlin) and Laura Barrero (Flutter) | Type 3 | Answered by recording completed sessions in the backend. *(Sprint 3)* |
| **Where can I find advices or recommended habits to care for my mental health?** | Estefanía Quijano (Kotlin) | Type 2 | Answered through the flashcards the user browses. *(Sprint 4)* |
| **Which information cards have the lowest usefulness ratings?** | Estefanía Quijano (Kotlin) | Type 3 | Answered by collecting the ratings users give to each flashcard and aggregating them in the backend, so the team can identify which cards are least useful and improve them. (Sprint 4)* |

---

### 5.3 Eventual Connectivity Strategies

| Feature | Strategy | Why |
| :--- | :--- | :--- |
| **Breathing sessions (Sprint 3)** | Offline-first with Room. The session is saved locally as pending and uploaded when the connection returns. | A student may need to breathe without internet, and the usage record should not be lost. |
| **Flashcards (Sprint 4)** | Read-only. Each request tries the backend first and falls back to cache if it fails. | The cards stay available offline and refresh when the connection returns. There are no pending writes, so it is not a full sync strategy. |

---

### 5.4 Local Storage Strategies

| Strategy | Feature | Why |
| :--- | :--- | :--- |
| **Room** | Breathing sessions | Sessions survive without connection until they are synced. |
| **Room** | Panic button | The trusted contact must be available in a crisis without internet. |
| **SharedPreferences** | Favorite exercise | It is a single small value, so a database would be excessive. |

---

### 5.5 Multi-Threading Strategies

| Strategy | Feature | Why |
| :--- | :--- | :--- |
| **Kotlin coroutines** | Breathing | Three concurrent tasks: the one that drives the interface animation, the accelerometer listener, and the one that pauses the session according to movement. None of them can block the main thread. |

---

### 5.6 Caching Strategies

| Strategy | Feature | Why |
| :--- | :--- | :--- |
| **Catalog cache** | Breathing (Sprint 3) | The catalog opens without waiting for the network. |
| **Flashcards cache, network-first** | Flashcards (Sprint 4) | Each call updates from the backend and shows the cache if the update fails, so the user always sees cards. |