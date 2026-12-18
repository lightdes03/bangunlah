# Bangunlah!

An Android alarm that won't stop until you move. When it rings, it gives you a
random challenge (hand waves, nose taps and more), and your phone's front camera
counts the moves. A Malay voice tells you "Bangunlah! Dah pagi!"

![Bangunlah!](screenshots/cover.png)

## Download

**[Download Bangunlah-0.4.apk](https://github.com/lightdes03/bangunlah/raw/main/Bangunlah-0.4.apk)** (v0.4, Android)

The full illustrated guide is in [Bangunlah-0.4-Guide.pdf](Bangunlah-0.4-Guide.pdf).

## Features

- **Move to stop the alarm.** A random challenge (for example *Nose taps × 3*)
  that the front camera counts. *Easy wave* is there if tracking is difficult.
- **Practice mode.** Try 10 moves silently before you rely on it.
- **Malay voice.** "Bangunlah! Dah pagi!", with short or longer repetitions.
- **Repeat options.** Once, every day, or Mon – Fri.
- **Test it first.** *Try alarm in 30 seconds* checks that it rings while
  your phone is locked.
- **Emergency stop** if you need to stop the alarm right away.
- **No internet permission.** The app doesn't request network access. Move
  detection runs on the phone.

## Install

1. Download `Bangunlah-0.4.apk` on your phone and open it.
2. If Android blocks it, allow **Install unknown apps** for the app that opened
   the file, then go back and tap **Install**.
3. After installing, turn that switch off again under
   Settings → Apps → Special app access → Install unknown apps.

Only install a file you trust.

## Setup

Open the app and follow the setup button above **Set alarm**:

1. **Alarms & reminders**: so it can ring on time.
2. **Notifications**: so you can return to a ringing alarm.
3. **Camera** ("While using the app"): to count your moves.
4. **Full-screen alarms**: so the challenge appears on the lock screen.

Then go to **Settings / Reps, voice & PIN** → **Check alarm access**, and run
**Try alarm in 30 seconds** before bedtime. Keep a backup alarm until the test
works.

## Permissions

| Permission | Why |
| --- | --- |
| Schedule exact alarm | Ring at the exact time you set |
| Full-screen intent | Show the challenge on the lock screen |
| Camera | Count your moves (front camera) |
| Post notifications | Return to a ringing alarm from the notification |
| Foreground service (media playback), wake lock | Keep ringing until the challenge is done |
| Receive boot completed | Keep your alarm after the phone restarts |

## Screenshots

| | | |
| --- | --- | --- |
| ![Install](screenshots/page-01.png) | ![Allow alarms](screenshots/page-02.png) | ![Camera & screen](screenshots/page-03.png) |
| ![Try a move](screenshots/page-04.png) | ![Hear it ring](screenshots/page-05.png) | ![Set the time](screenshots/page-06.png) |
| ![Time to move](screenshots/page-07.png) | | |

---

Made by [Lightdes Labs](https://github.com/lightdes03).
