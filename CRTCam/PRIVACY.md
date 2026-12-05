# Privacy Policy — CRT Retro Cam

**Last updated: 5 December 2026**

## The short version

CRT Retro Cam collects nothing and has no servers of its own. Your photos stay on your device until you
export one yourself, and editing them, the background blur included, happens on your device. The
app downloads a news file from this website and sends nothing about you
with it. Purchases go through Apple's App Store or Google Play. There are no ads, no analytics, no
accounts and no tracking. The one place that asks for personal data is this website's form for the
Android beta test: your e-mail address, for the invitation (see below).

## The camera

CRT Retro Cam needs the camera to take photos and to measure a screen's flicker. It asks for camera access
when you allow it, in the guide on first start or later in the app. The live picture is processed on
your device only: when CRT Retro Cam detects a screen's refresh rate, it reads the brightness of the
picture over a few seconds and keeps nothing of it. Nothing from the camera is recorded or sent
anywhere unless you take a photo.

CRT Retro Cam never asks for your location, so its photos carry no location.

## Your photos

Photos you take are kept in CRT Retro Cam's own private storage on your device, together with a small
file per photo that records when it was taken, the camera and lens, the refresh rate and the
shutter settings it used, whether you marked it as a favourite, and the edits you made. An edited
version is kept there as a separate file; the original is never changed. They do not go to your
photo library, to iCloud Photos or anywhere else until you export them.

With Premium, you export a photo only by choosing to:

- **Save to Photos** adds it to your photo library. CRT Retro Cam asks for permission to add photos in
  the guide or the first time you save one; it can only add photos and cannot see your library.
- **AirDrop & share** hands it to the system share sheet, and it goes only where you send it, for
  example via AirDrop, Messages or Mail.

Without Premium, photos cannot leave the app.

What you save or share is a copy. It carries what the camera writes into every photo (when it was
taken, the phone's model and the exposure) plus, from CRT Retro Cam, the refresh rate the photo
was synced to, its shutter speed, and the app's name and version, for example "CRT Retro Cam:
synced to 59.940 Hz, exposure 1/60 s". It never carries a location, the names of your saved
screens or anything else about you. The photo in CRT Retro Cam's own storage stays as it is.

Deleting a photo in CRT Retro Cam removes it and its edited versions from the app's storage. Deleting the app removes all of its
photos that you have not exported.

## Editing

The photo editor works on your device only, and filters and adjustments are rendered there. The
background blur (Bokeh, a beta on iPhones with iOS 17 or later) estimates the photo's depth with a
model built into the app, Depth Anything V2 Small in Apple's Core ML format, and finds the TV with
Apple's Vision framework. Nothing is uploaded or downloaded for it. The depth and outline it finds
are not stored; only the blurred photo is, if you keep it with **Done**.

## What else CRT Retro Cam stores on your device

- **Saved screens:** the screens you saved, each with the name you gave it, its refresh rate,
  shutter setting and lens, and which one you used last.
- **Preferences:** the refresh rate to start with, whether the controls are folded, the viewfinder
  grid and the other switches in Settings, whether you have seen the guide, the photo count and
  your answer for the rating card, and which cards you deleted from the Start tab.
- **A technical log:** each session writes a log of what the camera and the app did (the camera and
  format used, exposures, refresh rates measured, edits made and how long they took, news downloads, links opened, errors), used to fix
  problems. It contains no pictures and no personal information, stays on your device, and only the
  newest 20 sessions are kept.
- **Premium status:** whether Premium is active, derived from the purchase information Apple's
  StoreKit provides on your device.
- **News:** the last copy of the news file, so the Start tab can show the news offline.

If iCloud Backup is on, this data may be included in your own device backup, which only you can
reach. It is never sent to us.

## Network

CRT Retro Cam connects to the internet for the news on its Start tab, for in-app purchases, and for
web pages you open from it.

**News.** The Start tab shows news about the app from one file on this website,
https://christiandeckert.github.io/AppStore/CRTCam/news.json. CRT Retro Cam downloads it when the app
starts, whenever you return to the app, and when you pull down on the Start tab to refresh. The download is a plain HTTPS request for a file that is the same for everyone. The app
sends no identifier, no cookie and no information about you, your device or your photos with it,
only what any HTTPS request carries: your IP address and a generic user agent. The last copy is
kept on your device, so the Start tab shows the news offline too.

News items can have pictures. CRT Retro Cam loads each one the same way, from this website or, if
the news file names one, from another HTTPS address, whose host then receives that request instead.

This website is hosted on GitHub Pages, so GitHub receives these requests and may record them in
its server logs, as it does for every visit to this website. Those logs are GitHub's; we do not
receive them. GitHub's privacy statement applies:
https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement

**Purchases.** Buying Premium, restoring it and checking whether it is active go through Apple's
App Store with StoreKit, Apple's purchase framework. Apple processes the payment and keeps the
purchase record under your Apple Account; CRT Retro Cam receives no payment details, name or e-mail
address, only whether Premium is active. Apple's privacy policy applies:
https://www.apple.com/legal/privacy/

**Web pages.** Web links in the app, such as the links in the news and the Support links on its
cards, open in the in-app browser: Safari View Controller on iPhone, Custom Tabs on Android. CRT
Retro Cam does not see what you do there. What those pages do is governed by the sites that run
them and their privacy policies.

**Rating.** After 10 photos, the Start tab offers to rate CRT Retro Cam. If you tap **Rate it**, the
app asks the system to show its rating dialog: Apple's App Store review prompt on iPhone, Google
Play's In-App Review on Android. The system decides whether the dialog appears, and your rating goes
to Apple or Google. CRT Retro Cam receives nothing from it, not even whether you rated.

CRT Retro Cam has no analytics, no crash reporting of its own, no advertising and no tracking.
Apart from the connections above, everything works offline.

## Android

On Android, CRT Retro Cam works the same way, with these differences:

- **Purchases** go through Google Play Billing. Google processes the payment and keeps the purchase
  record under your Google Account. CRT Retro Cam reads that record on your device only to tell
  whether Premium is active, and receives no payment details, name or e-mail address. Google's
  privacy policy applies: https://policies.google.com/privacy
- **News:** the app downloads the same news file, in the same way, as on iPhone.
- **Save to gallery** adds a photo to the Pictures/CRT Retro Cam folder through Android's media
  store. This needs no storage permission, and the app cannot see your other photos.
- **Sharing** hands a photo to Android's share sheet, for example for Quick Share.
- **Web pages** open in Custom Tabs, which uses your default browser. The rating card appears only
  when the app was installed from Google Play.

## Android beta test applications

Before CRT Retro Cam can be published on Google Play, Google requires a closed test with testers.
The form in the beta section of this website collects them. It is part of the website, not of the
app.

- **What is sent:** the e-mail address of your Google account, your phone model if you enter it,
  your agreement, and the language of the page.
- **How:** the form goes to FormSubmit (formsubmit.co), a service that passes it on to the developer
  by e-mail. FormSubmit keeps submissions for 30 days. Its privacy policy applies:
  https://formsubmit.co/privacy.pdf
- **What for:** only to add your address to the closed test in Google Play and to write to you
  about the test. It is not passed on to anyone else and not used for anything else.
- **How long:** your application is deleted when the test ends, or earlier if you ask. Google Play
  handles your part in the test under Google's privacy policy: https://policies.google.com/privacy
- **Your rights:** you can ask what is stored about you, have it corrected or deleted, and withdraw
  your agreement at any time, by e-mail to deckert.christian@icloud.com.

## Data collection

None. CRT Retro Cam has no account, no sign-in, no analytics, no advertising and no tracking, and it does
not share data with data brokers. Downloading the news sends no data about you. Purchase records
are held by Apple or Google; the app stores only whether Premium is active. Its App Store privacy
declaration is "Data Not Collected".

## Children

CRT Retro Cam collects nothing from anyone, of any age.

## Changes

If this policy ever changes, the updated version will be published at this address with a new
"last updated" date.

## Contact

Questions about this policy: open an issue at https://github.com/ChristianDeckert/AppStore/issues.
