## Why do I need PTelegram?

PTelegram will help hide data from an intruder or send a message in case of login with a fake passcode.

## How does PTelegram help in hiding data?

PTelegram functionality is based on passcodes. The original Telegram also can protect the application with a passcode. Our modification allows you to additionally set up fake passcodes. In day-to-day use, the main passcode must be entered. If an intruder tries to unlock the app, you will need to tell him/her a fake passcode, then PTelegram will be unlocked with the configured actions.

## Can an intruder understand that the app is not original?

A technical expert will be able to figure out that the app is modified, an ordinary security officer won't. We try to disguise the application as much as possible as the original Telegram.

## What happens if an intruder changes or removes the passcode in the app? Will he be able to find out that it is a partisan Telegram, or bypass the restrictions imposed by a fake passcode?

There is no way for an intruder to know that it is a partisan Telegram or to bypass the restrictions. Changes in such a case will only be reflected in the fake passcode, not in the original one.

## I can't get the code to log into the application. What to do?
Partisan Telegram does not send SMS with a login code. Therefore, you must log into the official Telegram application and after that get the code to enter Partisan Telegram using it.

If the code does not arrive in the official application, you must wait 24 hours. After that, try again and the code will come.

## I can't install the app, what should I do?

Ьake sure that the original Telegram app has been removed. You may also have a second space or similar application installed to clone and hide Telegram (knox secured folder, etc.). If this is the case, it will need to be removed from those apps as well. In some phone models, you will have to remove the second space for the app to install. If you have third-party clients (Telegram X, BGram, Telegraph, etc.) installed, there is NO need to uninstall them.

Try to save the apk file in downloads and run from there. In previous versions of the app, this was a prerequisite when upgrading. At this point, the app should update correctly without being saved in downloads.

Check that there is enough free space on your phone. If necessary, remove unnecessary applications or files to free up space.

In some cases, disabling and resetting Play Store (Google Play) may help.

If you are unable to install the app after trying the above steps, please contact the Cyber Partisans support bot at https://t.me/partisan_telegram_bot.

## Can I expect all the functions of the app to work correctly?

No, but we make every effort to find bugs and test each version before release. We recommend that you check the features you are interested in beforehand.

## How can I be sure that the app does not steal my data or do other wrong things?

The source code of the application is in the public domain, you can view it yourself and make sure it is correct or ask a programmer friend with appropriate expertise.

## I trust the source code, but how can I make sure the apk matches it?

1. You can use the reproducible assembly instructions on the official Telegram website: https://core.telegram.org/reproducible-builds.
2. We assemble using GitHub actions, the launches of which you can see at: https://github.com/wrwrabbit/Partisan-Telegram-Android/actions. During the build, the hash of the assembled application is output. You can compare it with the hash of the published apk on the Cyberpartisan channel to make sure it matches the source code on GitHub. This method is less reliable, but simpler than the first one.

## No fake passcodes are visible in the passcode settings, and the interface there is no different from the original application?

When you go into the passcode settings, you must enter a passcode. To access all settings, you need to enter the main passcode. If you enter a fake passcode, the partisan settings will be hidden. This is done so that an intruder without knowledge of the main passcode cannot see the differences from the original application. If you forget the main passcode, you will have to reinstall the application.

## How do I know the version of PTelegram?

If the version is lower than 2.3.3, you won't be able to check it. Starting from version 2.3.3, you will be able to check the version at the bottom of the application's settings, next to the version of the original application. The version will not be displayed if the login has been made with a fake passcode.

## How can I allow screenshots (screen shots) in the application?
To allow screenshots, go to Settings > Privacy and Security > Passcode Lock and enable the "App Content in Task Switcher" option. After that, you will be able to take screenshots, but the contents of the application will be visible when switching tasks (in the list of open applications), which will slightly reduce your security. Therefore, we recommend turning this option off when it is no longer needed.

## Why is the PTelegram version displayed in the settings? This makes the application's masking useless and lets an intruder know there's a modification in front of it.

The PTelegram version will be displayed only if the login was made with a valid passcode. If the login was made with a fake passcode, the version will be hidden. If necessary, it can be hidden in the [Partisan Settings](https://github.com/wrwrabbit/Partisan-Telegram-Android-wiki/wiki/Functionality#Partisan-Settings). 

## Why does the app show user IDs? Can I be deanonymized on it?
User IDs are not secret information. Yes, they are not displayed in the original application, but they can be seen in third-party applications. Police use such applications to deanonymize users. Therefore, knowing the user's id can make it easier to deanonymize it, but the partisan telegram itself does not simplify this task. If necessary, the id display can be hidden in the [Partisan Settings](https://github.com/wrwrabbit/Partisan-Telegram-Android-wiki/wiki/Functionality#Partisan-Settings).

## I have a suggestion to improve the app, where can I write about it?

Have a look at the suggestions created here: https://github.com/wrwrabbit/Partisan-Telegram-Android/issues. Maybe someone has already proposed the idea. If not, create a new issue there too. Alternatively, you can write your suggestion to the Cyber-Partisan support bot - https://t.me/partisan_telegram_bot.

## I found a bug in an application, where should I report it?

If the found bug is a vulnerability (helps an intruder to understand that the application is modified or allows unauthorized access to user data), report it to the tech support bot from Cyberpartisan - https://t.me/partisan_telegram_bot. Do not create a new issue, as it is publicly available, and intruders can exploit it before we post a fix. If the bug found is not a vulnerability, it is best to create a new issue [here](https://github.com/wrwrabbit/Partisan-Telegram-Android/issues/new).

## I'm about to go to a protest. How do I better configure the application?

Configure the passcode in the app. Turn off unlocking your phone and Telegram with your fingerprint. Set a minimum auto-lock time. Disable screenshots, this will hide the contents of the app in the list of open apps. Enable Brute Force Protection. Check that all accounts have two-factor authentication. Sign out of those accounts that you don't need on the protest. Once you have done this, set up passcode. Assess the situations that you can get into and set up a separate passcode for each of them. Let's look at some typical situations.

**Arrest.** Configure the deletion of information that should not fall into the hands of an intruder. Set up an exit from the protest accounts, but preferably leave one clean account for the intruder to see. Preferably don't set up an exit from all accounts, as this can be suspicious. If you have only one account, set up chats for deletion. Configure other accounts to end their sessions if you have access to the phone number the account is registered to. Set up sending messages via Telegram.

**Inspection by the police.** If you think you are more likely to be arrested during a search, it makes sense to use the passcode for arrest. If you think you are more likely to be released, it's best to set up a passcode that only deletes chats and leaves the protest accounts. Clearing the cache in this situation may not be necessary.

**Remote activation.** If you get arrested, in front of your friends, they may remotely activate your passcode using a code-phrase. For such purposes, it's best to create a separate passcode. Its content may be the same as the arrest passcode, but it does not need to send a message.