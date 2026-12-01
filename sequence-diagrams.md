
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

## SC-02. Повторне додавання тієї самої гри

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
    UserRepo-->>Service: registeredUser

    Service->>LibraryRepo: findLibrary(userId)
    LibraryRepo-->>Service: userLibrary

    Service->>GameRepo: findGame(gameTitle)
    GameRepo-->>Service: game

    Service->>LinkRepo: exists(userLibrary, game)
    activate LinkRepo
    LinkRepo-->>Service: true
    deactivate LinkRepo

    alt Гра вже є в бібліотеці
        Service-->>UI: gameAlreadyExists
        UI-->>User: showAlreadyExistsMessage()
    else Гри ще немає в бібліотеці
        Service->>LinkRepo: addGameToLibrary(userLibrary, game)
        LinkRepo-->>Service: success
        Service-->>UI: additionSuccessful
        UI-->>User: showSuccessMessage()
    end

    deactivate Service
    deactivate UI
```

## SC-03. Спроба додати гру, якої немає в каталозі

```mermaid
sequenceDiagram
    actor User as Зареєстрований користувач
    participant UI as Інтерфейс
    participant Service as LibraryService
    participant UserRepo as UserRepository
    participant LibraryRepo as LibraryRepository
    participant GameRepo as GameRepository

    User->>UI: addGame("Unknown Game")
    activate UI
    UI->>Service: addGame(userId, gameTitle)
    activate Service

    Service->>UserRepo: findUser(userId)
    UserRepo-->>Service: registeredUser

    Service->>LibraryRepo: findLibrary(userId)
    LibraryRepo-->>Service: userLibrary

    Service->>GameRepo: findGame("Unknown Game")
    activate GameRepo
    GameRepo-->>Service: null
    deactivate GameRepo

    alt Гру не знайдено
        Service-->>UI: gameNotFound
        UI-->>User: showGameNotFoundMessage()
    else Гру знайдено
        Service-->>UI: continueAddingGame
    end

    Note over Service,LibraryRepo: Бібліотека залишається без змін

    deactivate Service
    deactivate UI
```

## SC-04. Спроба додати гру незареєстрованим користувачем

```mermaid id="q8v2nx"
sequenceDiagram
    actor User as Незареєстрований користувач
    participant UI as Інтерфейс
    participant Service as LibraryService
    participant UserRepo as UserRepository

    User->>UI: addGame("The Witcher 3")
    activate UI
    UI->>Service: addGame(userId, gameTitle)
    activate Service

    Service->>UserRepo: findUser(userId)
    activate UserRepo
    UserRepo-->>Service: null
    deactivate UserRepo

    alt Користувач не зареєстрований
        Service-->>UI: registrationRequired
        UI-->>User: showRegistrationMessage()
    else Користувач зареєстрований
        Service-->>UI: continueAddingGame
    end

    Note over Service,UI: Операцію відхилено, бібліотека не змінюється

    deactivate Service
    deactivate UI
```

