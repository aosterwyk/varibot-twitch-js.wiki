# Setup
![Error](img/settings/01-invalidSettings.png)

The database will not exist the first time you launch the bot. The bot will start on the Settings page and show an invalid settings error. 

# General settings
## Username
Enter the username that the bot will use. In most cases you will want to use your account. 

![Username](img/settings/02-username.png)

## Token
Click the **Get Token** button at the bottom of the settings page

![Token](img/settings/03-tokenButton.png)

This will open an external browser. Login to twitch if prompted and authorize the bot. Copy the token on the next page.

![Copy Token](img/settings/04-copyToken.png)

Paste the token in the **Token** field on the Settings page in the bot

![Paste Token](img/settings/05-pasteToken.png)

## Client ID
Use the default client ID (`rq2a841j8f63fndu5lnbwzwmbzamoy`) unless you have a reason to change it. 

## Channel
Enter the name of the channel that the bot will join. Enter the username only. In most cases this will be your username. You do not need the full url of your twitch channel or # before your username. 

![Channel](img/settings/06-channel.png)


# Google Spreadsheets
This section is used for the !beat command and is optional. Check the [Google Spreadsheets Setup](Google-Spreadsheets-Setup) page for setup steps.

# Commands
All commands are disabled by default. Open the **Commands** tab and check any commands you want to enable. Click **Save** to save settings. You do not need to restart the bot to enable the new commands.

See the [Commands](Commands) page for command descriptions.

![Commands](img/settings/07-commands.png)

# Sounds and rewards
Any sounds in the sounds directory will be added to the "random sound" channel points reward. You can link sounds to channel rewards in the **Sounds** page. 

There are two types of sound rewards:
- **Assigned (or "linked") sounds**: These sounds are assigned to a specific channel point reward and will only play when the assigned channel points reward is redeemed. 
- **Random sounds**: Any unassigned sounds in the sound folder will be randomly played when the "random sound" channel points reward is redeemed. 

This page will be blank if you have not copied any sounds to the sounds folder. Click the **Open sounds folder** button to open the sounds folder. Copy any sounds you want to use (for either reward type) to this directory.

![Open Sounds Folder](img/settings/08-openSoundsFolder.png)

Click the **Sounds** tab link in the top navigation bar to reload the sounds list after copying sounds to the sounds directory.

![Refresh Sounds Page](img/settings/09-soundsTab.png)

## **Assigned ("linked") sound rewards**

Click the **Manage Channel Rewards** button to open the Manage Rewards & Challenges page on twitch.

Note: This button will not work if you haven't entered a channel in the settings page. Make sure to setup [general settings](#general-settings) first.

Click the **Add New Custom Reward** button. 

![Add Custom Reward](img/settings/10-addCustomReward.png)

Enter the name of the sound reward you want to use for an assigned sound. We'll use "MGS alert" in this example below. The name can contain spaces.

Set a cost, description, reward icon, background color and redemption limit if you want one. Click **Create**. 

![Assigned reward](img/settings/11-assignedSoundReward.png)

Open the **Sounds** page in the bot. Check the checkbox for the sound you want to play with the channel points reward you just created. 

This example will link the "mgsAlert.mp3" sound to the "MGS alert" reward.

Note: The name must match the channel point reward title including spelling and spaces. It is not case sensitive. "MGS ALERT" and "mgs alERt" will work for the example below, "MGSALERT" or "MGS ALERT " will not. Make sure you do not have a space at the end of your channel reward name. 

![Assigned reward bot settings](img/settings/12-assignSoundBotSettings.png)

Click **Save** to save your settings. The page will reload and any assigned sounds will be moved to the top of the page. 

![Save assigned sounds](img/settings/13-saveAssignedSounds.png)


## **Random sound reward**

Click the **Manage Channel Rewards** button to open the Manage Rewards & Challenges page on twitch.

Note: This button will not work if you haven't entered a channel in the settings page. Make sure to setup [general settings](#general-settings) first.

Click the **Add New Custom Reward** button. 

![Add Custom Reward](img/settings/10-addCustomReward.png)

Enter **Random sound** in the **Reward name** field. The name must contain a space. It is not case sensitive. 

Set a cost, description, reward icon, background color and redemption limit if you want one. Click **Create**. 

![Random sound reward](img/settings/14-randomSoundReward.png)

Any sounds that do not have a channel reward assigned to them will play when this reward is redeemed. 

In the example below the random sound channel points reward will play either "4PP-Brad-Noo.mp3" or "smoke went to town.mp3" when it is redeemed. There is no limit to the amount of random sounds. 

![Sounds list](img/settings/15-randomSoundsExample.png)

