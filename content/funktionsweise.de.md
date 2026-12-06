---
title: "Funktionsweise"
description: "Wie die App Stundenplan sich bei deiner Universität anmeldet, deinen Stundenplan synchronisiert und was auf deinem Gerät bleibt."
---
Stundenplan zeigt dir deine Lehrveranstaltungen in einer übersichtlichen Wochenansicht. Dazu arbeiten zwei Teile zusammen: die App auf deinem Gerät und unser Server. Die App ist im Grunde selbst ein Browser. Sie ruft deinen Stundenplan direkt von deinem Gerät aus bei deiner Universität ab, so wie du es sonst im Browser tun würdest. Unser Server kennt die Systeme der Universitäten und erstellt aus ihren Antworten deinen Stundenplan.

## Anmeldung

Du meldest dich einmal mit deinem Universitätskonto an. Wie das geht, hängt von deiner Universität ab.

Bei einer Anmeldung mit Passwort gibst du deine Zugangsdaten in der App ein. Die App legt sie im geschützten Speicher deines Geräts ab. Dein Passwort wird ausschließlich an das Anmeldesystem deiner Universität übermittelt, niemals an uns.

Bei einer Anmeldung im Browser öffnet die App die Anmeldeseite deiner Universität. Dort meldest du dich wie gewohnt an, einen zweiten Faktor eingeschlossen. Dein Passwort erhält die App dabei nicht. Die Cookies der Anmeldung legt sie im geschützten Speicher deines Geräts ab.

Läuft eine Anmeldung ab, erneuert die App sie nach Möglichkeit selbst. Hast du dein Passwort bei deiner Universität geändert, fragt dich die App nach dem neuen.

## Synchronisierung

Bei einer Synchronisierung wechseln sich App und Server ab:

1. Die App fragt unseren Server, welche Anfragen sie senden soll.
2. Sie sendet diese Anfragen direkt von deinem Gerät an die Systeme deiner Universität.
3. Die Antworten der Universität gibt sie an unseren Server weiter.
4. Der Server antwortet mit weiteren Anfragen oder, am Ende, mit deinem fertigen Stundenplan.

Unser Server wendet sich nie selbst an eine Universität. Er erhält weder dein Passwort noch die Cookies deiner Anmeldung. Die Antworten deiner Universität verarbeitet er nur, solange er die Anfrage beantwortet. Er speichert und protokolliert keine davon. Stellt deine Universität einen persönlichen Kalender-Link bereit, sieht der Server ihn während der Synchronisierung, speichert ihn aber ebenfalls nicht.

Die App synchronisiert, wenn du sie öffnest und der Stundenplan älter als das gewählte Intervall ist. Das Intervall wählst du unter „Einstellungen → Synchronisierung“, voreingestellt sind 24 Stunden. Im Hintergrund synchronisiert die App nie. Ohne Internetverbindung zeigt sie die zuletzt synchronisierte Woche.

## Regeln der App

Einige Regeln sind Teil der App, und unser Server kann sie nicht ändern:

- Die App sendet Anfragen nur verschlüsselt (https) und nur an die Adressen deiner Universität und ihres Anmeldesystems, die in der App festgelegt sind.
- Dein Passwort sendet sie nur an das Anmeldesystem deiner Universität.
- Cookies bleiben auf deinem Gerät. Wie ein Browser sendet die App sie nur an die Seiten, für die sie gelten, nie an unseren Server.

## Warum ein Server

Die Universitäten bieten für Stundenpläne keine offizielle Schnittstelle. Ändert eine Universität ihre Anmeldung oder das Format ihrer Daten, muss sich Stundenplan darauf einstellen. Ohne unseren Server bräuchtest du dafür jedes Mal ein App-Update. So passen wir meist nur unseren Server an, und die App auf deinem Gerät funktioniert ohne Update wieder. Ist unser Server nicht erreichbar, kann die App nicht synchronisieren und zeigt die zuletzt synchronisierte Woche.

## Was auf deinem Gerät bleibt

Deine Anmeldungen, die gespeicherten Stundenpläne und deine persönlichen Daten werden auf deinem Gerät gespeichert, nicht auf unserem Server. Persönliche Daten sind deine Kurznamen, Farben, Notizen, ausgeblendeten Lehrveranstaltungen, eigenen Termine und Einstellungen. Sie bleiben bei jedem Update und bei „Abmelden“ erhalten. „Einstellungen → Alle Daten löschen“ löscht sie mit allem anderen.

Welche Daten genau verarbeitet werden und welche Rechte du hast, steht in der [Datenschutzerklärung]({{< ref "datenschutz" >}}). Antworten auf häufige Fragen findest du unter [Support]({{< ref "support" >}}).
