# Windows Microphone Troubleshooting – Application Permission Issue

## 1. Incident Overview
A Marketing department employee reported that her headset microphone was not working during Meetly calls. The Windows Voice Recorder application also failed to capture audio.

The headset worked correctly when connected to her mobile phone.

## 2. Reported Symptoms
- Other participants could not hear the user during Meetly calls.
- Windows Voice Recorder could not capture audio.
- The headset worked correctly on a mobile phone.
- The user had recently modified application permissions in Windows.

## 3. Investigation
Identified Windows microphone privacy permissions as a possible cause because multiple applications were unable to access the microphone.

Inspected the Windows microphone privacy settings.

## 4. Root Cause
Microphone access was disabled in Windows Privacy Settings, preventing the system and applications from accessing the microphone.

## 5. Corrective Action
- Opened Windows Privacy Settings.
- Enabled microphone access for the system and applications.
- Confirmed that microphone access was enabled in Meetly.
- Checked the microphone input indicator and confirmed that it responded when the user spoke.

## 6. Verification
Confirmed that the microphone was enabled in Meetly and that the input-level indicator moved when the user spoke, demonstrating that audio was being detected.

## 7. Technical Skills Demonstrated
- Windows privacy settings management.
- Microphone troubleshooting.
- Application permission management.
- Audio input verification.
- User support and communication.

## 8. Lessons Learned
When a microphone fails across multiple applications, investigate operating-system-level permissions before assuming that the headset or individual application is faulty.

Windows privacy settings can prevent applications from accessing hardware even when the device itself is functioning correctly.
