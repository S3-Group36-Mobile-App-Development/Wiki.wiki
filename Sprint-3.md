# Eventual Connectivity strategy

### Eventual connectivity scenarios
|Scenario description | How the app behaves | Evidence |
|---|---|---|
| | | |
| | | |
| | | |
| | | |

### Breathing (Kotlin) - Estefanía Quijano
|Scenario description | How the app behaves |
|---|---|
| The user completes a breathing exercise with internet | The session is saved on the phone and sent to the backend right away. The exercise's global usage count goes up by one. The user does not see any technical detail, the flow stays calm and uninterrupted. |
| The user completes a breathing exercise without internet | The session is saved on the phone first, so nothing is lost. It is marked as pending (synced = 0) and queued to be sent later. The exercise finishes normally and the user is not blocked by the lack of connection. |
| The internet comes back | The user does not have to do anything: a background worker detects the connection and sends the pending sessions automatically, even if the user already left the breathing screen. Once sent, the local record is marked as synced (synced = 1). |
#### Evidence

<img width="1920" alt="Captura de pantalla (1216)" src="https://github.com/user-attachments/assets/9a6d934f-1e40-4dba-a1c6-ca398c392265" />
<img width="1920" alt="Captura de pantalla (1217)" src="https://github.com/user-attachments/assets/a82a2fa9-b3fc-404f-b078-0da1171207e4" />

### Check-in (Kotlin) — Leonardo Rueda

| Scenario description | How the app behaves | Diagram |
|---|---|---|
| The user opens Check-in without internet | A banner at the top tells the user there is no connection, and they can close it. The screen still works: the user can choose how they feel and save it, or see the check-in they already did today. | [Screenshot](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin1.jpeg?raw=true) |
| The user saves a check-in without internet | The check-in is saved on the phone, so nothing is lost. A message tells the user it will be sent when the internet comes back, and the screen shows it is pending. | [Screenshot 1](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin3.jpeg?raw=true) · [Screenshot 2](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin4.jpeg?raw=true) |
| The internet comes back | The user does not have to do anything: the check-in is sent automatically, even if they are in another screen. A message confirms it was sent. | [GIF](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin5.gif) |
| Guest user | The guest can still do their check-in. It is saved only on their phone, and they can see their streak. | [Screenshot 1](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin8.jpeg?raw=true) · [Screenshot 2](https://github.com/S3-Group36-Mobile-App-Development/Wiki/blob/main/Sprints/Sprint%203/checkin-kotlin/checkin6.jpeg?raw=true) |

# List, justifications and design details implemented

##  Features delivered
| Feature | Small description | Status |
|---|---|---|
| "Respira" | Feature that provides guided excercises for users in stress or anxiety situations. | Corrected (taking into account Sprint 2 feedback)|
| Authentication | Feature that allows users to regirster, log-in and authenticate in the app.  | Corrected (taking into account Sprint 2 feedback)|
| Check-in | Feature that allows users to answer a daily survey to check-in and register their status and emotions.  | Corrected (taking into account Sprint 2 feedback)|
| "Flashcards" | Feature that provides de users usefull and practical information about mental health care, self-care habbits and strategies like the PAP (primeros auxilios psigológicos). | New |
| "Juegos" | Feature that provides focusing games for the users. | New |


## Business Questions
| BQ | Type and Rational | Asignee (subgroup) |
|---|---|---|
| How can I get advice based on the way I'm feeling? | Type 2: because it is answered through the interaction of the user with the app, specifically with the check-in page. | Germán Jiménez (Flutter) and Leonardo Rueda (Kotlin) |
| Does the user truly complete the daily check-in every single day? | Type 3: answered in the dashboard with the % of days with a check-in and the current/longest streak. | Alejandro Celis (Kotlin) and Leonardo Rueda (Kotlin) |
| How frequently is the guided breathing feature used? | Type 3: This question is answered by connecting the backend so that it keeps track of how many times the feature is used, and the session is completed.  | Laura (Flutter) and Estefania (Kotlin) |

## Eventual connectivity strategies
For all the features we decided to implement: **Ofline-First + eventual synchronization with Sync Queue**
| Feature | Why? |
|---|---|
| Check-in| It made sense to have this strategy in this feature because the best moment to register how you feel is the moment you feel it, and that can happen anywhere, even without internet. If the check-in depended on the connection, the user could lose what they wrote or give up and not register their day. With this strategy the check-in is saved on the phone and sent later, so the user never loses their record or their streak. |
| Breathing (Flutter) | It made sense to have this trategy in this feature because it is a way to guarantee that the user will have access to at least one of the guided exercices, so if it is ofline it has one locally, and it can still use the feature, and when it goes back online it will bring the other options from the backend. Also because we want to register the usage and sometimes rating of the feature which, if is done ofline, it will temporaly be saved locally and when back online it will be sent to backend. |
| Games | For this functionality it made sense to have this strategy because we want to be able to save information about each session played by the user. The game itself does not need conectivity, but to save the time of the session and eventually calculate the avarage time of the user, eventual connectivity asures us that even if the user is ofline, the data will be stored locally and when it's back online it will be synchronized in the backend.|
| Protocols | In this feature the strategy made sense because it is important for the user to be able to consult the principal protocols in case of an emergency and not having connection. This is why the first five protocols and the ones created by themselves are locally and the rest are brought when the app is back online. Also when creating a new personalized protocol, if the user is ofline, the protocol is saved locally and then saved in the backend when back online.|
| Breathing (Kotlin) | In this feature the strategy implemented is Room with Worker Manager. This strategy made sense because the breathing exercises are meant to be used in moments of stress or anxiety, which can happen anywhere, including places with no connection. For this reason the user can complete a full breathing session even while offline. Each completed session is saved locally first, so the usage record is never lost, and it is marked as pending. When the device is back online a background worker automatically sends the pending sessions to the backend (without the user having to do anything), where the global usage count of the exercise is updated. This way the app can reliably measure how many times the breathing feature is used, even when the sessions were completed without internet. |

## Local storage strategies
| Strategy | Feature with it | Why? |
|---|---|---|
|Local Data Base (Room) | Check-in | It made sense to apply this strategy in this feature because we want the user to always know if they already did their check-in today and to see their card, even without internet. Saving the check-ins on the phone also lets guest users use the feature and keep their streak, and makes sure a check-in made offline is not lost before it is sent. |
| Local Data Base (SQLite) | Breathing | It made sense to apply this trategy in this feature because we want to guarantee that the user will have access to at least one of the guided exercices, idealy its prefered exercice. If it is locally, the user does not depend on being online to be able to do an exercice. As well, it is important to guarantee this access in case of an emergency or situation of stress in which it is necessary immediate response of the app. |
| Local Data Base (SQLite) | Games | | |

## Multi-threading strategies
| Strategy | Language | Feature with it | Why? |
|---|---|---|---|
| Coroutines | Kotlin | Respira | This strategy is implemented using Kotlin's coroutines, which allow us to establish a logical flow between the callbacks sent by the accelerometer and those received by the coroutine. Three simultaneous processes are running: a timer, a sensor, and a third process that detects movement to determine whether to restart the session. This is important because these processes cannot pause the main thread; they run simultaneously with different delays. |
| Isolates | Flutter (Dart) | Respira | |
| | Kotlin | Juegos | | 
| | Flutter (Dart) | Juegos | |

## Caching strategies
| Strategy | Feature with it | Why? |
|---|---|---|
|LRU Cache (in memory)| Check-in | It made sense to apply this strategy in this feature because the recommended card is the same for the same mood, so the user should not have to wait for it every time. Keeping it in memory makes the card appear right away, saves mobile data, and lets the user still see their recommendation if they lose the connection.|
|  | Protocols | |
