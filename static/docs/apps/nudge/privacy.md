# Privacy Policy

**Effective Date:** October 21, 2026

## Overview

Nudge ("we," "our," or "the app") is a contextual planning application developed by Jaeyoung Cho. This Privacy Policy explains how we handle your information.

## Data Storage

Nudge is a **local-first application**. Your plans, categories, triggers, saved locations, and preferences are stored on your device using SQLite. We do not operate our own cloud servers or databases for storing your content.

## Information We Collect

### Advertising (Google AdMob)

Nudge is free and shows ads in your plan list and at the end of a plan. Ads are served by Google AdMob through the Google Mobile Ads SDK. To show and measure ads and to prevent fraud, the SDK collects and sends to Google:

- Your IP address, which can be used to estimate your approximate location
- Device identifiers: your device's advertising identifier (on iOS, only if you allow tracking) and app-specific identifiers
- Advertising data, such as the ads you see and tap
- App interactions and diagnostics, such as app launches, taps, crashes, and performance

Google does not receive the content of your plans. Google may use this data to personalize ads where you allow it, as described in [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites).

You can control this:

- **Tracking (iOS):** Nudge asks before allowing tracking. If you decline, or later turn it off in Settings › Privacy & Security › Tracking, your advertising identifier is not shared with Google.
- **Consent (EEA, UK, and other regions where required):** Google's consent form asks before your data is used for ads. You can change your choice at any time in Nudge under Settings › Ad Privacy Choices.
- **Android:** You can reset or delete your advertising ID in your device's settings.
- **Remove Ads:** A one-time purchase turns ads off. Once you are ad-free, Nudge no longer starts Google's ad SDK, so none of the data above is collected.

### Analytics (PostHog)

We use PostHog to collect usage analytics, session replays, and error reports. This helps us understand how the app is used and fix bugs. Data collected may include:

- App usage events (e.g., features used, screens viewed, taps)
- Session replays of how you move through the app. Text fields and images are masked, but other text on screen, which can include your plans, may appear in a replay
- Error and crash reports
- Device type, OS version, and app version

This data is sent to PostHog's servers. It does not include your name or email address.

### Purchase Validation (RevenueCat)

We use RevenueCat to validate in-app purchases. When you make a purchase, RevenueCat processes anonymous device and transaction data to verify your purchase with Apple or Google. RevenueCat does not receive your name, email, or payment details.

## Information We Do Not Collect

- We do not ask for or collect your name, email address, or phone number
- We do not upload or sync your plans; they are stored only on your device
- We do not collect your precise location; location triggers run entirely on your device
- We do not sell your personal information

## Location Data

Nudge uses location services solely on your device to power location-based triggers (geofencing). Your precise location is processed locally and is never transmitted to any external server. You can disable location triggers at any time in your device settings. Separately, Google's ad SDK may estimate your approximate location from your IP address to serve ads, as described above.

## Notifications

Nudge sends local notifications to surface your plans at configured times. These notifications are scheduled and delivered entirely on-device. No notification data is sent to external servers.

## In-App Purchases

Nudge offers one optional purchase, Remove Ads. Purchases are processed by Apple's App Store or Google Play Store. We never see or store your payment details. Purchase validation is handled by RevenueCat as described above.

## Third-Party Services

| Service                       | Purpose                                     | Data Sent                                                                    |
| ----------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------- |
| Google AdMob                  | Ads: serving, measurement, fraud prevention | IP address, device and advertising identifiers, ad interactions, diagnostics |
| PostHog                       | Analytics, session replay, error tracking   | Usage events, session replays, device info                                   |
| RevenueCat                    | Purchase validation                         | Anonymous transaction and device data                                        |
| Apple App Store / Google Play | Payment processing                          | Managed by the platform                                                      |

## Children's Privacy

Nudge is not directed at children under 13. We do not knowingly collect information from children.

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be reflected by updating the effective date above.

## Contact

If you have questions about this Privacy Policy, please contact us at [jaeyoung.cho.dev@gmail.com](mailto:jaeyoung.cho.dev@gmail.com).
