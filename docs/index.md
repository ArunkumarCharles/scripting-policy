# Privacy Policy — Scripting

_Last updated: 11 June 2026_

> **Before publishing:** review this document, replace anything that doesn't match
> how you actually operate the app, and host it at a public URL — both Google Play
> and the App Store require a privacy policy link at submission time.

Scripting ("the app") is a screenwriting application. This policy describes what
data the app stores and how it is used.

## Data we collect

| Data | Why | Where it lives |
|---|---|---|
| Account: email address, display name (entered directly or provided by Google when you use Google sign-in) | Sign-in and account identification | Supabase (hosted Postgres + Auth) |
| Your content: projects, chapters, paragraphs, and related screenplay metadata | The core function of the app — syncing your writing across devices | On your devices (local database) and in Supabase |
| Error reports: platform (android/ios/desktop/web), app version, error message and stack trace, your user id | Diagnosing crashes and sync failures | Supabase, automatically deleted after 90 days |

The app does **not** collect advertising identifiers, location, contacts, or any
analytics beyond the error reports described above. There are no third-party ad
or analytics SDKs.

## How your data is used

- Your content is used solely to provide the sync feature. It is never read,
  shared, or sold.
- Your email is used only for authentication (and password-reset emails sent by
  Supabase Auth).
- Error reports are used only to fix bugs.

## Storage and security

Data is stored with [Supabase](https://supabase.com) and protected by row-level
security: every database row is scoped to your user id, enforced server-side.
Transport is HTTPS/TLS throughout. Locally, your writing is stored in the app's
private storage on each signed-in device.

## Data retention and deletion

- **Self-service deletion:** Settings → Delete Account permanently removes your
  account, all server-side content, and local data on the device. This is
  immediate and irreversible.
- Sync tombstones and error reports are purged automatically after 90 days.
- You can also request deletion by email (below).

## Children

The app is not directed at children under 13 and does not knowingly collect
data from them.

## Changes

Material changes to this policy will be noted in the app's release notes and
the date above will be updated.

## Contact

Questions or deletion requests: **imaruncharles@gmail.com**
