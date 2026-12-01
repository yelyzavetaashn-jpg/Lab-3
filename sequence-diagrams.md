
## SC-01. Успішне додавання гри

```mermaid
sequenceDiagram
    actor User as Зареєстрований користувач
    participant UI as Інтерфейс
    participant Service as LibraryService
    participant UserRepo as UserRepository
    participant GameRepo as GameRepository
    participant LibraryRepo as LibraryRepository
    participant LinkRepo as LibraryGameRepository

    User->>UI: addGame("The Witcher 3")
    activate UI
    UI->>Service: addGame(userId, gameTitle)
    activate Service

    Service->>UserRepo: findUser(userId)
    activate UserRepo
    UserRepo-->>Service: registeredUser
    deactivate UserRepo

    Service->>LibraryRepo: findLibrary(userId)
    activate LibraryRepo
    LibraryRepo-->>Service: userLibrary
    deactivate LibraryRepo

    Service->>GameRepo: findGame(gameTitle)
    activate GameRepo
    GameRepo-->>Service: game
    deactivate GameRepo

    Service->>LinkRepo: exists(userLibrary, game)
    activate LinkRepo
    LinkRepo-->>Service: false
    deactivate LinkRepo

    alt Користувач зареєстрований, гра існує і ще не додана
        Service->>LinkRepo: addGameToLibrary(userLibrary, game)
        activate LinkRepo
        LinkRepo-->>Service: success
        deactivate LinkRepo
        Service-->>UI: additionSuccessful
        UI-->>User: showSuccessMessage()
    else Виникла помилка перевірки
        Service-->>UI: additionFailed
        UI-->>User: showErrorMessage()
    end

    deactivate Service
    deactivate UI
```
