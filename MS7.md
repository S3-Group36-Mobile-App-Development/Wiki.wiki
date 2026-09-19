# Decisions for Desing and Repos 
## General Product Backlog

This is just a reference to guide the construction of the backlog in each repository's list of issues.

**[BE]** Backend  
**[FE]** Frontend  
**[AN]** Analytics


| Feature | Description | Acceptance criteria| Repository |
|---|---|---|---|
|Core & Auth|Set up NestJS/Prisma, DB and migrations, JWT+Argon2 authentication and user profile.| App and Docker start register/login/refresh return tokens; GET/PATCH/DELETE /usuarios/me with cascade delete. |backend|
|Well-being|Daily check-in, panic button, Respira, Support and Protocols.|One check-in/day; contacts + panic events with response time; breathing sessions; emergency lines; protocols with steps.|backend|
|Content & Activity|Flashcards, Games, Audios and unified Activity tab.|Public catalogs; sessions/views require auth; paginated GET /actividad feed for the user.|backend|
|Analytics & Wrap-up|Telemetry, institutions/analytics, privacy, Swagger and deploy.|Events → 202; summary with k-anonymity ≥5; 403 without consent; Swagger at /api/docs; Docker OK.|backend|
| Breathing exercises |Breathing exercises screen with guided animation and sessions. | The user sees breathing exercises; selecting one opens an animated guide that expands and contracts in sync with the inhalation, retention, and exhalation phases, featuring optional haptic feedback; a timer indicates the remaining time; the user can pause or end the exercise, and a confirmation message appears upon completion. | Flutter and Kotlin |
| Daily Check-in | Daily user mood check-in via an interactive survey. | User picks a mood from a set of icons and can add an optional note; only one check-in is allowed per day (UI blocks a second and shows a message); current and longest streak are displayed; past check-ins shown in a calendar. | Flutter and Kotlin |
| Flashcards | Category-based cards with swipe navigation. | The user views cards by category, selects the ones they want to see, and swipes left or right to navigate between them; each card displays its title and content, featuring smooth transitions and a clear indication when the deck is finished. | Flutter and Kotlin |
| Registration, Login, and Profile | Account creation, sign-in and profile management. | Users can register and log in using validated forms with clear error messages; the session persists after restarting the application; the profile screen allows viewing and editing of the name, photo, and language; and users can log out and delete their account after confirmation. | Flutter and Kotlin |
| Panic Button | Panic button with quick contact to your support network via call or message. | The user can add, edit, and delete the emergency contact; selecting this contact offers the option to call and/or send a message and displays the connection or confirmation status, while an appropriate message is shown if there is no connection. | Flutter and Kotlin |
| Support network | Support network screen with emergency lines and contacts. | The user views a list of emergency lines—including names, phone numbers, and descriptions—and can filter by personal contacts or emergency lines; tapping a line initiates a call; personal assistance contacts are displayed alongside them; and loading and no-data states are managed. | Flutter and Kotlin |


[Flutter's Product Backlog](https://github.com/orgs/S3-Group36-Mobile-App-Development/projects/1/views/1)  
[Kotlin's Product Backlog]()   
[Backend's Product Backlog]()  


## Architectural Desing

### Components diagram
### Deployment diagram
### Class diagram
### Rational behind Architectural Desing decisions

## Implemented MVVM 

The example structure for the `mood_checkin` feature is implemented using MVVM in Flutter, as follows:

```text
lib/
├── main.dart
├── home/home_screen.dart
└── features/
    ├── mood_checkin/
    │   ├── model/       mood_state.dart, mood_checkin.dart
    │   ├── data/        mood_repository.dart (contrato), fake_mood_repository.dart
    │   ├── viewmodel/   mood_checkin_viewmodel.dart
    │   └── view/        mood_checkin_screen.dart
test/
└── mood_checkin_viewmodel_test.dart
```

The example structure for the `mood_checkin` feature was implemented using MVVM in Kotlin (Android), as follows:

```text
app/src/
├── main/java/com/zenmind/
│   ├── MainActivity.kt
│   ├── home/HomeScreen.kt
│   └── features/
│       └── moodcheckin/
│           ├── model/       MoodState.kt, MoodCheckin.kt
│           ├── data/        MoodRepository.kt (contrato), FakeMoodRepository.kt
│           ├── viewmodel/   MoodCheckinViewModel.kt
│           └── view/        MoodCheckinScreen.kt
└── test/java/com/zenmind/
    └── MoodCheckinViewModelTest.kt
```

---

# Complemented Value Proposition
* _How do the smart features help to generate value?_
* _How do the CAS features help to generate value?_

---

# Complete Native Prototype





