---
title: Privacy Policy — VPS Check
lang: en
permalink: /privacy-policy/
---

# Privacy Policy — VPS Check

Last updated: December 29, 2026

VPS Check is an independent, **unofficial** Android app that tracks the availability of OVHcloud VPS and Hetzner Cloud
servers. It is not affiliated with, endorsed or sponsored by either company.

**Publisher**: Maketo593 — **Contact**: maketo593@gmail.com

## Summary
- No account, no ads, no usage analytics, no tracking.
- Your settings (filters, currency, language, alerts) stay **on your phone**.
- We collect **no personal data** and store none on our servers.

## Data processed

### On your phone (local storage)
Watch filters, currency and tax display, language, whether alerts are on, the last stock read, and a technical list
of alerts already shown (de-duplication, a few minutes). This data never leaves the device and is removed when you
uninstall the app.

### Network requests made by the app
- **OVHcloud public API**: the app reads stock and the price catalogue (no authentication). As with any web request,
  OVHcloud sees your device's IP address. See OVHcloud's privacy policy.
- **Firebase Realtime Database (Google)**: the app reads Hetzner stock and prices there, published by our server,
  even if you do not turn alerts on. It sends nothing about you; as with any web request, Google sees your device's
  IP address. Hetzner receives no request from your phone.
- **Firebase Cloud Messaging (Google)**: used to receive alerts (see below).

### Restock alerts
When you turn alerts on, the app subscribes to a **Firebase Cloud Messaging topic** shared by all users. A server we
run checks stock every 1 to 2 minutes and publishes changes to that topic, **without knowing who receives them**.
- The **server stores no device identifier, token or user IP address**, and does not know your filters: they are
  applied on your phone.
- To deliver messages, Google (Firebase Cloud Messaging and Firebase Installations) assigns the app an installation
  ID and a registration token, and processes your IP address. This processing is carried out by Google under its
  [privacy policy](https://policies.google.com/privacy) and Firebase terms.
- Firebase analytics are **disabled**. The subscription is removed when you turn alerts off.

### Notification permission
Android 13+ asks for permission to show notifications; it is used only for alerts.

## What we do not do
We do not sell or share data, show ads, build profiles, or collect location, contacts or advertising IDs.

## Retention and deletion
Nothing is kept on our server. To remove the data on your phone: turn alerts off (unsubscribes), then uninstall the
app or clear its data in Android settings.

This does not erase the installation identifier that Google (Firebase) assigned if you turned alerts on. It contains
neither your name nor your e-mail address. Google keeps and deletes it according to its own rules (see its privacy
policy, linked above).

## Your rights
Since we hold no personal data about you, there is nothing to access or erase on our side. For questions, or to
exercise your GDPR rights regarding data processed by Google, see its policy or write to us: maketo593@gmail.com.

## Children
The app is not specifically directed at children and collects no data.

## Changes
Any change will be posted on this page with a new date. French version:
[Politique de confidentialité]({{ '/politique-de-confidentialite/' | relative_url }}).
