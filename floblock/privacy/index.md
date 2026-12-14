---
layout: default
title: Floblock Privacy Policy
description: Privacy policy for Floblock, a block puzzle by BlackField.
---

# Privacy Policy — Floblock

**Last updated:** 14 December 2026

**Effective:** 14 December 2026

Floblock is a block puzzle game published by **BlackField** ("we", "us", "our").
This policy explains what the Floblock app processes and why. It applies to the
Android and iOS versions of Floblock (`com.floblock.game`). It does not cover
Google Play, the App Store, or any website reached from an ad. Fives & Tens is a
separate app with its own policy at [mbafadeyi.github.io](https://mbafadeyi.github.io/).

---

## 1. The short version

| What | Why | Where it lives |
| --- | --- | --- |
| Best score, sound setting, ad counters, game state, Pro entitlement | To remember your game, preferences and purchase | Your device |
| Ad requests (non-Pro players only) | To show an optional rewarded or replay ad | Sent to Google AdMob |
| Random device ID and store purchase token/receipt | To verify and restore Floblock Pro | Sent to our payment service, games-backend |

- **No account, no sign-up, no chat, no user profile.**
- **No analytics SDK and no crash-reporting SDK.**
- **Floblock Pro is optional.** The store processes the payment; we never receive
  your card details.
- **We do not sell personal information.**

---

## 2. Who Floblock is for

Floblock is a general-audience puzzle game. It is **not directed to children
under 13**. We do not knowingly collect personal information from children. If
you are a parent or guardian and believe a child has provided information to us,
contact **info@mbafadeyi.com** and we will help remove it.

---

## 3. Information stored on your device

Floblock keeps the following in local app storage:

- your best score and sound setting;
- ad-frequency counters and timestamps;
- the current saved game state, so a run can resume;
- a Floblock Pro entitlement token and expiry, if you subscribe;
- a random per-install device ID used only for purchase verification.

This information stays on your device, except the device ID and purchase token
or receipt, which are sent to our payment service only when you purchase or
restore Floblock Pro. Uninstalling Floblock or clearing its app data deletes the
local copy.

---

## 4. Advertising

Floblock is free and, for players without Floblock Pro, may show ads supplied by
**Google AdMob**.

There are **no banners, no launch ads, and no ads during normal play**. Ads can
appear only:

- as an opt-in **rewarded revive** after a game over; and
- as a **short interstitial at a run/replay boundary**.

If you have an active Floblock Pro subscription, Floblock does **not** request
these ads and does **not** show the in-app review prompt.

Google AdMob may process limited technical data to deliver, measure, cap, and
protect ads. This can include an IP address, device or advertising identifiers,
ad interactions, and similar technical data. Google's handling is described at
[Google's partner-sites policy](https://policies.google.com/technologies/partner-sites).

Depending on your region and choices, Google may show personalised or
non-personalised ads. We do not build advertising profiles ourselves and do not
receive personal information about you from Google.

### Consent and tracking choices

Where the law requires consent before ads (for example the EEA and the UK),
Floblock shows a Google-certified consent form before requesting ads. On iOS,
Floblock may also ask for App Tracking Transparency permission. You can decline
and still play.

You can change consent choices through the consent form or your device settings.
If you decline personalised ads, Google may show non-personalised ads where
permitted, or no ads. Gameplay is never blocked by declining ads.

### Development builds

In Expo Go and development builds, ads are simulated and the AdMob SDK is not
loaded. Those simulated ads do not contact Google.

---

## 5. Floblock Pro purchases

Floblock Pro is an optional **auto-renewing subscription** bought through Google
Play or the App Store. The store processes your payment and manages renewal and
cancellation. We never receive or store your payment card or bank details.

To verify a purchase, and to restore it after reinstalling, the app sends the
following to our payment service, **games-backend**
(`https://bajide.pythonanywhere.com`):

- a random per-install device ID;
- the app key (`floblock`) and product ID;
- the store purchase token or transaction ID;
- the platform (Android or iOS).

The service verifies the purchase directly with Google or Apple over HTTPS and
returns a signed entitlement token. The token is stored on your device and lets
Pro work offline until the subscription expires. We retain the backend purchase
record — device ID, product, store transaction identifier, state and expiry —
only as needed to provide the entitlement, handle refunds or chargebacks, and
support purchase restoration.

We do not receive your name, email address, payment card, or billing address
from the store.

---

## 6. No accounts

There is no Floblock account, sign-in, profile, leaderboard, or social graph.
The random device ID is the only identifier our payment service uses for a
purchase; it is not linked to your store identity by us.

---

## 7. What Floblock does not collect

Floblock does not request or collect:

- names, email addresses, phone numbers, or postal addresses;
- precise or background location;
- contacts, calendar, SMS, or call logs;
- photos, camera, or microphone access;
- voice recordings;
- health, fitness, or biometric data;
- keystrokes, clipboard contents, or screen recordings;
- behavioural or advertising profiles built by us;
- analytics or crash reports (no such SDK is included);
- payment card or bank details;
- social features, messages, leaderboards, or push notifications.

---

## 8. Who information is shared with

| Recipient | What they receive | Why |
| --- | --- | --- |
| **Google AdMob** (non-Pro only) | Ad request and interaction data | Serving, measuring, capping, and protecting ads |
| **Google Play / Apple App Store** | Purchase and subscription data | Processing payment and managing the subscription |
| **games-backend (BlackField)** | Device ID, product, purchase token/transaction ID, platform | Verifying and restoring Floblock Pro |
| **Authorities** | Only what is legally required | Valid legal process |

We do **not** sell personal information and do not share it with data brokers or
social networks.

---

## 9. How long information is kept

- **Local game data, ad counters and Pro entitlement:** until you uninstall
  Floblock or clear its app data, or until the entitlement expires.
- **Purchase record on games-backend:** while needed for the entitlement,
  refund/chargeback handling and support, then deleted or anonymised.
- **Ad data held by Google:** for the periods described in Google's policy.

---

## 10. Security

Floblock stores local data using the app's private storage. Ad requests, store
verification and purchase restoration use HTTPS/TLS. The payment service stores
only the purchase record required for entitlement and support and does not store
payment card details. No method of electronic storage is completely secure, but
we work to protect the limited data the game handles.

---

## 11. International transfers

Google, Apple and our hosting provider may process data in countries outside
yours, including the United States and the European Union. They describe their
safeguards in their respective privacy policies.

---

## 12. Your choices and rights

You can:

- **clear local data** by clearing Floblock's app data or uninstalling it;
- **withdraw or change ad consent** through the consent form or device settings;
- **manage or cancel Floblock Pro** in Google Play or the App Store;
- **restore a purchase** from the Floblock Pro screen;
- **ask us a question or request deletion** at **info@mbafadeyi.com**. For a
  purchase-record request, include the store transaction ID if you have it.

Depending on your country, you may also have rights to access, correct, delete,
restrict, or object to processing, and to complain to a data protection
authority. Most local data is deleted directly on your device. For ad data,
contact Google or use the consent controls. California residents have the right
to know, delete, correct, and opt out of the sale or sharing of personal
information. We do not sell personal information.

---

## 13. Changes to this policy

If Floblock's data practices change, we will update this page and the "Last
updated" date. Material changes will also be reflected in the store listing.

---

## 14. Contact

**BlackField**  
Email: [info@mbafadeyi.com](mailto:info@mbafadeyi.com)

---

## Appendix — data inventory

| Data | Source | Stored by | Purpose | Retention |
| --- | --- | --- | --- | --- |
| Best score, sound setting, saved run | Floblock | Device | Remember progress and preference | Until uninstall or data clear |
| Ad-frequency counters and timestamps | Floblock | Device | Respect caps and cooldowns | Until uninstall or data clear |
| Pro entitlement token and expiry | games-backend | Device | Keep Pro active offline | Until expiry or data clear |
| Random device ID | Floblock | Device and games-backend | Link a purchase to this installation | Until purchase record deletion or uninstall |
| Product, store transaction ID, state, expiry | Store / games-backend | games-backend | Verify, restore and support Floblock Pro | While needed for entitlement/support |
| IP address, device/advertising identifiers, ad interactions | Device / Google AdMob | Google | Serving, measuring, capping, and protecting ads | Per Google's policy |
