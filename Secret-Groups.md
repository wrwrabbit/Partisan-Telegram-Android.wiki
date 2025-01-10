#   Secret Groups

Secret groups in Partisan Telegram is an experimental feature designed to provide greater privacy for conversations. Currently, this feature is currently in public testing. Since this is an experimental feature, we do not guarantee its support in its current form, so it is important to keep in mind that a secret group created today may be changed or stop working in the future as a result of our updates.  

Secret groups combine the features of regular secret chats, but are adapted for communication with several participants:  

*   **End-to-end encryption**: messages are encrypted between you and the other members and are not available even to Telegram server administrators, unlike messages from regular group chats.  
    
*   **Keeping your conversations on one device only**: They only stay on the device you used to join the secret group. In other words, if someone logs into your account from another device or exports your account history, they won't see your messages from the secret group.  
    

In essence, secret groups are an extended version of secret chats that allow you to communicate securely with multiple people at once.  

  

### What is important to know before creating a secret group:

*   A secret group is only possible between users of **Partisan Telegram on Android**. If at least one of the participants plans to join it from another device, the group will not be created.  
    
*   If at least one of the participants declines the invitation or deletes the group before it is initialized, the group will not be created.  
    
*   To successfully create secret groups, it is important that **the accounts of all group members are familiar with each other**. This means that they must have personal chats, secret chats, or they must be saved in contacts, be in common public or private chats. We recommend that all members message each other or at least view each other’s profiles before creating a secret group.  
    
*   If you sign in from another device or app, or sign out and sign back in on your current device, **the secret group will no longer be available**. However, it will still be available to other users, as will all your undeleted messages.
    
*   **The maximum number of members is 5**, including the group owner. This number may increase in the future.
*   If you use Partisan Telegram from several devices, the secret group **will be available only on one device**, as well as secret chats.
    
*   **At the moment, not all the functionality of secret groups has been implemented**. In addition, the existing functionality may work unstably or incorrectly. If stability is important to you, we recommend waiting for the full release.  
    
*   Members accept or decline the invitation. At the moment, the group owner will not know which members have declined or ignored the invitation. This action can be dangerous if you accept an invitation to join the group from a user you do not know, as they will know that you are using Partisan Telegram.  
    
*   **Secret groups are not suitable for transferring large files**, as when sending a file in a group of 5 people, it will be transferred to each of the 4 members separately, which results in 4 times more traffic usage than regular chats.  
    
*   Do not create several secret chats in a row, as this may lead to a temporary block from Telegram. To avoid such problems, follow this rule: **take a break of at least 15 minutes between creating secret groups**.  
    

  

### Possible problems when creating secret groups

*   Fake passcode: a secret group will not be created if a fake passcode activated.  
    
*   Another device accepted the secret chat: if you receive an invitation to join a secret group not through Partisan Telegram.  
    
*   Secret groups are disabled: to use secret groups, you must enable secret groups in the "Partisan Settings" section.  
    

  

### How to choose a device to receive secret chats and groups in Telegram?

In the application settings, you can choose which devices will receive secret groups. We strongly recommend doing this for successful group initialization.  
  

_**How to set up**_: Open "Settings", then select "Devices". Click on one of the devices you are logged in from and turn off "Accept secret chats" for other devices where Partisan Telegram is not installed.  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/secret_groups/en/Device.jpg)

## How to create

1\. Enable secret groups in the Partisan Settings  

How to enable: Settings → Privacy and Security → Passcode Lock → Partisan Settings → Enable Secret Groups  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/secret_groups/en/PartisanSettings.jpg)

2\. On the main page with the list of chats, click on the "Pencil" icon  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/secret_groups/en/CreationPencil.jpg)

3\. Click "New Secret Group"

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/secret_groups/en/CreationButton.jpg)

4\. Select the accounts you want to invite to the group.

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/secret_groups/en/CreationContacts.jpg)

To do this, you need to enter names, @usernames in the search bar or add users from the contact list. Remember, for a successful secret group creation, it is important that all chat members' accounts have previously contacted each other.  

5\. After all members accept the invitation to join the group, the secret group will be created.  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/secret_groups/en/DialogList.jpg)

_**Tip**_: If you create several secret groups in a row, an error may occur. It is recommended to pause between creating groups to avoid this.  

### Encryption keys

Encryption keys in secret chats and groups are used to encrypt messages so that only you and your conversation partners can read them.  

If the keys match, this means that there is no third party between the members, and only the members have access to the messages. Even Telegram servers cannot access these messages.  

_**How to check**_:

1.  Open a secret group and click on its name to display a list of members.  
    
2.  Select a member from the list and go to their profile.  
    
3.  Find the "Encryption Key" option and compare the keys with this member. They should match.  
    
4.  Repeat the check with each chat member. Remember that each pair of members uses a unique encryption key.  
    

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/secret_groups/en/EncryptionKey.png)

  

  

### Secret group security features

1\. When a fake passcode is activated, secret groups in Partisan Telegram are hidden by default.  
2\. In the fake passcode settings, you can also configure the deletion of a secret group when a fake passcode is activated. You can read more about how to configure it here.  

_**How to set up**_: Settings → Privacy and Security → Passcode Lock → Fake Passcode → Tap the desired account → Chats to remove/ Hide → Select the desired chat → Delete.  

  

### In the future, we plan to add options such as:

*   adding new members to a created group after it has been created;
*   changing the group name;
*   increasing the limit of members.