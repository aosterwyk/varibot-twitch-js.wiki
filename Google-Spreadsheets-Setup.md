# Google Spreadsheets Setup

- Go to https://console.developers.google.com/
- Select (or create) the project next to the Google APIs logo

![Project](img/google-spreadsheets-setup/01-project.png)
- Click **Credentials** on the left menu 

![Creds](img/google-spreadsheets-setup/02-creds.png)

- Click the service account's email address to open the service account. If you do not have a service account click the **Manage service accounts** link to create a new one.

![Service Account](img/google-spreadsheets-setup/03-serviceAccount.png)
- Click the **Add Key** button under the Keys section and click **Create key**

![Create key](img/google-spreadsheets-setup/04-createKey.png)
- Select **JSON** key type and click the **create** button

![Create](img/google-spreadsheets-setup/05-createPrompt.png)
- Download and save the file to ``%appdata%\varibot`` with the filename ``googleCreds.json``. You will need to reopen the bot if it's open.

