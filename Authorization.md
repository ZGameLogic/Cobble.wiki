# Authorize with code
This is the authorization flow with the code in the websocket connection header 
```mermaid
sequenceDiagram
    participant Disk
    Client->>Bot: Code
    Bot->>Discord: Code
    Discord->>Bot: Discord Token, Discord Refresh Token, Discord Expiration Date
    Bot->>Database: Rolling Token, Rolling Token Expiration Date, Discord Token, Discord Refresh Token, Discord Expiration Date
    Bot->>Discord: Token
    Discord->>Bot: User id, Avatar, Username
    Bot->>Client: Rolling Token, Session Token, User id, Avatar, Username
    Client->>Disk: Rolling Token
```

# Authorize with rolling token
This is the authorization flow with the rolling token in the websocket connection header 
```mermaid
sequenceDiagram
    Disk->>Client: Rolling Token
    Client->>Bot: Rolling Token
    Bot->>Database: Rolling Token
    Database->>Bot: Discord Token
    Bot->>Discord: Token
    Discord->>Bot: User id, Avatar, Username
    Bot->>Client: Rolling Token, Session Token, User id, Avatar, Username
    Note left of Bot: Rolling token is rolled and is now different
    Client->>Disk: Rolling Token
```

# Refreshing Discord tokens
There will be a job in the bot to refresh expiring discord tokens
```mermaid
sequenceDiagram
    participant Database
    Bot->>Database: Request expiring tokens
    Database->>Bot: Discord Refresh Token
    Bot->>Discord: Discord Refresh Token
    Discord->>Bot: Discord Token, Discord Refresh Token, Discord Expiration Date
    Bot->>Database: Discord Token, Discord Refresh Token, Discord Expiration Date
```