# DPS Calculator — Support

DPS Calculator is a damage calculator for Tom Clancy's The Division 2. Scan or enter the values
from the in-game Weapon Stats page, switch on your talents, gear sets and exotics, and see what
your weapon really does against armor and health. This page covers how the app works, common
questions, and how to reach us.

## Getting started

- Open the **Weapon Stats** page of your weapon in the game, outside of combat. Enter its values
  in the calculator, or tap **Scan stats** and point the camera at the page or pick a screenshot
  of it. You check every value the scan found before it is applied.
- Tap **Gun** to pick your weapon from 292 guns; that fills in rate of fire, magazine size and
  reload time.
- Switch on the **talents**, **gear sets** and **exotics** you use. DPS Calculator knows 70 of these
  modifiers, with data as of Year 8 Season 3 "Red Horizon". Like in the game, each gear slot holds
  one talent.
- DPS Calculator remembers your builds for the next time you open it.

## The results

- **Sustained DPS** and **burst DPS** of your weapon.
- The damage of **body, head and crit hits**, against **armor** and against **health**, **in and
  out of cover**.
- A **mixed fight** average.
- **Damage per full magazine** and the time to empty it, with your **accuracy** taken into
  account.
- **DPS over time**: how stacking talents build up and where each reload dips, over 15, 30 or 60
  seconds.
- For each number, the app explains how it is built.

## Builds

- DPS Calculator keeps **four build slots**, A to D. Tap a slot to switch to it; the menu next to
  the slots renames, duplicates, resets or shares a build.
- **Compare** shows all your builds side by side against the selected target.
- **Share** a build as a link. Opening the link in DPS Calculator imports the build into a slot
  you choose.
- **Import** a link from djtickle's DPS & Build Calculator: choose **Import build** in the menu,
  paste the link, check the values, and pick the slot. Values the app can't take over are listed.

## Overdrive events

Choose the running overdrive event — Redline, Deadeye or Vanguard — in the Modifiers sheet. Its
bonuses are added on top of your stats, so enter your stats without them.

## Large screens

- **iPhone Duo:** on the inner display in landscape, the results sit beside the inputs, split at
  the fold. Closed, or upright on the inner display, the app shows one column, with the buttons in
  the side bar where the system places them.
- **Android tablets and foldables:** on a wide window, the results sit beside the inputs; on an
  unfolded foldable they are split at the fold. Phones show one column.

## The damage model

DPS Calculator uses the community damage model of The Division 2:

- Weapon damage bonuses add up.
- Total weapon damage and amplified damage are separate multipliers on top of that.
- Critical hit damage and headshot damage add together on a critical headshot.

## Map

The **Map** tab shows the community map site division2map.com inside the app. It is a third-party
website, so it needs an internet connection, and its content and availability are up to its
makers.

## Info and sources

The info screen lists the app's sources. Links there open in Safari on iPhone and in your default
browser on Android.

## Video and soundtrack

The app plays gameplay video in the background and comes with a soundtrack. You can turn the
soundtrack and the background video on and off; DPS Calculator remembers your choice.

## Troubleshooting

- **My numbers differ from the game.** Check that you copied every value from the Weapon Stats
  page and switched on the same talents, gear sets and exotics you use in the game. The modifier
  data is as of Year 8 Season 3 "Red Horizon"; a later game update can change values. If you find
  a value that is wrong, please open an issue (see Contact).
- **The scan doesn't find my values.** Open the Weapon Stats page outside of combat and hold the
  camera steady, or use a sharp screenshot. If the camera is not offered, allow camera access for
  DPS Calculator in the Settings app (iPhone) or under Settings → Apps → DPS Calculator →
  Permissions (Android); on Android the scan sheet also has an "Open Settings" button for this.
- **The map does not load.** Check your internet connection. The map is a third-party website,
  so it may also be unavailable for a while.
- **My inputs are gone after reinstalling.** Your inputs and settings are stored only on your
  device and are deleted together with the app.

## Fan project

DPS Calculator is a fan project and is not affiliated with Ubisoft, Massive Entertainment or Red
Storm. All trademarks belong to their respective owners and are used for informational purposes
only.

## Source code

The source code is on GitHub:
[iPhone app](https://github.com/ChristianDeckert/Division2FanApp) and
[Android app](https://github.com/ChristianDeckert/Division2FanAppFlutter).

## Privacy

DPS Calculator has no account, no analytics of its own, no advertising and no tracking, and we
collect no data. The stats scan reads the camera or a screenshot on your device and keeps no
image. On Android, the text recognition library (Google ML Kit) sends Google technical usage
metrics, never your pictures or text. The Map tab shows the third-party website division2map.com.
Full details: [Privacy policy](PRIVACY.md).

## Requirements

DPS Calculator is free and runs on iPhone with iOS 18 or later, and on Android phones, tablets and
foldables with Android 8.0 or later. It is available in English and German. Builds and share links
work on both.

The Android version is in a closed beta test before it comes to Google Play. To join, use the
Google account on your Android phone: join the
[beta group](https://groups.google.com/g/dps-calculator-beta), then
[become a tester](https://play.google.com/apps/testing/com.christiandeckertapps.dpscalculator)
and install DPS Calculator from Google Play. If Google Play doesn't show the test yet, wait a few
minutes after joining the group. The steps are also on the
[DPS Calculator page](https://christiandeckert.github.io/AppStore/DPSCalculator/#beta).

## Contact

Found a bug, or something on this page did not answer your question? Open an issue at
https://github.com/ChristianDeckert/AppStore/issues, with your device and system version.
