# Basic setup

The DB file will not exist on first launch. If the DB file does not exist the bot will start on the settings page.
- Click the **Get Token** button on the top of the settings page. Log into twitch and authorize the bot if prompted. 
- Copy the token on the next site. **Do not share this token with anyone**. This is a password used for the bot to login under your account. 
- **Username:** Enter your username in the username field. 
- **Token:** Paste your token from the step above in the token field. 
- **Client ID:** Enter a client ID (Default: ``rq2a841j8f63fndu5lnbwzwmbzamoy``) for the bot to use. This is tied to the token above. 
- **Channel:** Enter the channel for the bot to join. This is your username only (ex: varixx) you do not need to add # or enter your full twitch URL. 

# Bot Settings

## General Settings

### **Username**
Username used by the bot. 

Required: **Yes**

### **Token**
OAuth token for bot account. Used to connect to chat, pubsub, and Twitch API. See [Scopes] for required scopes and why they're needed.

Required: **Yes**

### **Client ID**

Client ID for the bot account. Used to connect to chat, pubsub, and Twitch API.

Required: **Yes**

Default: `rq2a841j8f63fndu5lnbwzwmbzamoy`

## Google Spreadsheets Settings

See [Google Spreadsheets Setup] for steps on setting up Google Spreadsheets and Google service account. 

<!-- ### **Google Sheets Client Email**

Client email used for Google Sheets login.

Requred: No

### **Google Sheets Private Key**

Private key used for Google Sheets. 

Required: No

### **Completed games spreadsheet ID**

Spreadsheet ID of the completed games spreadsheet. This can be found in the spreadsheet's URL after `/spreadsheets/d/` (`https://docs.google.com/spreadsheets/d/<spreadsheet ID>/`).

Example: In the url `https://docs.google.com/spreadsheets/d/1sAjqGOPH3fosstrF-mBFqMA8Bv5WCpz-wFFDnV_5k6U/edit#gid=1081070171`, the spreadsheet ID is `1sAjqGOPH3fosstrF-mBFqMA8Bv5WCpz-wFFDnV_5k6U`.

Required: No

### **Completed games spreadsheet worksheet ID**

Worksheet ID of spreadsheet. This can be found in the URL after the spreadsheet ID (`https://docs.google.com/spreadsheets/d/<spreadsheet ID>/edit#gid=<worksheet ID>`) when viewing the worksheet.

Example: In the url `https://docs.google.com/spreadsheets/d/1sAjqGOPH3fosstrF-mBFqMA8Bv5WCpz-wFFDnV_5k6U/edit#gid=1081070171`, the worksheet ID is `1081070171`.

Required: No -->

### **Completed games spreadsheet URL**

Complete URL for the completed games spreadsheet. Used for the !beat command. 

Example: `https://docs.google.com/spreadsheets/d/1sAjqGOPH3fosstrF-mBFqMA8Bv5WCpz-wFFDnV_5k6U/edit#gid=1081070171`

Required: No

### **Beat game sound**

Sound to play after running the [!beat] command. 

Required: No

[!beat]:Commands#beat
[Google Spreadsheets Setup]:https://github.com/VariXx/varibot-twitch-js/wiki/Google-Spreadsheets-Setup
[Scopes]:Scopes
