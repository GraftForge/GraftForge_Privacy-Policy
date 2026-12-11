# OMZ privacy policy refresh — review and publication gate

Work item: GF-20261211-OMZ-FIREBASE-PRIVACY-POLICY. Scope: privacy site only. No application changes, provider configuration, or store declaration submission. Branch is a review draft and must not be merged or published as-is. Both policy formats contain equivalent text; original HTML shell, URL and site visitor notice retained. Replace draft banner and all internal review qualifiers with confirmed statements and effective date only after approval.

## Evidence and boundaries

- Intake: https://github.com/GraftJ80/AI-Memory/commit/86de34ad8558598f20a66b2e1808ad4923e2316e
- OMZ main 33e1ac055ad9648ee5f643ee41c8019a679c3049: Android 01.01.01 source; no Firebase dependency; Google TrustedTime with TimeAPI fallback.
- OMZ v01.01.02 efcce4981e99e9b64c37ab3701e06b5569fd9d1c: app/plugins/withLevelPlayAndroid.js pins Unity Ads and InMobi adapters, no AdMob adapter; InMobi Choice in app/src/monetisation/inmobiAdvertisingPrivacy.ts. app/app.config.js and levelPlayInstalledConfig.ios.ts retain iOS release guards; Apple services described conditionally rather than asserted live. Exact released artifact/version cutovers and dashboard-enabled networks need confirmation.
- Firebase Android candidate 37bbb62ef4d1c0fd06c69dceb5576b225fa1ed05: app/firebase.json enables internal automatic collection of Analytics, Crashlytics and Performance; Analytics ad ID, ad storage, ad user data and personalisation signals disabled/default denied. Does not prove console settings or native behaviour.
- Linked OMZ PR #118 at 3e38f6b9bc5c062971f93b1714cc40946d33aaad and latest AI-Memory consent event: owner approved affirmative first-activation choice, equal Accept/Decline, optional preferences default off, later Settings withdrawal. Android implementation source unqualified. Remote deletion still undecided/unqualified. No iOS Firebase rollout approved.
- Website clock was shelved; not reintroduced.

## Provider evidence

- https://firebase.google.com/support/privacy (service data, retention, processing)
- https://firebase.google.com/docs/projects/manage-installations (FID deletion scope, up to 180 days)
- https://support.google.com/firebase/answer/6318039?hl=en (Analytics data categories)
- https://support.google.com/analytics/answer/9234069 (automatic events including purchases)
- https://support.google.com/analytics/answer/7667196?hl=en (property retention; aggregate reports distinct)
- https://support.google.com/analytics/answer/9283607?hl=en (user-level deletion)
- https://firebase.google.com/docs/android/play-data-disclosure
- https://firebase.google.com/docs/ios/app-store-data-collection
- https://developer.apple.com/app-store/app-privacy-details/
- https://developers.google.com/location-context/time
- https://advertising.inmobi.com/privacy-policy
- https://support.inmobi.com/choice/choice-overview/inmobi-cmp
- https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/a-guide-to-lawful-basis/

## Outstanding publication checks — inputs from app delivery and owner

1. Verify released versions/platforms and exact advertising networks, CMP vendor/purpose configuration, consent and ATT behaviour, Play Games cloud/achievement controls, Apple StoreKit/Game Center/CloudKit availability, precise iOS time source. Confirm data categories of save payload and provider backup retention; don't imply disabled Apple services are live.
2. Verify Firebase build profile, SDK-generated manifests, actual traffic/refusal/withdrawal/restart/upgrades, automatic events including purchases, installation IDs, device/geography granularity, URL and diagnostics content, no raw checkpoints/receipt data. Confirm Google Signals, ad personalisation, Ads linking, sharing, BigQuery export, configured retention and reset-on-activity.
3. Confirm the actual consent and deletion UI, local reset vs historical deletion, proof of request ownership and supported identifiers; qualify remote request handling, Crashlytics/Performance and FID deletion, prior installations and exports. Until then only contact rights route may be described as available; no automatic deletion promise.
4. Owner to confirm controller identity/contact details, lawful bases (optional telemetry consent, necessary services and support), provider contracts/roles, transfer locations and safeguards, retention criteria, children/age-related obligations. Review precise geography and data minimisation, advertising consent and any required DPIA. This draft is not legal certification.
5. App delivery owner to reconcile Google Play Data Safety and Apple App Privacy across distributed builds and confirm in-app link. Website session does not implement or submit app-side changes.
6. Finalise wording with verified evidence, remove review-only statements and set effective date. Owner approve HTML and Markdown, merge staging, publish via existing privacy-site deployment, verify live policy and app link before public Firebase release.

## Validation

The HTML body is rendered from the Markdown using a constrained heading/paragraph/list/link formatter. Verify identical substantive text, headings and destinations; unchanged shell, visitor policy and other files. Static source checks only; no live browser or deployment qualification.
