---
title: Datenschutzerklärung von Shinybox
permalink: /privacy/de/
lang: de
---

[English](../)

# Datenschutzerklärung von Shinybox

Stand: 6. Dezember 2026

Shinybox („die App“, Paket com.gornoka.stickers) wird von Lukas Hennies entwickelt. Diese Erklärung beschreibt, was mit Daten passiert, wenn du die App nutzt.

## Kurz gesagt
Shinybox hat keinen Server, keine Nutzerkonten, keine Werbung und keine Analyse- oder Tracking-Tools. Der Entwickler erhält keine Daten aus der App.

## Daten auf deinem Handy
Deine Sticker-Packs, Editor-Projekte, Einstellungen, eingetragene Links und, falls eingerichtet, die Angaben zu deinen Telegram- und Discord-Bots (Bot-Token und -Name, deine Telegram-Nutzer-ID und dein Name, ID und Name des Discord-Servers) liegen im privaten Speicher der App auf deinem Handy. Androids Cloud-Backup ist für die App ausgeschaltet; eine Übertragung von Handy zu Handy beim Einrichten eines neuen Geräts kann deine Packs und Einstellungen mitnehmen, aber nicht deine Bot-Tokens. Ab Android 6 sind die Bot-Tokens außerdem mit einem Schlüssel verschlüsselt, der das Handy nie verlässt. Wenn du die App deinstallierst, werden sie gelöscht, außer Dateien, die du exportiert hast (siehe unten).

Sicherungen, die du erstellst, enthalten deine Packs, Editor-Projekte und Einstellungen (nicht deine Bot-Tokens) und werden dort gespeichert, wo du es festlegst, zum Beispiel in einem Cloud-Ordner; dort gilt die Datenschutzerklärung des jeweiligen Anbieters. Wenn du die automatische Sicherung einschaltest, schreibt die App sie etwa einmal am Tag in den gewählten Ordner, sobald sich etwas geändert hat, und behält die neuesten drei. Beim Entwickler kommen keine Daten an.

Wenn die App abstürzt, speichert sie einen kurzen technischen Bericht auf deinem Handy (Uhrzeit, App- und Android-Version, Gerätemodell und die Stelle im Code der App, an der der Fehler passiert ist; ohne Fehlermeldungen, Namen, Links oder Tokens). Er wird nur verschickt, wenn du ihn selbst teilst, per Mail, Messenger oder als GitHub-Issue, das du selbst anlegst; die neuesten drei Berichte werden aufbewahrt.

## Wann die App online geht
Die App verbindet sich nur verschlüsselt per HTTPS und nur in diesen Fällen:
- **Von dir eingetragene Links:** Um Sticker-Packs herunterzuladen, ruft die App die eingetragenen HTTPS-Links auf (Pack-Listen und .zip-Dateien), beim Import und etwa einmal täglich, solange du sie abonniert lässt oder ihnen folgst. Der Server hinter dem Link sieht dabei deine IP-Adresse und die Anfrage, wie bei jedem Download. Er wird von dem betrieben, der den Link veröffentlicht hat, nicht vom Entwickler.
- **Demo-Packs (optional):** Wenn du unter „Demo-Packs“ auf „Mehr laden“ tippst, lädt die App sie von GitHub (github.com) herunter; GitHub sieht dabei deine IP-Adresse und die Anfrage. Das Demo-Pack, das in der App enthalten ist, braucht keine Verbindung.
- **Telegram (optional):** Wenn du einen eigenen Telegram-Bot einrichtest, sendet die App den Bot-Token, deine Telegram-Nutzer-ID sowie Sticker, Emojis und Namen der hochgeladenen Packs an die Bot-API von Telegram (api.telegram.org). Um deine Nutzer-ID zu finden, liest sie die letzten Nachrichten an deinen Bot. Wenn du automatische Updates einschaltest, werden geänderte Packs beim täglichen Update erneut hochgeladen. Es gilt die Datenschutzerklärung von Telegram: https://telegram.org/privacy
- **Discord (optional):** Wenn du einen eigenen Discord-Bot einrichtest, sendet die App den Bot-Token, die Server-ID sowie Bilder und Namen der synchronisierten Sticker und Emojis an die API von Discord (discord.com). Wenn du automatische Updates einschaltest, werden Änderungen beim täglichen Update synchronisiert. Es gilt die Datenschutzerklärung von Discord: https://discord.com/privacy

## Weitergabe an andere Apps auf deinem Handy
Wenn du ein Pack zu WhatsApp oder Telegram hinzufügst, gibt die App die Dateien des Packs an diese App auf deinem Handy; WhatsApp liest sie über den Sticker-Provider der App. Exporte für Signal, Discord und .zip-Dateien werden dort gespeichert, wo du es auswählst, und bleiben dort auch nach dem Deinstallieren. Was andere Apps mit den Stickern tun, regeln deren eigene Datenschutzerklärungen.

## Berechtigungen
Internet (Downloads und die optionalen Bots), „Netzwerkverbindungen abrufen“ (das tägliche Link-Update wartet auf ein Netz) und „nach dem Start ausführen“ (damit das tägliche Link-Update nach einem Neustart weiterläuft). Bilder und Dateien kommen aus den System-Auswahldialogen, der Kamera-App, dem Teilen-Menü oder der Zwischenablage, und nur, wenn du sie auswählst; sonst hat die App keinen Zugriff auf Galerie, Kamera oder Dateien. Die App prüft, welche unterstützten Messenger installiert sind, um die passenden Buttons zu zeigen; diese Information verlässt dein Handy nicht.

## Kinder
Die App richtet sich nicht an Kinder unter 13 Jahren.

## Deine Rechte
Der Entwickler speichert keine Daten von dir. Zum Löschen lösche die Daten in der App oder deinstalliere sie, und lösche hochgeladene Sets bei Telegram oder Discord. Nach der DSGVO kannst du dich bei einer Datenschutz-Aufsichtsbehörde beschweren.

## Änderungen
Änderungen dieser Erklärung werden auf dieser Seite mit neuem Datum veröffentlicht.

## Kontakt
Lukas Hennies. Fragen zu dieser Erklärung: als Issue unter https://github.com/Gornoka/sample_stickery/issues
