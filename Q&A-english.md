## Why do I need PTelegram?

Partisan Telegram is a modified version of Telegram designed to improve your security. It lets you hide selected chats, subscriptions, contacts, accounts, and other sensitive information that should not be exposed if someone gains access to your device. These features help you stay in touch safely and keep reading independent media even under dictatorship or military occupation.

## How does PTelegram help in hiding data?

Partisan Telegram offers additional security features compared to original Telegram. For example, there is a fake passcode feature for emergency situations.

While the original Telegram also allows you to protect app access with a passcode, Partisan Telegram lets you set a fake passcodes in addition to your regular one.

If you are forced to give access to the messenger, you can share a fake passcode. Beforehand, you define what should happen when this passcode is used. For example, the app can hide or remove specific chats, channels, or even entire accounts. This ensures that sensitive information stays hidden. You can learn more about this feature [here](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Functionality).

![alt](https://github.com/wrwrabbit/Partisan-Telegram-Android/raw/wiki_images/wiki_images/Readme.jpg)

Partisan Telegram also includes other data-hiding features:
* [renaming chats and channels](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Functionality#changing-the-name-of-a-chat-or-channel);
* [disabling chat and channel avatars](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Functionality#deactivating-a-chat-or-channel-avatar);
* [deleting messages immediately after reading](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Functionality#self-destructing-messages);
* [clearing search history](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Functionality#clear-search-history):
* and other privacy-related options.

## Can an attacker understand that the app is not original?

A digital forensics specialist can identify that the app has been modified. An ordinary police officer will not find obvious differences during a standard device check. We do our best to make the app look like the original Telegram, but it’s impossible to make it completely indistinguishable. So, don't expect Partisan Telegram to be 100% unidentifiable. You should treat masking of Partisan Telegram Masking as protection primarily in emergency situations when you need to show the messenger for a quick inspection under pressure.

## Partisan Telegram has become the same as the original Telegram. What should I do?
You most likely unlocked the app using a fake passcode. In this mode, PTelegram masks itself as the original Telegram and activates emergency behavior. The app assumes that someone else has accessed it against your will, so it hides all Partisan-specific settings and menus.

To return to normal mode, lock the app and unlock it again using your real passcode.

Keep in mind that after you unlock the app with a fake passcode, any changes you make in the “Passcode” menu apply to that fake passcode — not to the original one.

For example, if you deleted your passcode, this won't help you return to the previous mode with "Partisan" settings. In this case, you'll need to create a new passcode different from the original one, lock the app, and then enter the original passcode when logging into the messenger.

## I’m trying to log in, but I don’t receive the SMS code. What should I do?
Partisan Telegram does not send login codes via SMS. Therefore, you must first log in to the official Telegram application and enter the code that will be sent via SMS message. Then sign in to the same account using Partisan Telegram. The login code will arrive as a message inside the official Telegram app.

If the code does not arrive in the official app, wait 24 hours. After that, Telegram will start sending codes.

## Why does the PTelegram app icon look different from the original one?
You can download the official Telegram app for Android either from [Telegram’s website](https://telegram.org/android) or from the Google Play Store. The app icon differs depending on where you get it.

PTelegram mirrors this behavior and supports two disguise modes that match those two official versions.

If you installed PTelegram and noticed that its icon looks different from the Telegram app currently or previously on your phone, you most likely installed a build that mimics a different Telegram version than the one you used before.

For example, starting with version 3.0.12, we began recommending that users disguise PTelegram as the version distributed from Telegram’s official website, because this makes the app harder to distinguish from the original during device inspection.

For more details about the differences between disguise modes, see the documentation below.

## What is the difference between PTelegram builds with different disguise modes?
There are currently three PTelegram builds with different disguise modes. They offer identical features and functionality, but differ in installation behavior, icons, and how the system lists them among installed apps.

1. [Disguised as the Telegram version from the official website](https://github.com/wrwrabbit/Partisan-Telegram-Android/releases/latest/download/PTelegram.apk).

In this build, PTelegram uses the same icon as Telegram downloaded from the [official website](https://telegram.org/android).

Google Play does not show Telegram as an installed app, just as it wouldn’t if you had actually installed Telegram from the website.

If someone questions why Telegram does not appear in Google Play’s installed apps list, you can plausibly explain that you downloaded it directly from Telegram’s website.

Since version 3.0.12, we recommend this disguise mode because it makes the app harder to distinguish from the original during device inspection.

2. [Disguised as the Telegram version from Google Play](https://github.com/wrwrabbit/Partisan-Telegram-Android/releases/latest/download/PTelegram_GooglePlay.apk).

With this build, Google Play shows Telegram as if you installed the original app from the store. The app icon matches the one used by the Google Play version.

3. [Disguised as another smartphone app](https://youtu.be/YueD1iH8SoQ).

This build lets you choose any app to imitate (for example, Calculator, Notes, Calendar, etc.).

Your phone’s app list displays the selected app name and icon instead of Partisan Telegram. You can configure and obtain this version through the bot [@MaskedPtgBot](https://t.me/MaskedPtgBot).

## The app does not install. What should I do?

The most common cause is a conflict with an existing Telegram installation. PTelegram conflicts with whichever Telegram version it mimics.

So if installation fails, first try installing an APK with a different disguise mode.
For example, if [PTelegram_GooglePlay.apk](https://github.com/wrwrabbit/Partisan-Telegram-Android/releases/latest/download/PTelegram_GooglePlay.apk) fails (disguised as the Google Play version), try installing [PTelegram.apk](https://github.com/wrwrabbit/Partisan-Telegram-Android/releases/latest/download/PTelegram.apk) (disguised as the website version).

See the documentation [here](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Q&A-english#what-is-the-difference-between-ptelegram-builds-with-different-disguise-modes) for more details about the differences between versions.

If none of the APK files install, remove the official Telegram client and try installing PTelegram again.

If you use a "second space" or an app that clones or hides Telegram (such as Knox Secure Folder), remove the original Telegram there as well. On some devices, you may need to delete the app that creates the “second space” entirely to install Partisan Telegram. You do not need to uninstall third-party Telegram clients such as Telegram X, BGram, or Telegraph.

Additional steps that also may help:
* save the APK file to the Downloads folder and install it from there;
* make sure your phone has enough free storage;
* disable Google Play and clear its data.

If installation still fails, contact Cyber Partisans support:

https://t.me/partisan_telegram_bot

## How can I be sure that the app does not steal my data or do anything malicious?

The app’s source code is publicly available. You can review it yourself or ask an independent developer with the appropriate expertise to audit it for you.

## How can I verify that the published source code matches the distributed app?

You can use Telegram’s official reproducible build instructions:

https://core.telegram.org/reproducible-builds.

## How can I check the installed PTelegram version?

You can find the PTelegram version at the bottom of the Settings menu. The app hides this information if the messenger is unlocked using a fake passcode.

## Why does the PTelegram version appear in Settings? Doesn’t that break the disguise?

The app shows the PTelegram version only when you unlock it with your real passcode. If necessary, you can hide this entry manually in the [Partisan Settings](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Functionality#Partisan-Settings). 

## I can’t take screenshots in PTelegram. How do I enable this option?
By default, PTelegram blocks screenshots. To allow them, go to:

Settings → Privacy and Security → Passcode Lock 

Enter your real passcode and enable “App Content in Task Switcher" option.

## Why does the app display user IDs? How can I hide this information?
User IDs are not confidential information. While the mobile Telegram app hides them by default, the official desktop client allows to display them. This information is sometimes necessary for administrators of bots and channels.

When you unlock PTelegram with a fake passcode, the app hides user IDs automatically and looks like the original Telegram. You can also disable user IDs manually in the [Partisan settings](http://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Functionality#Partisan-Settings).

## I have an idea to improve the app. Where can I send it?

Check existing suggestions here:
https://github.com/wrwrabbit/Partisan-Telegram-Android/issues

If no similar proposal exists, open a new issue. Alternatively, you can send your suggestion to the support bot:

https://t.me/partisan_telegram_bot

## I found a bug. Where should I report it?

If the bug is a security vulnerability (for example, it reveals that the app is modified or allows unauthorized access to user data), report it via the support bot:

https://t.me/partisan_telegram_bot

Do not create a new issue, as it is publicly available, and intruders can exploit it before we release a fix.

If the bug is not a vulnerability, report it by opening a new GitHub issue [here](https://github.com/wrwrabbit/Partisan-Telegram-Android/issues/new).
