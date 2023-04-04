In October 2022, OTF [published](https://www.opentech.fund/news/an-application-and-operational-security-assessment-of-partisan-telegram/) a security audit of our app. Here we give our comments on this audit and describe how we are addressing the raised issues.

### Application Signing Key and Password in GitHub

We consider this our big mistake. Using this vulnerability, the law enforcement agents - if they are smart enough to take advantage of this - could gain access to the application by bypassing the passcode. We've done a lot of work on fixing this potential issue. We, however, decided not to force our users to manually install a new version of the app, migrate data, and uninstall the old app, as suggested in the report. Instead, we developed a tool for transferring data to the new app in order to make the update as automatic as possible for our users, and so that they would not lose secret chats and app settings in the process. In addition, we have added backup and recovery of fake passcodes to the app, to make it easier to manually transfer data to a new app.

_Implemented on: 28.11.2022_

### SMS permission

Sending SOS SMS was necessary at the moment when the Internet was turned off in Minsk during the 2020 protests. It was the only way to communicate under those conditions. However, conditions have changed in recent years and now this feature has more disadvantages than advantages. We have decided to remove it from version 3.0 of the application.

_Implemented on: 28.11.2022_

### App Disk Utilization

Following the reference to the issue, we independently checked the memory storage occupied by the app. It turned out that our app indeed takes up much more space than the official one. However, on different phone models and on different versions of Android, the storage size differed significantly for both the official Telegram app and PTG. We compared the storage occupied by the official (Google Play-originated) app, the one from telegram.org website (standalone version) and PTG on different versions of Android and got the following data:

Android 6.
Google Play version - 139 MB;
Standalone version - 161 MB;
PTG - 176 MB.

Android 11.
Google Play version - 71 MB;
Standalone version - 115 MB;
PTG - 121 MB.

We have drawn several conclusions from this. Firstly, detection by app size does not appear to be reliable; it is unlikely that law enforcement agents will rely on it to identify PTG. Secondly, the size of PTG is closer to the size of the standalone version than to the Google Play’s one. Based on this and some other security considerations, we decided to change the application ID to org.telegram.web. This plays well with the update of app signing keys in 3.0. Thus, since in the new version the PTG app is disguised as a standalone version, we consider the problem with the storage size to be solved for the most part. However, we will continue to work on reducing the size of the app in future versions. Most likely, we will abandon some third-party libraries, bringing the application size closer to the standalone version.

_Implemented on: 28.11.2022_

### Bundled Native Libraries

As mentioned above, we decided that from PTG version 3.0 our app will be disguised as the standalone version of the original Telegram. Upon further checking, it turned out that the standalone version of the Telegram app uses the same native libraries as PTG. Thus, beginning from version 3.0 of the app, this problem has also been solved.

_Implemented on: 28.11.2022_

### Application Manifest Differences

Regarding the manifest issue, we have come to the conclusion that we won’t be able to fix the manifest as suggested by Red Team Lab. The report suggested using the gmaps token from the official Telegram app. We investigated this issue and found out that the token is bound to the application package ID and to the hash of the app signing certificate. Since our signing certificate will be different in any case, we will not be able to use the token from the official Telegram app.

We do not consider this problem serious. If the law enforcement agent is experienced enough to compare our app’s manifest with the original one, then he can use a more reliable method of detection just as well. For instance, the agent could try comparing the application's signature with the original application's signature and they will never match.

Nevertheless, in Objective 1: App masking we will work with the manifest that will be generated at the build time in order to make it harder to recognize the app by its manifest.

_Implementation timeline: none_

### Unknown App Installation Setting

Since the application, starting from version 3.0, will be disguised as a Standalone version of Telegram, this problem will no longer be relevant.

_Implemented on: 28.11.2022_

### Rooted Devices, USB Debugging

The Red Team Lab report suggested some potential issues, such as Rooted Device and USB Debugging, that we should notify the user about. We plan to add security notifications similar to those that Telegram shows to check if the phone number and password are up to date. In those notifications, we will warn users of the risks such as Rooted Device, USB Debugging, lack of two-factor password, low privacy settings, and others.

_Implementation timeline: Q1 2023_

**Upd 04.04.2029**: We added security notifications similar to those that Telegram shows to check if the phone number and password are up to date. In those notifications, we warn users of the risks such as Rooted Device, USB Debugging and others.

### Missing Domain Reference

We will look into this issue in early 2023. We do not consider the issue to be serious.

_Implementation timeline: Q1 2023_

**Upd 04.04.2029**: We thoroughly checked that potential problem but did not find it. Perhaps the issue existed six months or a year ago, but now it is gone.