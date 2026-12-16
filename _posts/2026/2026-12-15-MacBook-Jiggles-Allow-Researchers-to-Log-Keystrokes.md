---
title: MacBook Jiggles Allow Researchers to Log Keystrokes
date: 2026-12-15
categories: [TECHNOLOGY]
tags: [MACBOOK,KEYSTROKES,SECURITY,RESEARCH]
---

## MacBook Jiggles Allow Researchers to Log Keystrokes

🚀 French software developer and security researcher Kimi Kuc has demonstrated an intriguing method using an open-source app called **"keytremor"**. This app utilizes the accelerometer and gyroscope found in Apple silicon MacBooks to log keystrokes. Kuc's keytremor is an independent implementation of a side-channel attack known as **BRUTUS**, which was detailed in a preprint paper released in September.

Both BRUTUS and keytremor leverage the inertial measurement units (IMUs) of Apple silicon MacBooks, which include the accelerometer and gyroscope. By employing neural networks to interpret data from the IMU, they refine predictions using language models, achieving an impressive accuracy in estimating typed characters.

Kuc explains, **"Every keystroke shakes the laptop a tiny bit, and each key shakes it a little differently because it sits at a different spot on the chassis."** The BRUTUS paper claims character-level accuracy ranging from **89.1% to 97.5%**. Kuc noted that **87.9%** of characters were recovered during typing sessions that the model had not encountered during training, thanks to a language model that cleaned up the guesses.

However, achieving this level of accuracy requires awareness of keypress timing, highlighting a significant concern raised by both Kuc and the BRUTUS team: **Sensor data should not be freely accessible to any caller.**

On macOS 26.6.2, any ordinary app, script, or package dependency can access the accelerometer and gyroscope approximately **800 times a second** without any permission prompts or alerts in Privacy & Security. Kuc also mentioned that similar results were observed on iOS 27.3. Notably, the macOS HIDIdleTime counter, which resets with every keypress, can also be accessed without user permission.

Kuc warns that while BRUTUS could potentially be weaponized for snooping, keytremor currently serves more as a proof of concept than a practical tool due to a significant limitation: it must be trained on individual users to accurately identify their keystrokes.

**"Right now, the model needs labeled typing from the same person on the same laptop, so users train it on themselves through a short typing game,"** Kuc explained. He added that a real attacker would likely not use this method.

To enhance security, Kuc has included defensive modules in the keytremor repository, such as a module that lists all processes accessing the motion sensor and a buzzer that activates the trackpad haptic motor to disrupt sensor data. However, he cautioned that he has not yet proven the effectiveness of the jammer against an attacker who retrains while it is running, so users should not rely on it just yet.

Ultimately, Kuc hopes that Apple will take these findings seriously and implement changes to how macOS manages IMUs. **"The real fix would be for macOS to put the motion sensors behind a permission prompt,"** he stated.

For more details, check out the full article: [Read full article](https://www.theregister.com/security/2026/12/15/macbook-jiggles-caught-on-sensors-let-researchers-log-keystrokes/5316780)