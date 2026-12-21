# Privacy Policy — DPS Calculator

**Last updated: 17 December 2026**

This policy covers DPS Calculator for iPhone and for Android.

## The short version

We collect nothing and have no servers of our own. Your inputs, builds and settings stay on your
device. The stats scan reads the camera or a screenshot on your device and keeps no image. On
Android, the stats scan uses Google's ML Kit, which sends Google technical usage metrics about
itself — never your pictures or the recognised text (see "Google ML Kit on Android"). The Map tab
shows a third-party website, division2map.com, which has its own privacy policy. There are no ads,
no analytics of our own, no accounts and no tracking. The one place that involves personal data is the
Android beta test: when you join its Google Group, the developer sees your e-mail address (see
"Android beta test").

## Data on your device

DPS Calculator stores your builds — for each of up to four build slots, the values you entered
from the Weapon Stats page, the gun you picked, the talents, gear sets and exotics you switched on
and the name you gave the build — and your settings — soundtrack and background video on or off,
and the last background video shown — only on your device, in the app's own storage
(UserDefaults on iPhone, SharedPreferences on Android).
The iPhone app's privacy manifest declares this use of UserDefaults with Apple's reason CA92.1:
data that only the app itself reads and writes.

If iCloud Backup (iPhone) or Android's backup to your Google account is on, this data may be
included in your own device backup, which only you can reach. It is never sent to us. Deleting
the app deletes all of it.

## The stats scan

The stats scan reads the values of the Weapon Stats page for you, from the camera or from a
screenshot.

- **Camera:** the app asks for camera access the first time you choose "Scan with the camera", and
  uses the camera only while the scanner is open. On Android, the scanner takes one photo, reads
  it and deletes it right away. You can turn the access off at any time in the system settings.
- **Screenshot:** choosing a screenshot uses the system photo picker. The app receives only the
  picture you pick and needs no access to the rest of your photo library. On Android, the app's
  temporary copy of the picture is deleted right after it has been read.
- The text is recognised on your device: on iPhone with Apple's built-in text recognition, on
  Android with Google's ML Kit, which is built into the app. No picture is stored, and no picture
  or recognised text is sent anywhere. Nothing changes until you check the values and apply them.

## Google ML Kit on Android

The Android app contains Google's ML Kit library for the text recognition of the stats scan.
According to Google, ML Kit processes pictures entirely on the device and sends neither the
pictures nor the recognised text to Google.

ML Kit does send Google technical metrics about its own use: device information (such as
manufacturer, model and system version), the app's package name and version, a per-installation
identifier that Google says is not meant to identify you or your device, performance figures
such as processing time, the settings it ran with, and error codes. It may also contact Google
servers for fixes, updated models and compatibility information. Google uses these metrics to
measure, maintain and improve ML Kit and to detect misuse. They are encrypted in transit, and
Google states that it does not pass them on to third parties. We don't receive this data, and the
app offers no setting to turn it off.

Google's privacy policy applies to this data: https://policies.google.com/privacy. Google's
description of ML Kit's data: https://developers.google.com/ml-kit/terms and
https://developers.google.com/ml-kit/android-data-disclosure.

## Build links

You can share a build as a link. The link contains the build's values itself; it is sent only
where you choose to share it, and DPS Calculator does not upload it anywhere. When you open or
paste a DPS Calculator link or a link from djtickle's calculator, the app reads the build from the
link's text on your device. Nothing is downloaded.

## The Map tab

The Map tab loads the community map website https://division2map.com inside the app. That website
is run by a third party, not by us, and links on it can lead to other websites. Like any website
you open, it receives your device's IP address, and it may use cookies and show its own consent
choices. Its own privacy policy applies when you use it. DPS Calculator does not send it your
inputs, your settings or any identifier.

## Links

Other links in the app, such as the sources on the info screen, open in Safari on iPhone and in
your default browser on Android. DPS Calculator itself does not connect to them.

## Android beta test

Before DPS Calculator can be published on Google Play, Google requires a closed test with testers.
You join it with your Google account, in two steps that the beta section of this website links to:

1. **The Google Group** dps-calculator-beta (Google Groups). Google Play lets the group's members
   into the test.
2. **The test page on Google Play**, where you become a tester and then install the app.

- **What the developer sees:** as the group's owner, the e-mail address of each member, and the
  name if the Google account shows one. Other members can't see who is in the group. Google Play
  Console gives the developer the number of testers and any feedback you send through Google Play.
- **What for:** only to run the test and, if needed, to write to you about it. Your address is not
  passed on to anyone and not used for anything else. Nobody can post to the group except the
  developer.
- **Google:** Google Groups and Google Play are run by Google, and Google's privacy policy applies
  to them: https://policies.google.com/privacy
- **Leaving:** you can leave the group (in Google Groups) and the test (on Google Play's test page)
  at any time. The group is deleted when it is no longer needed for testing.
- **Your rights:** you can ask what the developer knows about you, have it corrected or deleted,
  and object to its use, by e-mail to deckert.christian@icloud.com.

## Data collection

The app collects nothing for us. DPS Calculator has no account, no sign-in, no analytics, no crash
reporting of its own, no advertising and no tracking, and it does not share data with data brokers.
The Android beta test is described above.

- **iPhone:** the app does not send any data. Its App Store privacy declaration is "Data Not
  Collected".
- **Android:** the app sends no data to us. The only data that leaves your device is ML Kit's
  technical metrics to Google described above, which the Google Play Data safety section lists as
  collected device or other IDs and app diagnostics.

## Children

DPS Calculator collects nothing from anyone, of any age; on Android, ML Kit's technical metrics go
to Google as described above. The Map tab shows a third-party website, as described above. The
beta test is meant for adults; please don't join it if you are under 16.

## Changes

If this policy ever changes, the updated version will be published at this address with a new
"last updated" date.

## Contact

Questions about this policy: open an issue at https://github.com/ChristianDeckert/AppStore/issues,
or write to deckert.christian@icloud.com.
