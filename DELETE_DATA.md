# Torn Plus — Data Deletion

How to request deletion of data collected by **Torn Plus** (developer: **Thunderkill**), a companion
app for the game Torn.

## How to request that your data be deleted

Torn Plus has **no user accounts**. The only data collected is anonymous diagnostics tied to a
random app-installation identifier — never to your name or your Torn account. To request deletion:

1. Email **xthunderkill@gmail.com** with the subject **"Torn Plus — delete my data"**.
2. If your version of the app shows a Firebase installation ID under **Settings → About**, include
   it so we can target your records. (If it doesn't, just say so — see the note below.)
3. We delete the associated data within **30 days** and reply to confirm.

You can also stop all collection yourself at any time by **uninstalling the app**, or by turning off
**"Send usage & crash data"** in Settings (if available in your version).

## What data is collected, deleted, and kept

| Data | Collected by | Deleted on request | Automatic deletion |
|---|---|---|---|
| Crash logs & diagnostics | Firebase Crashlytics | Yes | ~90 days |
| App interactions (screens/sessions), coarse IP-based location, app-instance ID | Firebase Analytics | Yes | User-level data per our retention setting (default 2 months) |
| Your Torn API key | Stored only on your device | n/a | Never leaves your device except to Torn's official API; removed when you clear it in Settings or uninstall |

Torn Plus does **not** collect your name, email address, phone number, contacts, precise location,
or any login credentials.

> Because the analytics/crash data is anonymous, a request without an installation ID is honored by
> removing what we can attribute to your report plus the automatic retention limits above;
> uninstalling guarantees no further collection.

_Last updated: 2026-06-02 · Contact: xthunderkill@gmail.com_
