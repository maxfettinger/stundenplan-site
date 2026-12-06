---
title: "How it works"
slug: "how-it-works"
description: "How the Stundenplan app signs in to your university, syncs your timetable and what stays on your device."
---
Stundenplan shows your courses in a clear week view. Two parts work together for this: the app on your device and our server. The app is essentially a browser itself. It retrieves your timetable from your university directly from your device, just as you would otherwise do in a browser. Our server knows the universities' systems and turns their responses into your timetable.

## Signing in

You sign in once with your university account. How you do that depends on your university.

With a password sign-in, you enter your user name and password in the app. The app keeps them in your device's protected storage. Your password is sent only to your university's sign-in service, never to us.

With a sign-in in the browser, the app opens your university's sign-in page. You sign in there as usual, second factor included. The app never receives your password. It keeps the sign-in's cookies in your device's protected storage.

When a sign-in expires, the app renews it by itself where it can. If you have changed your password at your university, the app asks you for the new one.

## Syncing

During a sync, the app and the server take turns:

1. The app asks our server which requests to send.
2. It sends these requests from your device directly to your university's systems.
3. It passes your university's responses on to our server.
4. The server answers with further requests or, at the end, with your finished timetable.

Our server never contacts a university itself. It receives neither your password nor your sign-in's cookies. It handles your university's responses only while it answers the request. It stores and logs none of them. If your university provides a personal calendar link, the server sees it during a sync but doesn't store it either.

The app syncs when you open it and the timetable is older than the interval you chose. You choose the interval under “Settings → Sync”, with 24 hours as the default. The app never syncs in the background. Without an internet connection, it shows the week it last synced.

## The app's rules

Some rules are part of the app, and our server can't change them:

- The app sends requests only over an encrypted connection (https) and only to the addresses of your university and its sign-in service, which are fixed in the app.
- It sends your password only to your university's sign-in service.
- Cookies stay on your device. Like a browser, the app sends them only to the pages they belong to, never to our server.

## Why a server

The universities offer no official interface for timetables. When a university changes its sign-in or its data format, Stundenplan has to adapt. Without our server, you would need an app update each time. This way, we usually only change our server, and the app on your device works again without an update. If our server can't be reached, the app can't sync and shows the week it last synced.

## What stays on your device

Your sign-ins, your stored timetables and your personal data are kept on your device, not on our server. Personal data means your short names, colours, notes, hidden courses, own events and settings. It survives every app update and “Sign out”. “Settings → Delete all data” deletes it along with everything else.

The [privacy policy]({{< ref "datenschutz" >}}) sets out exactly which data is processed and what rights you have. Answers to common questions are on [Support]({{< ref "support" >}}).
