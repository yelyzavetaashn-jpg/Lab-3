

## SC-01. Успішне додавання гри

```mermaid
sequenceDiagram
    actor User as Зареєстрований користувач
    participant UI as Інтерфейс
    participant Service as LibraryService
    participant UserRepo as UserRepository
    participant LibraryRepo as LibraryRepository
    participant GameRepo as GameRepository
    participant LinkRepo as LibraryGameRepository

    User->>UI: addGame("The Witcher 3")
    activate UI
    UI->>Service: addGame(userId, gameTitle)
    activate Service

    Service->>UserRepo: findUser(userId)
    activate UserRepo

    alt Користувач зареєстрований
        UserRepo-->>Service: registeredUser
        Service->>LibraryRepo: findLibrary(userId)
        activate LibraryRepo
        LibraryRepo-->>Service: userLibrary
        deactivate LibraryRepo

        Service->>GameRepo: findGame(gameTitle)
        activate GameRepo

        alt Гра існує в каталозі
            GameRepo-->>Service: game
            deactivate GameRepo

            activate LinkRepo
            Service->>LinkRepo: exists(userLibrary, game)

            alt Гра ще не додана
                LinkRepo-->>Service: false
                Service->>LinkRepo: addGameToLibrary(userLibrary, game)
                LinkRepo-->>Service: success
                Service-->>UI: additionSuccessful
                UI-->>User: showSuccessMessage()
            else Гра вже додана
                LinkRepo-->>Service: true
                Service-->>UI: gameAlreadyExists
                UI-->>User: showAlreadyExistsMessage()
            end
            deactivate LinkRepo

        else Гру не знайдено
            GameRepo-->>Service: null
            deactivate GameRepo
            Service-->>UI: gameNotFound
            UI-->>User: showGameNotFoundMessage()
        end

    else Користувач не зареєстрований
        UserRepo-->>Service: null
        Service-->>UI: registrationRequired
        UI-->>User: showRegistrationMessage()
    end

    deactivate UserRepo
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

    activate LinkRepo
    Service->>LinkRepo: exists(userLibrary, game)
    LinkRepo-->>Service: true

    alt Гра вже є в бібліотеці
        Note over Service,LinkRepo: Повторний запис не створюється
        Service-->>UI: gameAlreadyExists
        UI-->>User: showAlreadyExistsMessage()
        Note over Service,LinkRepo: Бібліотека залишається без змін
    else Гри ще немає в бібліотеці
        Service->>LinkRepo: addGameToLibrary(userLibrary, game)
        LinkRepo-->>Service: success
        Service-->>UI: additionSuccessful
        UI-->>User: showSuccessMessage()
    end

    deactivate LinkRepo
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
    activate UserRepo
    UserRepo-->>Service: registeredUser
    deactivate UserRepo

    Service->>LibraryRepo: findLibrary(userId)
    activate LibraryRepo
    LibraryRepo-->>Service: userLibrary
    deactivate LibraryRepo

    Service->>GameRepo: findGame("Unknown Game")
    activate GameRepo
    GameRepo-->>Service: null
    deactivate GameRepo

    opt Гру не знайдено
        Service-->>UI: gameNotFound
        UI-->>User: showGameNotFoundMessage()
        Note over Service,LibraryRepo: Бібліотека залишається без змін
    end

    deactivate Service
    deactivate UI
```






## SC-04. Спроба додати гру незареєстрованим користувачем

```mermaid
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
        Note over Service,UI: Операцію відхилено
        Note over Service,UI: Бібліотека залишається без змін
    else Користувач зареєстрований
        Service-->>UI: continueAddingGame
    end

    deactivate Service
    deactivate UI
```



