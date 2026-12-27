# Privacy Policy for World Quizzer

_Last updated: 2026-12-27_

World Quizzer ("the app") is a geography quiz game for iPhone, iPad and Android. This policy explains what data the app handles. It is the same on every platform; where the apps differ, this policy says so.

## Data stored on your device

The app saves the following locally on your device, using the phone's standard app storage (`UserDefaults` on iPhone and iPad, `SharedPreferences` on Android). The app keeps these records on your device. The sections below explain what information is also sent for usage counts, advertising and reports.

- Your quiz score history and best results, and any names you type for the leaderboards
- Your review list ("Review mistakes"): the countries, US states and UK counties you've missed on the map, and the flags and capitals you've got wrong, in any quiz
- Your selected quiz category preferences and app settings (appearance, sounds, voice, mute, reminder time)
- Any custom quizzes you've built
- Your chosen vehicles and each vehicle’s main colour, accent colour and sticker. Earlier versions may also have saved a flag.
- Your Daily Quiz progress: the days you've played and your scores, your streak (including any missed day you brought back with the streak saver, see "Advertising"), where you are on the journey, your passport and achievement stamps, and the topic and result of each question for trip summaries, and today’s questions with your answers for review
- The latest copy of the app's ad settings, and, in the UK and European Economic Area, your answer on Google's ad consent form, which is passed to Google with ad requests so your choice is respected (see "Advertising" below)

You can clear these local records by deleting the app.

## Daily Quiz reminders

If you allow notifications, the app schedules daily reminders on your device itself (local notifications). Nothing is sent to a server to do this, and you can turn reminders off in the app's Settings or in your phone's Settings at any time.

## Sharing

When you tap "Share" after a Daily Quiz, the app opens your phone's standard share sheet with a short message: the date, a row of coloured squares showing which answers were right, and your streak. When you tap "Share this app" on the home screen, it opens the same share sheet with a one-line message and a link to the app's download page. Nothing is sent unless you choose where to share it.

## Rating the app

Now and then, after a quiz, the app asks your phone to show the App Store's or Google Play's own "rate this app" box. The app never sees whether you rate it or what you write: that is handled by Apple or Google under their own privacy policies.

## Feedback form and question reports

If you choose to submit feedback through the in-app feedback form, the text you type is sent to a Google Sheet (via a Google Apps Script endpoint) so the developer can read it. Please don't include personal information in your message unless you intend to share it with the developer.

If you report a problem with a question, the report also includes the details needed to look into it: the quiz and question (for a map quiz, also the one just before it, since a report is often sent just as the next question appears), the answers shown and the one you picked (or, on a map, the places you tapped), the app's facts for that country or state, the app version, your iOS or Android version and device type (for example "iPhone"), and the time it was sent. It never includes your name, email, device identifiers or location.

If you report a problem with a place in the Explorer (a wrong fact, flag or pronunciation), the report includes which place it was, the facts and flag the app shows for it, whether its name has a recorded voice, and the same app version, system and time details as a question report. Again, nothing about you or your device beyond that.

If you tap "Register interest" on an upcoming Pro feature, the app sends only that feature's name, which adds one anonymous vote to a tally. Nothing you type and nothing about you or your device is included.

## Advertising

The ads are provided by Google AdMob. The app shows:

- A small banner under the question in multiple-choice quizzes (Capitals, Flags, US States, Random Trivia, Review mistakes and the Daily Quiz). There are no ads on the map quizzes, the menus or the results.
- A full-screen ad now and then when you finish a quiz round, never within three minutes of the last one. The Daily Quiz shows only its banner, with no full-screen ads.
- The streak saver: if you miss one day of the Daily Quiz, the app offers to bring your streak back if you choose to watch a short video ad. This is entirely optional. If no video is available, it shows an ordinary ad instead, or restores the streak with no ad at all when there's no connection.

The ads are **not personalised**: they aren't chosen using your activity in other apps or on websites, and the app doesn't ask to track you. To show and count the ads, and to prevent fraud, Google may collect limited information such as your device's IP address (which gives an approximate location), the device type and operating system version, the advertising identifier on Android, and how you interact with an ad. The app doesn't send Google your quiz scores, names, or anything you type. Ads are limited to content suitable for general audiences. So the ads can be switched off or shown less often without an app update, the app also reads a small settings file from the developer's website (will-seo.github.io, hosted by GitHub) when it opens; nothing about you is sent with that request.

If you're in the UK or the European Economic Area, Google's consent form asks for your choice before any ad is shown, and you can change it at any time in the app's Settings, under "Privacy choices for ads". You can read how Google uses information from apps that show its ads at https://policies.google.com/technologies/partner-sites.

## Anonymous usage counts

To improve World Quizzer, we use TelemetryDeck (TelemetryDeck GmbH, Germany) to count:

- From version 1.0.22, the first time you open the app after installation. The app checks the version saved on your device and signs of earlier play to skip updates. Reinstalling or clearing app data can count as another first open.
- Completed quizzes, including practice and Review Mistakes rounds, with the quiz type and score. Custom quiz names and identifiers are excluded.
- Completed Daily Quizzes and their scores.
- Times you open the Daily Quiz answer review. We do not send the individual answers.
- Successful streak restores and whether you used a video, another ad or a free restore.

Each event includes the app version, platform, activity category and whether this is the first time this installation has counted that activity today (midnight to midnight UTC). This helps us estimate how many devices use each feature each day. The app stores the day and a short list of counted categories locally, replacing the list on the next day you share an event. It sends only a yes or no flag for each event, not the stored list or date.

The app generates fresh random identifiers each time it starts. It sends no lasting analytics ID, name, account, advertising ID, device model or location. You can stop these counts at any time by turning off “Share anonymous usage counts” in Settings.

## No tracking

Apart from the ads and the anonymous counts described above, the app uses no third-party services, and nothing tracks you across other apps or websites.

## Contact

Questions about this policy or your data can be sent to: worldquizzeradmin@gmail.com
