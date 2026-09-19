# Decisions for Desing and Repos 
## General Product Backlog

This is just a reference to guide the construction of the backlog in each repository's list of issues.

**[BE]** Backend  
**[FE]** Frontend  
**[AN]** Analytics


| Feature | Description | Acceptance criteria| Repository |
|---|---|---|---|
|Core & Auth|Set up NestJS/Prisma, DB and migrations, JWT+Argon2 authentication and user profile.| App and Docker start; register/login/refresh return tokens; GET/PATCH/DELETE /usuarios/me with cascade delete. |backend|
|Well-being|Daily check-in, panic button, Respira, Support and Protocols.|One check-in/day; contacts + panic events with response time; breathing sessions; emergency lines; protocols with steps.|backend|
|Content & Activity|Flashcards, Games, Audios and unified Activity tab.|Public catalogs; sessions/views require auth; paginated GET /actividad feed for the user.|backend|
|Analytics & Wrap-up|Telemetry, institutions/analytics, privacy, Swagger and deploy.|Events → 202; summary with k-anonymity ≥5; 403 without consent; Swagger at /api/docs; Docker OK.|backend|
|||||
|||||

[Flutter's Product Backlog](https://github.com/orgs/S3-Group36-Mobile-App-Development/projects/1/views/1)  
[Kotlin's Product Backlog]()  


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





