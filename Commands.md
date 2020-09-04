There are a few built-in commands.

### **Shuffle**
Picks a random game from the [owned games spreadsheet]. This command is current disabled. 

Usage: !shuffle

Required Settings: [Google Creds File]

### **List**
Sends a link to the [completed games spreadsheet] in chat.

Usage: !list 

Required Settings: [Google Creds File], [Completed Games Spreadsheet URL]

### **Mutli** 
Creates a multi stream link based on your stream's title. Your title must contain `!multi` and `@<username>` (`ex: "co-op with @varixx (!multi)`) to create the link. This will work for up to 8 total (including yours) streams but you'll probably run out of title space first.  

Usage: !multi

Required Settings: No additional required settings.

###  **Beat**
Adds the channel's current game to the [completed games spreadsheet]. If a comment is added after the command it will be added to the notes section of the row. 

Usage: !beat <comment (optional)> 

Required Settings: [Google Creds File], [Completed Games Spreadsheet URL]

Optional Settings: [Beat Game Sound]

### **Radio**
Picks a random radio station if the channel's current game is set to a Grand Theft Auto game and sends that station to chat. This does not send any input to the game. 

Usage: !radio

Required Settings: No additional required settings.


[Google Creds File]:Google-Spreadsheets-Setup#service-account-setup
[Completed Games Spreadsheet URL]:Settings#completed-games-spreadsheet-url
[completed games spreadsheet]:Settings#completed-games-spreadsheet-url
[owned games spreadsheet]:Settings#
[Beat game sound]:Settings#beat-game-sound
