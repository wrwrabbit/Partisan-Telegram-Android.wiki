## Passcode

To start setting up the app, select Settings, then Privacy. In the "Security" section, select "Passcode". Think of and enter four digits. The "Password code" screen appears.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Passcode_En.png)

### Password guessing protection

In the original app, a timer appears after several unsuccessful attempts to enter the passcode. The delay is 5 seconds immediately and increases after each unsuccessful attempt. The maximum delay is 30 seconds. Unfortunately, this delay may not be sufficient. To find out the numeric passcode it is necessary to pick it up continuously for 3.5 days. This is a difficult but realistic task.

If password protection is enabled, after 8 unsuccessful login attempts the app will reject the passcode within an hour. This does not visually change anything. So, an intruder can try to guess the passcode every 30 seconds, but even the correct set of digits will be rejected. One hour after the lockdown starts the app will allow login. If the password code is wrong, PTelegram will be locked again for an hour.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Protection_En.png)

### Cleaning the cache when the app is locked

If this option is active, each time you lock the app, the cache will be cleared. This prevents an intruder from accessing photos and other data without logging into the app.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Clear_Cache_on_Lock_En.png)

### Logging failed login attempts

The app stores information about failed login attempts. This can be viewed in the passcode settings under "Failed passcode attempts". "Unlock app" means that the passcode was entered when logging in to the app. "Login to passcode settings" means that the passcode was entered when you logged in to the passcode settings. If the passcode was false, the corresponding text will be shown. Information about logging in with a false passcode is always saved, even if it was possible to log in with it.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Log_En.png)

It is possible to set up **photography** with the main camera, front camera or both cameras. In this case, after an unsuccessful login attempt, an entry will be added to the logbook along with the photos. To save to the gallery, a long press on the photo is required. **This function may not work correctly!** Sometimes a photo may not be taken or only one camera photo may be saved. **This function can be dangerous!** Sometimes a noise may be made during taking a photo. If the front camera is extendable, an intruder may suspect that the app has taken a photo. **Ensure in advance that the function works correctly on your device!**

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Foto_En.png)

## Fake passcode

To add a false passcode, open the "Passcode" screen, scroll to "False passcodes", select "Add false passcode". Think of and enter four digits. You will be taken to the 'False password code' screen. You can delete this false password code by clicking on "Delete false password code" at the bottom of the screen.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/FakePasscode_En.png)

### Clear passcode settings

If there is a chance that intruders can gain access to the real passcode, this option will prevent them from knowing what settings the false passcodes had (which messages were deleted, which channels, chats, dialogs were deleted.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Clear_passcode_En.png)

### Delete other passcode passwords

Activating this option will delete all other false passcodes.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Del_passcodes_En.png)

### Activator message

A message can be set up for a false passcode, which, when received, will perform the configured action. In this way, the passcode can be activated remotely by a user who knows the message to be sent. The message can be received from any contact and in any chat room. The activation also takes place when a push notification is received.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Activator_En.png)

**This function may not work correctly!** The message can be received at different moments of the application or even when the application is closed. Depending on this, some actions may not be carried out or may not be carried out correctly. This must be considered during configuration.

### Login attempt limit for activation

For a false passcode, you can set the number of failed passcodes attempts after which an action is initiated.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Limit_En.png)

### SMS

If a false passcode is entered, PTelegram can send an SMS to specified numbers. This function is useful if there is no internet connection while entering the passcode. For example, as was the case when the mobile Internet connection was disconnected during the Sunday marches. If the connection is still present, it is wise to use Telegram to send messages.

_Only send SMS if there is no internet connection._ If you don't know whether the internet will be there when an intruder tries to unlock the app, you can activate the 'send only if no internet' option.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Sms_En.png)

_Add geolocation._ If you select the appropriate option, geolocation will be added to the message. The option will not be available if the app has not been given permission to retrieve the location. For the sake of disguising, at the time of sending, the app does not determine the location, but uses a cached data. That is, if the user has recently opened the maps application, the location will be sent, which was at the time of opening. This means that if the maps were opened a long time ago, the geolocation will be out of date. Alternatively, the geolocation may not be added to the message at all.

**This feature can be dangerous!** The sent message will not be deleted and can be seen by an intruder in a standard texting application.

### Cleaning the cache

The app saves downloaded images, videos, audio, and voice messages to the phone memory. An intruder can easily access them. To avoid this, the cache can be cleared when a false passcode is entered.
**This feature can lower the app's disguise.** If the cache is cleared, the app will re-download user photos, chats, chat media. This can help an intruder realise that the login was with a false passcode. However, we still recommend using this feature, as the consequences of not clearing the cache could be worse.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Cache_En.png)

### Cleaning the proxy list

The proxy list may contain proxy addresses that can be used to find out some information about a person. For example, if the list contains cyber partisan proxy addresses, the person may have been subscribed to the relevant channel. Clearing the proxy list can help avoid disclosure in this way. Clearing proxies is done last. This means that other network related actions (sending messages, terminating other sessions) will be performed through the proxy if it has been connected.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Proxy_En.png)


## Actions for accounts

To set up actions for accounts, add a false passcode or select an existing one. Scroll down the screen to "Actions for accounts". Select an account. This opens a screen where you can set the actions for the selected account when you enter a fake passcode. Different actions can be set up for each account.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/FakePasscode_Acc_En.png)

### Telegram messages

If a false passcode is entered, a message may be sent to a Telegram contact. Once sent, the message is deleted. Deleting the chat will not prevent the message from being sent.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Message_En.png)

_Add geolocation._ If you select the appropriate option, geolocation will be added to the message. The option will not be available if the app has not been given permission to retrieve the location. For disguise purposes, at the time of sending, the app does not determine the location, but uses a cached location. That is, if the user has recently opened the maps app, the geolocation that was there when it was opened will be sent. This means that if the maps were opened a long time ago, the geolocation will be out of date. Alternatively, geolocation may not be added to the message at all.

### False phone number display

If this option is set, a false phone number will be displayed when logging in with a false passcode.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Number_Phone_En.png)

### Deleting chats

Entering a false passcode can delete specified dialogs, chats, and channels. If the dialogue was a chat rather than a single user dialogue, the deletion will exit it. It is also possible to set additional deletion settings:

 1.	Deleting a dialogue from the interlocutor. By default, dialogs in a conversation partner are not deleted. _This option applies only to conversations with users, not to chats or channels._
 2.	Delete new messages. Once you have deleted a dialog with a user, new messages from that user will be deleted when you receive them. If you leave this option selected when deleting a chat with a Telegram service account, no login codes will be displayed in the app. Messages will not be deleted from chat partners. **This setting may lower the disguise of the app!** Deleting a chat with a Telegram service account may cause an intruder to realise that the app has been modified. Unless an intruder has information that a message is to come from the user, it is safe to leave this setting. Otherwise, it is better to disable it. _This option applies only to dialogs with users and bots, not to chats or channels._
 3.	Delete all my messages. This option allows you to delete all the user's messages in the chat room before logging out. If messages are not deleted, an intruder may retrieve them even though you have logged out of the chat room. On the other hand, deleting all messages from a chat room may make users who are in the chat room suspicious. It is therefore worth activating this setting depending on the circumstances. _This option applies only to chats, not to user conversations or channels._

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/RemoveCh_En.png)

 4.	Hide. Instead of deleting a conversation, chat, or channel, you can hide it. In this case, the chat will not be deleted, nor will it be logged out. Instead, it will be hidden from all lists in the app while correspondent false passcode is activated. After logging in with a valid passcode these chats will reappear in the app. This is useful if you don't want to delete or exit the chat. **This setting is not secure!** There is no guarantee that a chat will be hidden from all lists in the app. It may be visible in some places. If possible, it is better to use deletion than hiding.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/HideCh_En.png)

### Deleting imported contacts

If a false passcode is entered, other users' contacts can be deleted.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/DelCont_En.jpg)

### Removing stickers

If a false passcode is entered, all sets of stickers can be deleted.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/DelSticker_En.jpg)

### Clear search history

If this option is activated, logging in with a false passcode will clear the search history for chats and hashtags.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/ClearSearch_En.jpg)

### Clear blacklist

If this option is activated, the blacklist will be cleared after a false passcode is entered.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/ClearListBlocked_En.jpg)

### End other sessions

If the option is activated, entering a false passcode will log you out of Telegram on other devices. If you do not have access to the phone number that your account is registered to, it is not recommended to enable session termination, as if you do, you may lose access to your account.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/EndSessions_En.jpg)

### Log out of your account

If the option is activated, entering a false passcode will log you out of your Telegram account on that device. With this function, you can make some accounts hidden. They will appear in the list of accounts when you log in with a regular password. Logging in with a false password will log out of the hidden accounts and an intruder will not know of their existence. The features of this feature are like the idea of a false bottom. The only difference is that when using false bottom, there is no need to re-login to the hidden account.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/LogOut_En.jpg)

**This function can lower the application's disguise!** If all accounts have been logged out, the initial login window will be displayed. This may help an intruder to know that a modified application is in front of him. It is highly recommended to sign out only part of the accounts. In this case the disguise is not reduced.

### Account hiding

If the option is activated, when a false passcode is entered, the selected account will be hidden from the list of available accounts. You will not receive any notifications from the hidden account.

There must not be more than 3 accounts left visible in the app after entering the passcode. This means that if there are more than 3 accounts in the app, some of them must be set to log out or hidden. The app will automatically configure hiding for the required number of accounts. You can always change these settings yourself.

The app will not allow you to hide all accounts or leave more than 3 accounts visible. In addition, it is highly undesirable to set the hiding for 3 or more accounts, as it reduces the disguise of the app.

**This setting is not secure!** There is no guarantee that an account will be hidden from all lists in the app. It may be possible to spot it in some places. If possible, it is better to use account logout than hiding.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/Hide_Account_En.jpg)

# Other app functionality

### Changing the name of a chat or channel

To change the name of the chat, you need to open its page with the description, click on the button with 3 dots at the top right and select "Change chat name". The changed name will be saved locally and will have no effect on chats on other devices.

**This function is not suitable in the event of an interrogation!** When unlocking with a false passcode, the original chat and channel names will be displayed. Therefore this function is not applicable in such a situation. Use deleting chats or logging out of your account in case of a false passcode instead.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/ChangingNameChat_En.png)

### Deactivating a chat or channel avatar

To disable the avatar of a chat you need to open its description page, click the 3 dot button on the top right and select 'Disable avatar'. Please note that if your chat does not have an avatar, you will not be able to disable it. Once disabled, the avatar will be replaced by a circle with one or two letters corresponding to the name of the chat.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/DisableAv_En.png)

**This function is not suitable in case of interrogation!** Chat and channel avatars will not be hidden when unlocked with a false passcode. Therefore, this function is not applicable in such a situation. Use deleting chats or logging out in case of a false passcode instead.

### Deleting messages from chat

To delete all your chat messages, you can press the 3-dot button at the top right of the chat (not in the description of the chat) and select 'Delete messages'.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/DeletingMess_En.png)

For advanced deletion options, select "Advanced deletion". A dialogue box will prompt you to enter the line whose occurrence will be checked in the messages. By default, the search is carried out case insensitive. To do a case-sensitive search, select the "Match case" option. To search using regular expressions, select the "Regular expression" option.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/DeletingMessAd_En.png)

### Self-destructing messages

If you want to send a message that will be deleted after reading it, take a long press on the send message button. Next to the "Send later" and "Send silently" buttons there will be a menu item called "Delete after reading". Select it and set how much time after reading the message should be deleted. Note that the message is deleted by the app, not by the Telegram server. This means that if the app is closed, the message will not be deleted.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/DelReadMes_En.png)

### Chat IDs

The pages of users, chats, channels display their IDs. If a false passcode is entered, they will be hidden.

![](https://github.com/vivabelarus/Telegram/blob/master/wiki_images/ID_En.jpg)