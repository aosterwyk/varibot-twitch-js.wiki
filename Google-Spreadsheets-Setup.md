# Service account setup 
Go to https://console.developers.google.com/

Select (or create) the project next to the Google APIs logo

![Project](img/google-spreadsheets-setup/01-project.png)

Click **Credentials** on the left menu 

![Creds](img/google-spreadsheets-setup/02-creds.png)

Click the service account's email address to open the service account. If you do not have a service account click the **Manage service accounts** link to create a new one. Copy the service account's email address for later.

![Service Account](img/google-spreadsheets-setup/03-serviceAccount.png)

Click the **Add Key** button under the Keys section and click **Create key**

![Create key](img/google-spreadsheets-setup/04-createKey.png)

Select **JSON** key type and click the **create** button

![Create](img/google-spreadsheets-setup/05-createPrompt.png)

Download and save the file to your computer.

Open the **APIs & Services Library** in the Google developer dashboard

![API Library](img/google-spreadsheets-setup/11-projectAPIs.png)

Search for **Sheets**
 
![Sheets Search](img/google-spreadsheets-setup/12-sheetsSearch.png)

Click **Enable** to enable the Sheets API

![Sheets API](img/google-spreadsheets-setup/13-enableSheets.png)

Open the **Settings** tab in the bot

Click the **Save Google Creds File** button and open the .json file saved above.

![Save Google Creds File](img/google-spreadsheets-setup/07-saveGoogleCredsFile.png)

# Spreadsheet setup
Copy (**File > Make a copy**) the [Completed Games spreadsheet template](https://docs.google.com/spreadsheets/d/1JZz-7IOD2qME2uMVSkKeU76eXGjpMsUPFLSdD-uxzoA/edit?usp=sharing) to your Google Drive account.

![Copy](img/google-spreadsheets-setup/06-makeCopy.png)

Invite the service account's email address created above to the spreadsheet as an **Editor** by clicking the **Share** button in the top right of the page. 

![Share Spreadsheet](img/google-spreadsheets-setup/08-shareSpreadsheet.png)

Open the **Settings** tab in the bot.

Copy the full URL (ex: https://docs.google.com/spreadsheets/d/1sAjqGOPH3fosstrF-mBFqMA8Bv5WCpz-wFFDnV_5k6U/edit#gid=1081070171) in the **Completed games spreadsheet URL** field and click **Save**. 

![Google Spreadsheet URL](img/google-spreadsheets-setup/09-spreadsheetURL.png)

Optional: Enter the full filename (including .mp3) of the sound to play when running the !beat command. This sound must be in the sounds directory. 

![Beat Game Sound](img/google-spreadsheets-setup/10-beatGameSound.png)

Make sure the [!beat command](Commands#beat) is enabled in the [Commands page](Commands). 

