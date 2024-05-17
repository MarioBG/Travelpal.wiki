This page hosts the data structure for the application. You can edit it using https://mermaid-js.github.io/mermaid-live-editor
```mermaid
classDiagram
    Trip "1" <-- "*" PassengerRequest
    Trip "1" --> "*" Message
    Message "*" --> "1" TravelerProfile
    PassengerRequest "*" --> "1" TravelerProfile
    TravelerProfile "1" --> "1" User
    TravelerProfile "*" <-- "*" TravelGroup
    TravelerProfile "1" --> "*" FriendRequest
    FriendRequest "*" --> "1" TravelerProfile
    Trip "1" --> "*" Trip : alternative
    class Trip{
        +string origin
        +DateTime date
        +string destination
        +DateTime date
        +string mode_transport ["CAR","PLANE","TRAIN","BOAT"]
        +DateTime arrival_time
        +int seats
        +TimeSpan leeway
        +bool canceled
        +bool final
        +string visibility ["ALL","FRIEND","FRIEND_OF_FRIEND"]
    }
    class Message{
        +string text
        +DateTime date
    }
    class Settings{
        +string supported_destinations
    }
    note for Settings "Single instance"
    class PassengerRequest{
      +bool accepted
    }
    class FriendRequest{
        +bool accepted
    }
    class User{
        <<interface>>
    }
    class TravelerProfile{
      -Picture profilePicture
    }
    class TravelGroup{
        
    }
    note for TravelGroup "Invitation through link"
```