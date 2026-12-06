---
title: Shinybox privacy policy
permalink: /privacy/
---

[Deutsch](../privacy/de/)

# Shinybox privacy policy

Last updated: 6 December 2026

Shinybox ("the app", package com.gornoka.stickers) is made by Lukas Hennies. This policy explains what happens to data when you use the app.

## Summary
Shinybox has no server, no user accounts, no ads and no analytics or tracking. The developer receives no data from the app.

## Data stored on your phone
Your sticker packs, editor projects, settings, the links you add and, if you set them up, your Telegram and Discord bot details (bot token and name, your Telegram user ID and name, the Discord server's ID and name) are stored in the app's private storage on your phone. Android's cloud backup is turned off for the app; a phone-to-phone transfer when you set up a new phone may copy your packs and settings, but not your bot tokens. On Android 6 and newer the bot tokens are also encrypted with a key that never leaves the phone. Uninstalling the app deletes them, except files you exported (see below).

Backups you create contain your packs, editor projects and settings (not your bot tokens) and are saved where you choose, for example a cloud folder; that provider's privacy policy applies. If you turn on automatic backup, the app writes them to the folder you picked about once a day when something changed, and keeps the newest three. No data reaches the developer.

If the app crashes, it keeps a short technical report on your phone (time, app and Android version, device model and where in the app's code the error happened; no error messages, names, links or tokens). It is only sent if you choose to share it, by mail, a messenger or a GitHub issue you open yourself; the newest three reports are kept.

## When the app goes online
The app only connects over encrypted HTTPS, and only in these cases:
- **Links you add:** to download sticker packs, the app requests the HTTPS links you entered (pack lists and .zip files), when you import them and about once a day while you keep them subscribed or follow them. The server behind a link sees your IP address and the request, as with any download. It is run by whoever published the link, not by the developer.
- **Demo packs (optional):** if you choose “Download more” under “Demo packs”, the app downloads them from GitHub (github.com), which sees your IP address and the request. The demo pack that comes with the app needs no connection.
- **Telegram (optional):** if you set up your own Telegram bot, the app sends the bot token, your Telegram user ID, and the stickers, emojis and names of the packs you upload to Telegram's Bot API (api.telegram.org). To find your user ID, it reads the latest messages sent to your bot. If you turn on automatic updates, packs that changed are uploaded again during the daily update. Telegram's privacy policy applies: https://telegram.org/privacy
- **Discord (optional):** if you set up your own Discord bot, the app sends the bot token, the server ID, and the images and names of the stickers and emojis you sync to Discord's API (discord.com). If you turn on automatic updates, changes are synced during the daily update. Discord's privacy policy applies: https://discord.com/privacy

## Sharing with other apps on your phone
When you add a pack to WhatsApp or Telegram, the app hands the pack's files to that app on your phone; WhatsApp reads them through the app's sticker provider. Exports for Signal, Discord and .zip files are saved where you choose; they stay there after you uninstall the app. What other apps do with the stickers is covered by their own privacy policies.

## Permissions
Internet (downloads and the optional bots), "view network connections" (the daily link update waits for a network) and "run at startup" (to keep the daily link update scheduled after a restart). Images and files come from the system pickers, the camera app, the share menu or the clipboard, only when you choose them; the app has no access to your gallery, camera or files otherwise. The app checks which supported messengers are installed, to show the right buttons; this information does not leave your phone.

## Children
The app is not directed at children under 13.

## Your rights
The developer does not hold any of your data. To delete data, delete it in the app or uninstall it, and delete uploaded sets in Telegram or Discord. Under the GDPR you may complain to a data protection authority.

## Changes
Changes to this policy are published on this page with a new date.

## Contact
Lukas Hennies. Questions about this policy: open an issue at https://github.com/Gornoka/sample_stickery/issues
