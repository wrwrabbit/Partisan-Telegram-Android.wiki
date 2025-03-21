## Bot for building a masked Partisan Telegram  

[@MaskedPtgBot](https://t.me/MaskedPtgBot) is a bot that allows you to set up and create a Partisan Telegram masked as an app of your choice.  

## How to work with a bot  

1.  Launch the bot, read the initial description and click the **"Start Configuration"** button.  
    
2.  Select the lock screen that will be displayed when you open a locked application. On the lock screen, you will need to enter a passcode each time to log in to Partisan Telegram.  
    

### Masked screens  

**Calculator** - the passcode entry screen is masked as a calculator. You will need to enter a passcode here to unlock the application.  

This screen performs all basic functions of the calculator, until the numbers matching a passcode are entered. After that, a list of chats will open, as when entering a passcode in the regular version of Partisan Telegram.  

<u>_Pros:_</u> Intuitive passcode entry.  
<u>_Cons:_</u> The calculator masking may be too obvious; only numeric passcodes are available.

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/Calculator.jpg)

**Note** \- the passcode entry screen is masked as a note application. To unlock, you need to create a note by entering a passcode in the title, then click on the “+” icon to unlock the application. This screen performs all the basic functions of a note application, until the note title is entered, which matches a passcode. After that, the chat list will open, as when entering a passcode in the regular version of Partisan Telegram.  

<u>_Pros:_</u> You can use not only digital passcodes, but also alphanumeric passwords of any length.

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/Note.png)

**Loading** \- the passcode entry screen is masked as a loading screen. This masking screen is located in the "Advanced Screens" section.

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/AdvancedScreens.jpg)

To unlock Partisan Telegram, you need to click on different parts of the screen that correspond to the location of the numbers in the given passcode on the numeric keypad.

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/LoadingTutorial.jpg)

You must remember the location of the corresponding buttons. The numbers on the passcode entry screen will only be displayed when you first set up a passcode. When you actually unlock the app, only a white screen with the inscription "Loading" will be displayed. 

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/Loading.jpg)

<u>_Pros:_</u> Compatible with masking for very different applications. The loading screen will look logical with different names and icons.  
_<u>Cons:</u>_ It can be difficult to figure out how to enter a passcode; only numeric passcodes are available. After choosing a lock screen, you can immediately start building the application or change some settings.  

### Change settings:  

After selecting a passcode input screen, the bot will select a random icon, name and other settings for the application. Check these settings. If the settings are suitable for you, you can agree with them and start building the masked application by clicking on the "Start Build" button. If you want to customize the application in detail according to your choice, click on the "Customize All Settings" button.  

**Change name/Change icon:** If you don't want to delve into all the application settings and want to change only the name or icon, click the corresponding buttons.

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/ChangeNameAndIconOnly.jpg)

Customize all settings: To change all or some of the application settings, click the "Customize All Settings" button. The bot will step by step offer to change the application settings or leave the current value:

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/CustomizeAllSettings.jpg)

**Application Name** – Write and submit a new application name. The application name can be of any length, but preferably no more than 12 characters.  

**ApplicationId** of the application – select applicationId from the suggested options. You can enter the applicationId value yourself by clicking the “Enter” button or leave the current value. You can read more about what applicationId is and what restrictions exist for it [here](http://developer.android.com/build/configure-app-module?hl=ru#set-application-id).  

On the one hand, if you want to mask Partisan Telegram as another existing application, then copy the applicationId of this application. You can see it, for example, in the system settings of the application under which you decided to mask Partisan Telegram. On the other hand, if an application with the same applicationId is already on your phone, you will not be able to install Partisan Telegram with the same identifier. You will need to either delete this application or build Partisan Telegram with a different applicationId.  

The ApplicationId will remain unchanged for the masked app after updates. If you want to change it, you will need to build a new app and transfer the data to it.  

  
![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/AppId.jpg)

**Application Icon** – Upload the image you want to use as the application icon. You can upload the image as an image or as an uncompressed file. It is preferable that the image is square. The icon image can contain transparent parts or be completely transparent.  

**Application version name** – enter and submit the application version name or leave the current value. The version name can only consist of numbers, Latin letters and punctuation marks. It is displayed in the application settings. 

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/VersionName.jpg)

**Application version code** – enter and send the application version code or leave the current value. The application version code can only be a positive integer greater than 0 and less than 1,000,000,000. The application version code is often not visible in the application settings, but can be viewed using special software analysis programs. We recommend leaving the version code that our bot randomly selected. But you can enter a different number at your discretion. When updating the masked application, the version code will automatically increase by one so that it is impossible to install the old version of the application over the new version.  

**Primary color of the application** – click on the button with the icon of the desired color or on the “System color” button. If you select the system color, the application design will be synchronized with the Android color settings. For example, the color you choose will be used for notification icons and buttons on the passcode entry screen. 

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/PrimaryColor.jpg)

**Notification text** – write and send the notification text that will be displayed at the top of the screen when you receive a new message. In the regular Partisan Telegram, the notifications display the message text, but in the masked version, the same message that you specify will always appear. This is necessary for masking. You can write something universal, suitable for any application. For example, "Update available!"  

**Notification Icon** – Upload the icon as an uncompressed file or leave the current value. The icon you upload must have a transparent background. If you upload a regular image without a transparent background, the icon will look like a square of a certain color.  

**Permissions** **that will be available to the application** – select the permissions that you want for your application. Permissions determine what phone functions the application will be able to access. 

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/Permissions.png)

By default, the bot has the most popular and frequently used options enabled. This is done to keep the app easy to use and to make it look as unsuspicious as possible.  

For example, if the calculator settings have permission for "SMS", this may raise questions. Disabling such permissions at the setup stage will exclude them from the list of system settings, and you will not be able to enable them later.  

However, it is important to understand:  

*   Disabling some options reduces the suspiciousness of the masked application, but can make it difficult to use Partisan Telegram. For example, without access to the camera, you will not be able to take and send photos.  
    
*   If the permissions you select remain enabled, you can manage them in your phone settings.  
    
*   If you disable certain permissions at this stage, they will disappear from the list of Partisan Telegram system settings and will not be able to be enabled later.  
    
*   Reducing the list of permissions may also cause the application to not function correctly.  
    

That is why the bot offers optimal settings by default: they are convenient and at the same time minimize the risk of attracting attention.  

#### Get source code

To get the source code of the built masked application, click the "Get Source Code" button. The bot will send an archive with the source code and you can check that the sent apk corresponds to these sources according to the instructions. You can not use the assembled apk, but download the sources and assemble the application from them yourself. It is important to note that the self-built apk will not receive updates.  

#### Cancel order

At any stage of setting up a masked application and the build queue, you can cancel the application setup and build by sending the **/cancel** command from the bot menu, except if the application is already being built. The advantage of canceling is that you can immediately change the application parameters if you made a mistake, rather than waiting for the build to finish and changing the parameters again. Moreover, the priority of the rebuild will be lower.  

#### Order status

At any stage of setting up a masked application, you can view the status of your order by sending the **/status** command from the bot menu. If your order is in the queue, you can use this command to view your position in the queue.  

#### Clearing messages

After building the masked app, the bot messages will be automatically cleared after 24 hours. Clicking the "Clear messages" button will immediately delete the bot messages.  

## Installation

If you plan to transfer data from Partisan Telegram, including accounts, secret chats and groups, it is important to download and install the masked Partisan Telegram directly from the bot. To do this, click on the apk file received **directly in the @MaskedPtgBot bot** and confirm the installation. Please note that a fake passcode should **NOT be** activated at this point.  

If you don't need to transfer data, you can download the file from the bot, save it to your Downloads folder and install it from there. When you first launch the masked app, the masked screen will not be displayed. To activate it, you need to set a passcode.

### Data transfer  

**Please note:** not all settings of the regular versions of Partisan Telegram are available in the masked application. For example, passwordless mode and fingerprint login are not available in the masked version. And in the "Calculator" and "Loading" masking options, the passcode can only consist of numbers.  

After downloading and installing the apk file from the bot, click the "Done" button.

A window will appear with the message "Other PTelegram Version Detected", offering to transfer data to the new application. Click "OK".  

Next, the application will prepare the files for transfer. Click the "Copy Files to Another PTelegram Version" button and wait for the process to complete. After that, check whether all the data has been transferred to the new application and delete the old version.  

## Update  

When the next update is released, a “Request update” button will appear in the side menu of the application. 

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/UpdateNotification.png)

Clicking this button will display a warning that the masked application will send an update request to the bot. 

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/UpdateConfirmation.jpg)

Click the "OK" button, after which a chat with a bot will appear, to which the application will automatically send a file with a request for an update. 

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/UpdateFile.jpg)

Wait for the bot to send you a message with the apk file to install the update. This can take from a couple of minutes to a few hours. Then click the "Download Now" button at the bottom of the app. Once the update is downloaded, click the "Update Now" button. 

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/masked/en/UpdateNow.jpg)

The application may ask for permission to install files with the apk extension. Grant permission via the menu that appears on the screen.  

**Important!** To update the application, you must use only the update button. If you manually launch the bot, select the same settings as when you first installed it, and build the application, you will not be able to install it as an update.