Voice changing is available starting from version 4.3.0 of Partisan Telegram and is disabled by default.

  

### Important! 

  

If you want to achieve maximum anonymity, communicate only via text. This will lower the chance of deanonymization than if you disguise your voice. We cannot guarantee that a changed voice cannot be used for deanonymization.

  

## How to enable

  
1. Open "Settings" and go to "Privacy and Security".   
2. Tap "Passcode Lock" and "Partisan Settings".   
3. Tap Voice Change and turn it on.  

  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/voice_change/en/EnableVoiceChanging.png)  


## Voice change level 

By default, Aggressive Voice Changer is enabled in the app. We recommend leaving this option unchanged. If the sound is poor, first try increasing the quality, and if you're still unsatisfied, click "Generate New Parameters." Only if you can't achieve the desired sound with other methods, select "Moderate Voice Changer." Keep in mind that different quality settings can produce different sounds. For example, aggressive voice changer at high quality may sound better than moderate voice changer at low quality.  

  

A more detailed description of the quality settings can be found in the [Technical Details section](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Voice-Changing#technical-details).  

  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/voice_change/en/VoiceChangeLevel.jpg)

  

## Voice change quality

If your voice isn't clear enough, select High Quality. If you notice significant delays during calls or your battery drains quickly, select Low Quality.

  

A more detailed description of the quality settings can be found in the [Technical Details section](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Voice-Changing#technical-details).  

  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/voice_change/en/Quality.jpg)  

  

## Check Voice Changing 

After adjusting the voice modification level and setting the quality, you can check the voice changing. If the current parameters aren't suitable, you can change them at any time by clicking the ["Generate new parameters"](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Voice-Changing#generating-new-parameters) button to create a different voice sound and continue setting up.
  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/voice_change/en/CheckVoiceChanging.jpg)

  

## Generating new parameters

Parameters are generated randomly when you enable voice changing and affect how your voice will sound. If your voice sounds poor or unintelligible, click ["Generate new parameters"](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Voice-Changing#generating-new-parameters). Once clicked, new random parameters will be selected and the sound will be modified based on these parameters. Your voice may become higher or lower pitched, or a lisp may be added or removed. Please note that if a recording is currently in progress (for example, a call), generating parameters will not affect the voice being recorded.  

  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/voice_change/en/GenerateNewVoiceChangeParameters.jpg)  

  

## Enable for individual accounts  

If you have more than one account, you can disable voice changing for some of them.  

  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/voice_change/en/EnableForIndividualAccounts.jpg)  

## Enable for different message types  

You can disable voice changing for specific types of messages and calls. Please note that if a recording is currently in progress (for example, a call), switching options will not affect the voice being recorded.

  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/voice_change/en/EnableForMessageTypes.jpg)  

​​​​​​​  

  

## Voice Changed Notification

When speaking or recording a message, a voice changed notification will appear on the screen. This helps you confirm that voice changing is enabled before speaking. If you don't want this notification to appear, disable the corresponding option.  

  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/voice_change/en/ShowVoiceChangedNotification.jpg)  

  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/voice_change/en/VoiceChangedNotificationExample.jpg)  

  

  

## Works with fake passcodes  

Enable this option if you want the voice changing to work even when a fake passcode is activated. However, please note: if you have the "Voice Changed Notification" enabled, it will still appear if you enter a fake passcode.  

  

![](https://github.com/wrwrabbit/Partisan-Telegram-Android/blob/wiki_images/wiki_images/voice_change/en/WorksWithFakePasscodes.jpg)  

  

  

## Technical details

  

Aggressive voice modification implies that when comparing an audio recording with a modified voice and an audio recording with the original voice, the similarity will, on average, be no higher than the similarity between two different voices. With moderate voice modification, it is possible that the modified voice will sometimes be more similar to the original than other voices. However, even moderate voice modification will result in modern neural networks very rarely considering the modified and original voices to be the same.  

  

If aggressive voice modification is used, techniques will be used that make it difficult to restore the original sound.  

  

With aggressive modification, sounds distortion will be applied in 50% of cases at medium and high quality, and 100% of cases at low quality, adding various lisp effects. To add or remove lisp, you need to [generate new parameters](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Voice-Changing#generating-new-parameters) and [check the sound](https://github.com/wrwrabbit/Partisan-Telegram-Android/wiki/Voice-Changing#check-voice-changing).  

  

For medium and high quality, the [WORLD](https://github.com/mmorise/World) vocoder is used. The modified voice will sound similar in most situations with medium and high quality. The difference between these options lies in the algorithm for estimating the fundamental frequency of the voice. Medium quality uses DIO, which can sometimes result in a "wheezy" and unintelligible sound. High quality uses Harvest. This almost always avoids a "wheezy" and unintelligible sound, but the algorithm is quite slow, and some devices are not powerful enough to perform voice modification in real time.  

  

For low quality, a completely different approach is used. The voice is modified not with a vocoder, but by changing the frequencies after a short-time Fourier transform. This significantly speeds up the voice modification and allows it to work quickly even on older devices. Furthermore, this approach avoids the "wheezy" sound that often occurs when modifying medium-quality voices. However, at low quality, the voice changes more significantly, and the result will differ from that of medium and high quality.
