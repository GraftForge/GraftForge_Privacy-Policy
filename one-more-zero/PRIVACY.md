# Privacy Policy

**Last updated:** 19 December 2026

**[Request data deletion](#data-deletion)** — see section 8 for instructions.

**GraftForge Games** (we, our or us) operates One More Zero and is responsible for the personal information we process for the game. Contact us at [studio@graftforge.games](mailto:studio@graftforge.games).

This policy explains what information the game and its service providers use, why they use it, and your choices. It covers Android and iOS. Features depend on your installed version, platform and settings. A feature described here does not mean it is available in every version.

## 1. Game data and support

You do not need to create a GraftForge account or provide your name, email address or precise location to play the core game. Progress and preferences are stored on your device. Where platform cloud saving is enabled, a copy of your game progress may also be stored by your platform provider (see section 4). We do not currently operate a separate GraftForge player-account or game-save database.

If you contact support or choose to send a diagnostic export, we use the information you provide to respond and investigate the problem. We process this information on the basis of our legitimate interest in providing support and maintaining the game, and retain records where necessary for legal obligations or disputes. Please do not send passwords, payment card details or other unnecessary personal information.

## 2. Rewarded advertising and consent

Rewarded advertisements are optional. The advertising and consent services depend on your installed version:

- Earlier Android versions, up to version 00.01.03, use Google AdMob for rewarded advertisements.
- Version 00.01.04 introduced Unity LevelPlay mediation, initially with Unity Ads, and used Google User Messaging Platform (UMP) for applicable consent choices.
- Later Android versions and iOS release builds from version 01.02.00 use Unity LevelPlay with Unity Ads and InMobi advertising adapters. InMobi Choice (InMobi CMP) manages applicable advertising privacy choices. InMobi's consent management and advertising services are distinct.
- On iOS, InMobi Choice manages applicable advertising consent where advertising is enabled. Apple App Tracking Transparency (ATT) is a separate permission from advertising consent. A permission to track does not replace any consent required by law. Declining tracking does not prevent you from playing.

Advertising and consent providers may process advertising identifiers, other device or app identifiers, consent records, IP-derived approximate location, ad interactions, technical information and fraud-prevention information. The purpose is to provide and measure ads, manage choices and prevent abuse. Actual processing depends on the installed SDKs, your region and your choices. Where consent is required, we rely on that consent for the relevant processing. Playing the game does not itself signify consent to personalised advertising. Providers explain their own processing and legal bases in their privacy information.

Use the advertising privacy choices in Settings where available, or contact us if you cannot access them. You can also manage device-level advertising and tracking permissions in Android or iOS settings. Withdrawing advertising consent may affect ad availability, but does not prevent ordinary gameplay.

Provider information:

- [Unity Game Player and App User Privacy Policy](https://unity.com/legal/game-player-and-app-user-privacy-policy)
- [InMobi privacy information](https://advertising.inmobi.com/privacy-policy)
- [InMobi consent management information](https://choice.inmobi.com/)
- [Google Privacy Policy](https://policies.google.com/privacy)
- [How Google uses information from apps using its services](https://policies.google.com/technologies/partner-sites)
- [Apple Privacy Policy](https://www.apple.com/legal/privacy/)

## 3. Purchases

Where in-app purchases are available, Google Play Billing on Android or Apple's App Store (StoreKit) on iOS processes payments. We do not receive your payment card or bank details. The app receives purchase identifiers, transaction or entitlement information and product details needed to deliver purchases, restore eligible purchases, prevent duplicate grants and reconcile consumable purchases.

We use the necessary information to provide the purchase you requested, protect against fraud and fulfil applicable legal obligations. The platform provider handles payments, refunds and its own records under its terms and privacy policy. Store purchases and their records are separate from optional analytics choices.

## 4. Platform accounts, cloud saves and achievements

Where enabled, Google Play Games on Android or Apple Game Center on iOS can provide platform sign-in and achievement reporting. The app may receive a platform player identifier and account or sign-in status and send achievement identifiers and progress to the selected platform.

Where cloud saving is enabled, Google Play Games Saved Games or Apple's iCloud/CloudKit may store game checkpoints and recovery copies under your platform account. Checkpoints can contain your game progress, time-accounting information, settings, achievements and purchase or entitlement evidence necessary for recovery. These services are used to preserve progress and support restoration. They are not the same as Firebase telemetry.

We process necessary platform information to provide the optional service you request and protect save and purchase integrity. You can manage sign-in and cloud data using the applicable game and platform controls. Not all platforms or versions support every feature. Deleting local app data may not remove platform cloud copies or achievements.

See [Google Privacy Policy](https://policies.google.com/privacy), [Apple Privacy Policy](https://www.apple.com/legal/privacy/) and [Game Center & Privacy](https://www.apple.com/legal/privacy/data/en/game-center/).

## 5. Time validation and network services

The game uses elapsed time and trusted UTC information to calculate eligible offline progress. Depending on the installed version, Android uses Google Play services TrustedTime and may fall back to timeapi.io. Older versions contact timeapi.io directly. On platforms without the Google service, the external time provider may be timeapi.io. TimeAPI receives normal network information, such as your IP address, when the app requests time. The app does not include your game save or platform account identifier in its TimeAPI request.

We use time validation to maintain fair and reliable progression. We rely on our legitimate interest in maintaining fair and reliable game progression for necessary time validation. Google Play services and other external services handle their own network processing.

## 6. Optional Firebase analytics and diagnostics

The optional telemetry services described below apply to Firebase-enabled Android builds from version 01.01.02 and Firebase-enabled iOS builds from version 01.02.00. Earlier versions or builds without these services are unaffected.

Google provides Firebase and Google Analytics for Firebase. When the relevant optional collection is enabled, these services can process:

- **Usage analytics (Firebase Analytics):** app-instance identifiers, sessions, app starts, usage and engagement events, selected gameplay progression achievements (such as reaching Number, Prestige, Infinity and Eternity milestones), app version, device and operating-system information, language, IP-derived approximate geography and automatic events such as eligible purchase events. We use these to understand how the game is used and improve it. Automatic events may be generated by the SDK even without a custom game event.
- **Crash reporting (Firebase Crashlytics):** crash and error information, stack traces, crash or installation identifiers, device and app characteristics, and diagnostic information about the circumstances of a failure. We use these to identify and fix problems.
- **Performance reporting (Firebase Performance Monitoring):** app startup and rendering measurements, network request timing, response status, URL patterns, device and app characteristics, installation identifiers and IP-associated information. We use these to find performance problems.

This data may identify an app installation and is not necessarily anonymous. We do not require your real name or email address for telemetry. We do not intentionally send GPS or precise location, raw game saves or purchase receipts as analytics or diagnostic payloads. Firebase-enabled Android builds are configured to disable Analytics advertising-ID collection. Firebase-enabled iOS builds use Analytics without advertising-ID support. Both platforms are configured to deny advertising-related Analytics permissions. These settings do not disable the separate advertising SDKs.

We rely on your consent for optional analytics, crash reporting and performance reporting in Firebase-enabled public builds. Firebase also uses technical service data to operate and secure its services. Turning off optional telemetry is not a promise that every necessary SDK or network operation stops.

See [Firebase privacy and security](https://firebase.google.com/support/privacy), [Analytics data collection](https://support.google.com/firebase/answer/6318039?hl=en) and [Google Privacy Policy](https://policies.google.com/privacy).

## 7. Your telemetry choices

In Firebase-enabled Android and iOS builds, the first-use privacy screen offers separate choices for gameplay analytics, crash reporting and performance monitoring. Optional collection is configured off by default. You can accept all, decline all, or manage individual preferences and save your choices. You can play without enabling any of these purposes and change your choices in Settings under Firebase Privacy Preferences. These choices are independent of advertising consent.

Changes to crash-reporting collection take effect on the next full app launch; restart the app after withdrawing crash-reporting consent. If the app reports that a setting could not be applied, retry in Settings or contact us. Earlier restricted test builds may have used automatic collection. Declining or withdrawing consent does not undo processing that was lawful before withdrawal and does not itself delete previously uploaded data.

<a id="data-deletion"></a>
## 8. Retention and deletion

Local game data remains on your device until you reset or remove it, subject to platform backup behaviour. Cloud copies and purchase records are managed separately. We retain support correspondence and diagnostic exports only as long as reasonably needed for support, security or legal obligations.

For Firebase services, Google describes the following retention arrangements:

- Analytics: standard Google Analytics 4 properties offer retention settings of 2 or 14 months for applicable user-level and event-level data. Retention depends on the property configuration and whether activity refreshes the retention period; aggregate reports can be retained separately. Contact us for the applicable setting. See [Analytics data retention](https://support.google.com/analytics/answer/7667196?hl=en).
- Crashlytics: Google retains crash traces, minidumps and associated identifiers for 90 days before starting removal from live and backup systems.
- Performance Monitoring: Google retains IP-associated events for 30 days, and installation-associated or de-identified performance data for 60 days before starting removal from live and backup systems.

**Request deletion:** You can email [studio@graftforge.games](mailto:studio@graftforge.games?subject=One%20More%20Zero%20data%20deletion) to request access to or deletion of personal information, even if you no longer have the app installed. Tell us which information you want deleted. We may need enough information to verify your request and locate the relevant records. Do not send passwords, payment details or game saves. We will explain the available deletion route, any information we cannot identify or remove and any legally required retention.

In Firebase-enabled Android and iOS builds, use **Settings → Firebase Privacy Preferences → Delete collected data**. Confirm the action. The app attempts to turn off optional collection, reset local Analytics data, remove unsent crash reports and request deletion of the current Firebase installation. Restart the app to complete crash-reporting withdrawal. If an operation fails, follow the retry instructions in the app.

For previously uploaded Analytics data, select **Open deletion request email** and send the prepared message to us. Opening the email does not submit it. The app includes the Analytics App Instance ID where available. If the ID is unavailable or the email app does not open, contact us using the address above. Keep the deletion reference until you no longer need it. We process historical Analytics deletion requests separately using the available Google administration tools after verifying the request.

Stopping future telemetry, resetting local Analytics data and deleting historical data held by Google are different actions. Resetting local data or uninstalling the app does not by itself delete all previously uploaded information. Where an installation-deletion request is supported and submitted, Google documents removal of information linked to that Firebase installation ID in applicable services within 180 days. Historical Analytics deletion requires a separate request using a supported identifier. A request may not identify earlier installations after a reset or reinstall. We do not promise immediate removal of all records or automatic deletion across installations. Genuinely anonymous statistics that cannot be linked to you may remain.

The in-app local and installation deletion actions do not confirm deletion of uploaded Analytics history, Crashlytics reports or Performance Monitoring records. Google may retain information under its service retention rules, and some historical records may not be individually identifiable. A request concerning optional telemetry is separate from a request to delete game saves, achievements, platform accounts or purchase records. Using the telemetry deletion controls does not reset your game progress or purchases.

See [Firebase installation deletion](https://firebase.google.com/docs/projects/manage-installations) and [Analytics user deletion information](https://support.google.com/analytics/answer/9283607?hl=en).

## 9. Recipients and international transfers

Information may be handled by the providers described above for their respective services: Google, Unity, InMobi, Apple and TimeAPI, depending on the version and features you use. We receive the information required to support the game, manage purchases, and, where enabled, view analytics and diagnostic reports. We do not receive your payment card details from the app stores.

We require third parties with whom the app shares user data, including analytics, advertising and other SDK providers, to protect that data to a standard at least equivalent to this policy and the applicable App Store Review Guidelines.

Providers may process information outside the UK, including in countries with different data protection laws. Where UK or other applicable transfer rules require safeguards, we must ensure the appropriate transfer mechanism applies. Provider privacy and contractual information describes the available safeguards. Contact us for details about transfers or a copy of applicable safeguards.

## 10. Children and young players

One More Zero is intended for players aged 13 and over and is not directed at children under 13. Age-related privacy requirements differ by country. We aim to keep optional information collection separate from gameplay and respect applicable age and consent requirements. If you are a parent or guardian and believe a child's personal information has been processed inappropriately, contact us.

## 11. Your rights and contact

Depending on where you live, you may have rights to access, correct, erase, restrict or object to processing of your personal information, receive a portable copy where applicable, and withdraw consent. Contact GraftForge Games at [studio@graftforge.games](mailto:studio@graftforge.games). We will consider your request under applicable law and help you identify the appropriate provider where it concerns their records.

You can also complain to the UK [Information Commissioner's Office (ICO)](https://ico.org.uk/make-a-complaint/) or your local data protection authority.

We may update this policy as the game and its services change. Updates are posted here with the revised date.

**GraftForge Games** — [studio@graftforge.games](mailto:studio@graftforge.games)
