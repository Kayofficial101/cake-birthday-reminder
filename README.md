# Cake

Cake is a private, offline birthday reminder app for Android. I built it because a normal calendar did not give me the mix I wanted: a clean month-wise view, different reminder rules for different people and an alarm that is difficult to miss for close friends.

I built Cake with Claude after setting out the reminder rules I needed for close friends and other contacts. I reviewed the plan, kept phone numbers out of scope and tested the final APK flow.

## What it does

- Saves names, birthdays and optional birth years
- Shows upcoming birthdays, a month-wise view and a searchable people list
- Calculates the next birthday and upcoming age
- Supports adjustable reminders before or on the birthday
- Provides normal notifications or full-screen birthday alarms
- Lets alarms be snoozed or dismissed
- Reschedules reminders after a phone restart
- Handles February 29 birthdays with a configurable policy
- Exports and imports a local backup

## Tech stack

- Kotlin and Java 17
- Jetpack Compose with Material 3
- Android SDK 35, minimum SDK 29
- Kotlin Serialization and Coroutines
- Local JSON storage
- Android AlarmManager, notifications and boot receiver

## Download the app

[Download Cake v1.0](Cake-v1.0.apk). Android may ask you to allow installation from your browser or file manager because this is a personal APK rather than a Play Store release.

On Android 13 or later, allow Cake to send notifications for birthday reminders. On Android 14 or later, check Cake's full-screen notification access if you want alarms to open over the lock screen. [Android notification permissions](https://developer.android.com/develop/ui/compose/notifications/notification-permission) · [Full-screen alarm access](https://developer.android.com/about/versions/14/behavior-changes-14#secure-fsi)

## Prompt given to Claude

[Read the complete prompt](PROMPT.md)

## Privacy

Cake saves birthday data on your phone and works without an account or internet access. If system backups are enabled on your phone, Android may include Cake's app data in those backups. [How Android Auto Backup works](https://developer.android.com/identity/data/autobackup)
