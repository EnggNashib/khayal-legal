---
layout: default
title: "Privacy Policy — Khayal"
permalink: /privacy/
---

_Last updated: 25 December 2026_

Khayal helps a family look after an older relative's daily medicines, meals and
exercise. One household shares one account: an adult child sets up the plan, and
the person being cared for marks items as done.

This policy explains what the app stores, why, and how to get rid of it.

**Contact:** engg.nashib@gmail.com

---

## What we collect

We collect only what the app needs to work. There is no advertising, no
analytics profiling, and nothing is sold.

| What | Why | Where it lives |
|---|---|---|
| Mobile number | It is the account name. There is no email, no password to remember. | Server and device |
| A 4-digit PIN | Sign-in. Stored only as an irreversible hash — never as the digits themselves. | Server (hashed) and device (hashed) |
| Medicines, meals and exercises, and their times | This is the plan the app exists to show and remind about. | Server and device |
| Photos of medicine, and voice recordings made by the carer | So a person who cannot read still knows what to take. | Server and device |
| A record of which items were marked done, and when | So the family can see the day went normally. | Server and device |
| Device name, and whether a device is the cared-for person's | To send alarms to the right phone and the daily summary to the other one. | Server and device |
| Whether an alarm rang and whether it was answered | To tell "the reminder never arrived" apart from "it was ignored". Those need opposite responses. | Server and device |

### Health data

Medicines and meal plans are **health information**. We treat them as sensitive:
they are only ever visible to the household's own account, enforced by database
row-level security, and they are never shared with anyone else.

### What we do not collect

No location. No contacts. No microphone or camera access except when the carer
deliberately records a clip or takes a photo for the plan. No advertising
identifiers. No third-party analytics or tracking SDKs.

## How it is stored and protected

Data is held in a Supabase (PostgreSQL) project and its file storage, encrypted
in transit over HTTPS and at rest by the provider. Access is restricted per
household by row-level security, so one account cannot read another's rows.

A copy also lives on each phone, so the app keeps working with no signal. That
copy is inside the app's private storage, which other apps cannot read.

## Sharing

We do not sell data and we do not share it for advertising. Data is processed
only by the infrastructure needed to run the service:

- **Supabase** — database, authentication and file storage
- **Expo Push / Google Firebase Cloud Messaging** — delivery of the carer's
  notifications
- **Sentry** — crash reports, if enabled in a given build

We will disclose data if required by law.

## How long we keep it

As long as the account exists. Delete the account and it goes — see below.

## Deleting your account and data

**In the app:** open the plan section, then Settings, then
"Delete account and all data". It asks once to confirm, then erases the
household permanently: medicines, meals, exercise, voice clips, photos, the
record of doses taken, and the account itself.

**If you have uninstalled the app:** email **engg.nashib@gmail.com** from any
address, with the mobile number the account uses. We will delete the account and
confirm within 30 days.

Deletion is permanent and covers both the server and the device. We keep nothing
afterwards except what the law requires us to keep.

## Children

Khayal is not intended for children and we do not knowingly collect data from
them.

## Not medical advice

Khayal is **not a medical device** and does not diagnose, treat, cure, or prevent
any medical condition. It is a reminder tool. Always consult a qualified
healthcare professional about medicines or treatment.

## Changes

If this policy changes materially we will update the date at the top and, where
the change is significant, say so in the app.

## Contact

Questions, or a deletion request: **engg.nashib@gmail.com**
