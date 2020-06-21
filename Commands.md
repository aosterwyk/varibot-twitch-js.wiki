There are a few built-in commands.

### **Shuffle**
Usage: !shuffle

Description: Picks a random game from the [owned games spreadsheet].

Required Settings: [Google Sheets Client Email], [Google Sheets private key], [Owned games spreadsheet ID]

### **List**
Usage: !list 

Description: Sends a link to the [completed games spreadsheet] in chat.

Required Settings: [Google Sheets Client Email], [Google Sheets private key], [Completed games spreadsheet ID], [Completed games spreadsheet worksheet ID]

Optional: [Beat game sound]

### **Mutli** 
Usage: !multi

Description: Creates a multi stream link based on your stream's title. Your title must contain `!multi` and `@<username>` (`ex: "co-op with @varixx (!multi)`) to create the link. This will work for up to 8 total (including yours) streams but you'll probably run out of title space first.  

Required Settings: No additional required settings.

###  **Beat**
Usage: !beat <comment (optional)> 

Description: Adds the channel's current game to the [completed games spreadsheet]. If a comment is added after the command it will be added to the notes section of the row. 

Required Settings: [Google Sheets Client Email], [Google Sheets private key], [Completed games spreadsheet ID], [Completed games spreadsheet worksheet ID]

### **Radio**
Usage: !radio

Description: Picks a random radio station if the channel's current game is set to a Grand Theft Auto game and sends that station to chat. This does not send any input to the game. 

Required Settings: No additional required settings.

[owned games spreadsheet]:Settings#
[Google Sheets Client Email]:Settings#google-sheets-client-email
[Google Sheets private key]:Settings#google-sheets-private-key
[Owned games spreadsheet ID]:Settings#owned-games-spreadsheet-id
[Completed games spreadsheet]:Settings#completed-games-spreadsheet
[completed games spreadsheet]:Settings#completed-games-spreadsheet
[Completed games spreadsheet worksheet ID]:Settings#completed-games-spreadsheet-worksheet-id
[Beat game sound]:Settings#beat-game-sound
