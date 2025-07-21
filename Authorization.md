# Authorize with code
A code can be obtained by logging in through discord in a browser with the custom oauth2 link we generate for the bot. This is the authorization flow with the code in the websocket connection header 
```mermaid
sequenceDiagram
    participant Disk
    Note right of Client: Stage is a generated token by the client.<br/>This is used to identify the correct<br/>web socket connection to authenticate.
    Client->>OAuth2 Website: Stage
    Client->>Bot: Stage
    OAuth2 Website->>Bot: Code, Stage
    Bot->>Discord: Code
    Discord->>Bot: Discord Token, Discord Refresh Token, Discord Expiration Date
    Bot->>Database: Rolling Token, Rolling Token Expiration Date, Discord Token, Discord Refresh Token, Discord Expiration Date
    Bot->>Discord: Discord Token
    Discord->>Bot: User id, Avatar, Username
    Bot->>Client: Rolling Token, User id, Avatar, Username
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
    Bot->>Discord: Discord Token
    Discord->>Bot: User id, Avatar, Username
    Bot->>Memory: Rolling Token, User id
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

# Refreshing Rolling Tokens
Rollings tokens **DO NOT** refresh themselves. Instead, when a user authenticates with a rolling token, that rolling token becomes the current session token. A new token is generated and sent back to the client to authenticate with the next time they connect. Once a rolling token expires, the bot will logout the discord token associated with that rolling token and then removes the record from the database. This means the user will have to log back in with a code from discord.