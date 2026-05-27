# Privacy Policy — Move2Unlock

Effective date: 2026-05-23
Last updated: 2026-05-27

This Privacy Policy describes how Yahor Lashkul ("we", "us", "our") collects,
uses and shares information when you use the Move2Unlock iOS application
(the "App").

We are committed to privacy by design. The most sensitive part of the App —
camera-based exercise detection — runs entirely on your device. No video, image
or biometric data ever leaves your iPhone.

---

## 1. Who we are

The App is provided by Yahor Lashkul, an individual developer based in
Ukraine.

You can reach us at itlushkul@gmail.com.

---

## 2. Summary — what data we process

| Category | Source | Where it lives | Used for |
|---|---|---|---|
| Camera frames | Your iPhone front camera | On-device only | Counting exercise repetitions / plank hold |
| Health data (age, sex, workouts) | Apple HealthKit | On-device + Apple Health (your iCloud) | Personalising the App, logging workouts |
| Screen Time tokens | Apple Family Controls | On-device App Group | Blocking the apps you choose |
| Account info (name, email, provider) | Sign in with Apple / Google / Facebook | Firebase Authentication | Sign-in, restoring purchases, referrals |
| Referral codes & redemptions | You / your friend | Cloud Firestore | Granting Premium bonuses |
| Subscription info | Apple StoreKit | Apple + on-device | Determining whether you have Premium |
| Usage events (no PII) | App actions | Firebase Analytics | Understanding which features are used |
| Crash reports | iOS crash logs | Firebase Crashlytics | Fixing bugs |
| Advertising data (free tier only) | Google AdMob | Google AdMob | Showing ads |
| App settings (theme, language, rules) | You | On-device App Group | Personalising the App |

We do not collect: precise location, contacts, photos, microphone audio,
files, browsing history, financial data, biometric data outside the on-device
pose detection.

---

## 3. Data collected from your device

### 3.1 Camera and body pose detection
When you start an exercise session, the App accesses your iPhone's **front
camera**. Camera frames are processed entirely on-device by Apple's Vision
framework VNDetectHumanBodyPoseRequest) to estimate joint positions and count
repetitions or hold time. We extract only numerical signals (joint angles,
confidence scores).

- We do not record video.
- We do not save images or frames to disk.
- We do not transmit any pixel data to our servers or any third party.
- Camera access is only active during the exercise screen.

### 3.2 Apple Health data
With your explicit permission, the App may:
- Read your date of birth and biological sex from Apple Health to pre-fill
  onboarding fields (optional).
- Write completed exercise sessions to Apple Health as workouts so they
  appear in your activity history.

We never read other health metrics. You can revoke this access in
Settings → Health → Move2Unlock at any time. The App functions fully without
HealthKit access.

### 3.3 Screen Time / Family Controls
With your explicit authorization, the App uses Apple's Family Controls APIs
to apply restrictions on apps you select. Apple's framework returns **opaque
tokens** to us — we cannot see the names, icons or contents of the apps you
block. We store these tokens locally on your device in an App Group container
and use them to:
- apply and re-apply the iOS shield overlay
- monitor cumulative usage time via DeviceActivityEvent

These tokens never leave your device.

---

## 4. Account information

If you sign in using Sign in with Apple, Google or Facebook, we
receive a unique user identifier and (depending on the provider) your name,
email address and profile photo URL. This data is processed by **Google
Firebase Authentication** on our behalf.

You can choose to continue as a guest. In guest mode we generate a random
local user identifier and do not collect your name or email. Guest accounts
cannot subscribe to Premium or use referral codes.

### Sign in with Apple — relay email
If you use Sign in with Apple and choose "Hide My Email", Apple provides us with
a relay address xxx@privaterelay.appleid.com). We will only use this address
for account-related communication and cannot use it for marketing.

---

## 5. Subscription data

Purchases and trials are processed by Apple StoreKit. We receive a
verification result from Apple confirming whether you have an active
subscription. We do not see your full payment details (card number, bank
information).

We store, on our servers and your device:
- the active product identifier (e.g. premium.monthly)
- the expiration date
- whether the current period is a trial

---

## 6. Referral codes

When you log in (non-guest), we generate a personal referral code and store it
in Cloud Firestore along with your user identifier. When you redeem a
friend's code, we store a redemption record (your user ID, the code, the owner's
user ID, the redemption date). This record is used to:
- prevent the same code being redeemed twice by one account
- grant 7 days of Premium to both users

Referral records are kept for the lifetime of your account.

---

## 7. Analytics and crash reporting

We use Firebase Analytics to understand which features are used and where
people get stuck. Events sent include things like onboarding_finished,
exercise_completed, paywall_viewed, unlock_granted, ad_unlock_started
(see the in-app code for the full list). Events do not contain your name,
email or any free-text input.

We use Firebase Crashlytics to receive crash logs and your user ID so we can
correlate crashes to fix them. Crash logs contain device model, iOS version,
stack traces, and recent in-app log lines. They do not contain camera frames or
any user content.

You cannot opt out of analytics in the current version of the App. We will add
an opt-out in a future release.

---

## 8. Advertising (free tier only)

If you do not have an active Premium subscription, we may show
interstitial and rewarded ads provided by Google AdMob. AdMob may
collect:
- your Apple Advertising Identifier (IDFA) only if you authorize tracking
  via the system App Tracking Transparency prompt
- coarse location derived from IP address
- device model and OS version
- ad interaction data

If you do not grant tracking permission, AdMob will still show ads but they
will be non-personalised.

Premium users never see ads and we do not initialise AdMob requests for
them.

For details, see Google's policy: <https://policies.google.com/technologies/ads>

---

## 9. How we share data

We share data with the following processors who act on our behalf:

| Processor | Purpose | Policy |
|---|---|---|
| Google (Firebase) | Authentication, Firestore, Analytics, Crashlytics, Remote Config | <https://firebase.google.com/support/privacy> |
| Google AdMob | Showing ads (free tier only) | <https://policies.google.com/technologies/ads> |
| Apple | App distribution, StoreKit purchases, Sign in with Apple, HealthKit, Family Controls | <https://www.apple.com/legal/privacy/> |
| Meta (Facebook) | Facebook Login (if you choose it) | <https://www.facebook.com/privacy/policy/> |

We do not sell or rent your personal information.

We may disclose information when required by law, to enforce our Terms of
Service or to protect the rights, safety or property of users or third parties.

---

## 10. Data retention

- On-device data (exercise history, settings, app tokens): retained as long
  as the App is installed. Removing the App deletes this data.
- Account data in Firebase: retained while your account is active. When you
  use Delete account in the App, your Firebase Auth record, your referral
  code, and any redemption records you created are deleted within 30 days.
- Analytics data: retained according to Firebase Analytics defaults
  (currently 14 months) after which it is aggregated.
- Crash logs: retained for 90 days.

---

## 11. Your rights

Depending on where you live (GDPR, CCPA, UK GDPR, others), you may have the
right to:
- access the personal information we hold about you
- correct inaccurate data
- delete your data
- restrict or object to processing
- receive a portable copy of your data

You can exercise most of these in-app:
- Profile → Delete account removes all account-bound data
- Settings → Language / Theme can be reset at any time
- iOS Settings → Privacy lets you revoke Camera, Health, Screen Time access

For all other requests, write to itlushkul@gmail.com and we will
respond within 30 days.

---

## 12. Children

The App is not directed at children under 17. We do not knowingly collect
personal information from children. If you believe a child has provided us with
data, contact itlushkul@gmail.com and we will delete it.

The minimum age in our onboarding is 10, which is for self-reported physical
fitness sizing only; the App Store age rating is 17+.

---

## 13. Security

We rely on:
- Apple Keychain and iOS sandboxing for on-device security
- HTTPS for all network requests
- Firebase Security Rules to prevent cross-user access to Firestore data
- Apple StoreKit and Firebase Auth for managing credentials — we never store
  passwords ourselves

No system is perfectly secure. We will notify affected users without undue delay
if we become aware of a personal data breach affecting them.

---

## 14. International data transfers

Firebase and Google services may process data in the United States and other
countries. By using the App you consent to such transfers. We rely on standard
contractual clauses where applicable.

---

## 15. Changes

We may update this Privacy Policy from time to time. Material changes will be
communicated via an in-app prompt before they take effect. The "Last updated"
date at the top of this document is authoritative.

---

## 16. Contact

Questions or requests:
- Email: itlushkul@gmail.com
- Operator: Yahor Lashkul, Ukraine. A postal address can be provided upon
  written request to the email above.
