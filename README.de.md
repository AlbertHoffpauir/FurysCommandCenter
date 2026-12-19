# Fury's Command Center

[English](README.md) | **Deutsch** | [Français](README.fr.md) | [Español](README.es.md) | [Русский](README.ru.md) | [日本語](README.jp.md) | [简体中文](README.zh.md)

*Maschinelle Übersetzung des englischen README. Bei Abweichungen gilt das englische Original. Das Addon zeigt seine Texte in der Sprache deines Spielclients.*

**KI-Hinweis:** Der Code dieses Addons wurde mit Hilfe eines KI-Programmierassistenten (Claude von Anthropic) nach meinen Entwürfen und Anweisungen geschrieben. Ich teste jede Version im Spiel in meinen eigenen Gilden, bevor sie erscheint, und ich pflege sie. Bitte melde jedes Problem in den Kommentaren.

**Alle Addons von Fury an einem Ort, und auf einen Blick, was dich braucht.**

Wartende Gildenbewerbungen, Bankwarnungen, offene Schriebe, ein fast volles Inventar: Wie siehst du das alles, ohne fünf Fenster zu öffnen? Das Command Center bringt es auf eine kleine Leiste mit Symbolen und ein Fenster. Klicke auf ein Symbol, und das richtige Addon öffnet sich genau an der Stelle.

Es funktioniert mit jedem Fury-Addon, das du hast. Furys Addons funktionieren auch ohne es.

## Was du brauchst

Du brauchst zwei kleine Bibliotheken. Sie sind kostenlos, und ohne sie lädt das Addon nicht. Minion 3 fügt Bibliotheken nicht von selbst hinzu, also suche jede in Minion und installiere sie.

- [LibAddonMenu-2.0](https://www.esoui.com/downloads/info7-LibAddonMenu.html) (Version 43 oder neuer). Sie erstellt die Einstellungsseite.
- [LibFury](https://www.esoui.com/downloads/info5161-LibFury.html) (2026.12.17.06 oder neuer). Sie enthält den Look, die Fenster und Einstellungsfenster, die alle Fury-Addons teilen.

Das Addon ist für Tastatur und Maus gemacht. Für den Gamepad-Modus ist es weder gebaut noch getestet.

## Deine ersten fünf Minuten

1. Installiere das Addon und die zwei Bibliotheken, dann starte das Spiel.
2. Logge dich ein. Die Leiste erscheint oben am Bildschirm, wenn dein Mauszeiger sichtbar ist (öffne ein beliebiges Menü, um sie zu sehen).
3. Gib `/fury` im Chat ein und drücke Enter. Das Fenster öffnet sich.
4. Beim ersten Mal öffnet sich auch die Anleitung **Hier starten**. Folge ihr. Sie dauert etwa zwei Minuten.
5. Zieh die Leiste an ihrer violetten Linie dorthin, wo du sie haben willst.

Die Leiste und ihre nützlichsten Symbole sind von Anfang an an. Wer das Command Center installiert, will es haben. Alle anderen Symbole und der Posteingang starten ausgeschaltet.

## Die Anleitung „Hier starten“

„Hier starten“ ist eine kurze Tour, die dich Schritt für Schritt durch das Addon führt. Jeder Schritt hat eine Idee und ein paar Zeilen zum Lesen. Die meisten Schritte haben echte Schalter und Knöpfe, damit du unterwegs ausprobieren kannst. Was du in der Anleitung einstellst, ist wirklich eingestellt.

- Sie öffnet sich von selbst, wenn du das Fenster zum ersten Mal öffnest.
- Du kannst jederzeit **Zurück**, **Weiter** oder **Überspringen**.
- Der letzte Schritt sagt dir, was an ist. Nichts davon braucht ein Neuladen.
- Nochmal? Klicke auf **Hier starten** in der Titelleiste des Fensters, oder gib `/fury start` ein.

Die Schritte: was das Command Center tut, die Leiste, wie man die Leiste benutzt, das Aussehen, die eingebauten Kacheln, das große Fenster, der Posteingang, der Tarnmodus und die Uhr.

## Die Leiste

Die Leiste ist eine kleine Reihe von Symbolen, die du überall auf den Bildschirm legen kannst, als Zeile oder Spalte. Deine Fury-Addons stehen darauf von A bis Z. Jedes Symbol darauf heißt **Kachel**. Eine Kachel zählt eine Sache, die dich braucht.

- **Lass die Maus** auf einer Kachel ruhen, um zu sehen, was sie zählt.
- **Linksklick** auf eine Kachel: Ihr Addon öffnet sich genau an der Stelle.
- **Rechtsklick** auf eine Kachel: Die Einstellungen dieses Addons öffnen sich.
- **Umschalt+Klick** auf eine Kachel: ein kleines Menü. Die Extras der Kachel, sie von der Leiste nehmen, und die Optionen der Leiste.
- **Rechtsklick auf das eigene Symbol des Command Centers** (das erste) für die Optionen der Leiste.
- Eine Kachel ohne Aufgabe ist abgedunkelt. Eine Kachel mit einer Zahl will dich.
- Ein Addon ohne Kachel auf der Leiste kann stattdessen einen einfachen Knopf bekommen, damit du es trotzdem dort öffnen kannst.
- Zieh die Leiste an ihrer violetten Linie. Sperre sie, wenn sie richtig sitzt.
- Im Kampf wird sie ausgeblendet, außer du schaltest das aus.

**Ein Symbol pro Addon (optional).** Statt eines Symbols pro Kachel kann die Leiste ein Symbol pro Fury-Addon zeigen, mit der Zahl seiner Dinge, die dich brauchen. Ein Addon mit etwas Dringendem bekommt einen Ring und ein „!“. Lass die Maus auf einem Symbol ruhen für seine Liste, jede Zeile mit eigenem Knopf. **Den obersten Punkt ausschreiben** schreibt das Dringendste ans Ende der Reihe. Beides startet ausgeschaltet.

## Das Fenster

Gib `/fury` ein oder klicke auf das eigene Symbol des Command Centers auf der Leiste. Zieh an einer Kante, um die Größe zu ändern. Es hat drei Reiter.

- **Brücke:** alles, was dich braucht, aus jedem Fury-Addon, in einer Liste. Das Dringendste zuerst, markiert als Dringend oder Zu tun, mit Wort und Symbol. Jede Zeile hat einen Knopf, der dich an die richtige Stelle bringt. Darunter listet **Gut zu wissen** die Kacheln, die nur berichten. Daneben zeigt **Demnächst** die nächsten 7 Tage: Zurücksetzungen, den Wechsel der Gildenhändler, Forschung und Reiten auf diesem Charakter. Oben: dein Gold, Inventar, Bank und Reset-Timer.
- **Addons:** eine Karte für jedes Fury-Addon, das du hast. Jede Zeile sagt, was es beobachtet, mit der Zahl in Farbe, etwa „2 offene Bewerbungen“ oder „4 offene Schriebe auf 2 Charakteren“. Oben steht „Alles klar“ oder wie viele dich brauchen. Kleine Links zum Öffnen und zu den Einstellungen. Unter den Karten: die Fury-Addons, die du noch nicht hast, jeweils mit einem Knopf zu ihrer ESOUI-Seite.
- **Posteingang:** Dinge, die passiert sind, während du nicht hingeschaut hast. Siehe unten.

## Was die Kacheln zeigen

Jedes Addon fügt seine eigenen Kacheln hinzu. Kacheln mit „von Anfang an“ sind an, sobald du installierst. Alle anderen starten ausgeschaltet. Schalte Kacheln in den Einstellungen des Command Centers ein oder aus, in der Box mit dem Namen des Addons.

- **Eingebaut (kein anderes Addon nötig):** Inventar fast voll, Ausrüstung muss repariert werden, Waffenladung niedrig, ungelesene Post, Reitlektion bereit und Fertigkeitspunkte zum Ausgeben. Alle starten ausgeschaltet. Inventarplatz entfällt, solange Fury's Inventory Ledger installiert ist, und Reiten und Fertigkeitspunkte, solange Fury's Character Tracker installiert ist, damit nichts doppelt erscheint.
- **Fury's Account Sync:** Accounts nicht synchron (von Anfang an), und wann du zuletzt synchronisiert hast.
- **Fury's Character Tracker:** heute offene Schriebe und übrige tägliche Bestrebungen (beide von Anfang an), und Bereit für dich: freie Forschungsplätze, Reitlektionen, tägliche Belohnungen, Fertigkeitspunkte zum Ausgeben und übrige Wochenaufgaben.
- **Fury's Guild Toolset:** offene Bewerbungen, neue Bankwarnungen, fällige Verwarnung oder Herabstufung, neue Bank-Hopper und automatische Aktionen zum Prüfen (alle von Anfang an). Außerdem Gildenbanken, inaktive Mitglieder, beobachteter Spieler beigetreten, Verlosung, wartende Jahrestage und Händlerverkäufe dieser Woche.
- **Fury's Inventory Ledger:** wenig Platz in Inventar oder Bank, knappe Materialien, Gold auf allen Charakteren und bald endende Angebote.
- **Fury's Quality of Life:** Quality of Life braucht dich, und Kampflog an.
- **Fury's Tank Toolset:** Widerstand über dem Maximum.

## Der Posteingang (optional)

Kacheln zählen, was dich gerade braucht. Der Posteingang hält eine Liste dessen, was passiert ist, während du nicht hingeschaut hast: eine automatische Herabstufung, ein beobachteter Spieler ist beigetreten, Forschung fertig. Das Symbol des Command Centers auf der Leiste zeigt, wie viele ungelesen sind. Zeilen bleiben 14 Tage, höchstens 100. Schalte ihn ein unter Einstellungen des Command Centers > Posteingang oder in der Anleitung „Hier starten“. Öffne ihn mit `/fury inbox`.

## Tarnmodus (optional)

Für Kurse, Streams und Bildschirmfreigabe. Ein Schalter lässt jedes Fury-Addon die Accounts und Charaktere auf deiner Liste als „Hidden“ schreiben und Gold als Punkte. Ein Abzeichen „Stealth on“ ist zu sehen, solange er an ist.

1. Öffne Einstellungen des Command Centers > Tarnmodus.
2. Gib die zu versteckenden Accounts und Charaktere in das Feld ein, einen pro Zeile.
3. Schalte ihn ein mit dem Schalter dort, mit `/fury stealth`, mit seiner Taste oder mit dem Tarn-Knopf auf der Leiste (schalte diesen Knopf in derselben Box ein).

Er gilt nur für Furys Addons. Er kann die Bildschirme des Spiels (Gildenliste, Freundesliste, Post, Charakterauswahl, Addon-Liste und Tastenbelegung), Addons anderer Autoren, deinen Chat und Programme außerhalb des Spiels nicht verstecken. Prüfe diese selbst, bevor du deinen Bildschirm teilst.

## Einstellungen

Öffne sie mit dem Zahnrad im Fenster, unter Einstellungen > Erweiterungen > Fury's Command Center oder mit `/fury settings`. Jeder Teil hat seine eigene Box. Klicke auf eine Box, um sie zu öffnen.

- **Die Leiste:** zeigen, auch ohne Mauszeiger zeigen, im Kampf ausblenden, Knöpfe für Addons ohne Kachel, ein Symbol pro Addon, den obersten Punkt ausschreiben, leere Kacheln ausblenden, Zeile oder Spalte, größere Symbole, sperren und Position zurücksetzen.
- **Datum und Uhrzeit:** eine 24-Stunden-Uhr für jedes Fury-Addon.
- **Posteingang:** Nachrichten deiner Fury-Addons behalten, und den Posteingang öffnen.
- **Tarnmodus:** der Schalter, die zu versteckenden Namen, Gold verstecken und der Knopf auf der Leiste.
- **Chatnachrichten:** wie viele Chatzeilen Fury-Addons ausgeben: Alle, Nur wichtige oder Keine.
- **Kacheln:** eine Box für die eingebauten Kacheln und eine Box für jedes Fury-Addon, das du hast.

Einstellungen werden einmal für den ganzen PC gespeichert, in `SavedVariables/FurysCommandCenter.lua`.

## Befehle und Tasten

`/fcc` macht dasselbe wie `/fury`.

- `/fury` öffnet oder schließt das Command Center auf dem zuletzt benutzten Reiter
- `/fury start` die Anleitung „Hier starten“
- `/fury bridge`, `/fury addons`, `/fury inbox` öffnen diesen Reiter
- `/fury strip` Leiste zeigen oder ausblenden
- `/fury stealth` Tarnmodus ein- oder ausschalten
- `/fury settings` die Einstellungsseite
- `/fury demo` vier Testkacheln auf der Leiste zum Ausprobieren. Nach einem Neuladen sind sie weg.

**Tasten:** Drücke Esc, klicke auf **Steuerung**, dann auf **Fury's Addons**. Unter **Fury's Addons** gibt es eine Taste für das Fenster und eine für die Leiste. Sie starten ohne Belegung.

## Fragen

**Wie verschiebe ich die Leiste?** Zieh an ihrer violetten Linie. Rechtsklick auf das eigene Symbol des Command Centers (das erste) für die Optionen der Leiste: sperren, als Spalte, oder ausblenden.

**Eine Kachel zeigt 0 und ist abgedunkelt.** Dort braucht dich nichts. Schalte **Kacheln ohne Inhalt ausblenden** unter Einstellungen des Command Centers > Die Leiste ein, wenn du sie nicht sehen willst.

**Ich sehe die Leiste nicht.** Dein Mauszeiger muss sichtbar sein (öffne ein Menü), außer **Leiste auch ohne Mauszeiger zeigen** ist an. Prüfe auch, ob **Leiste zeigen** an ist, oder gib `/fury strip` ein.

**Ich habe Fury's Addons Menu benutzt.** Das Command Center kann alles, was es konnte, und mehr. Das Addons Menu ist eingestellt: Du kannst es deinstallieren.

## Downloads

[ESOUI](https://www.esoui.com/downloads/info5131.html) oder Minion. Zum Installieren von Hand kopiere den Ordner `FurysCommandCenter` nach `Documents/Elder Scrolls Online/live/AddOns/`.

## Für Addon-Autoren

Dieser Teil richtet sich an Entwickler und steht vollständig im [englischen README](README.md#for-addon-authors).

## Mehr von Fury

- [Fury's Account Sync](https://www.esoui.com/downloads/info5106.html): Bring deine anderen Accounts auf diesem PC auf den Stand deines Hauptaccounts: Einstellungen, Tastenbelegung, Addon-Einstellungen und Builds.
- [Fury's Armory Toolset](https://www.esoui.com/downloads/info5236-FurysArmory.html): Mehr Builds, als das Arsenal Plätze hat: unbegrenzt viele Varianten von Fertigkeiten, Leisten, Attributen, Ausrüstung und Championpunkten, geladen mit einer Schritt-für-Schritt-Checkliste.
- [Fury's Character Tracker](https://www.esoui.com/downloads/info5078.html): Jeder Charakter auf einer Tafel: Fertigkeitslinien, Handwerk, Forschung, tägliche Schriebe, Geldbörse und Ausrüstung.
- [Fury's Guild Toolset](https://www.esoui.com/downloads/info5063.html): Ein Werkzeugkasten für Offiziere: Bankwarnungen, Mitglieder- und Inaktivitätsberichte, Händler-Wochensummen, Verlosungen, Event-Anmeldungen und Anwerbung.
- [Fury's Inventory Ledger](https://www.esoui.com/downloads/info5099.html): Jeder Gegenstand, den du besitzt, in einer Liste, über alle Charaktere, die Bank und deine Häuser, mit Export nach Excel.
- [Fury's Quality of Life](https://www.esoui.com/downloads/info5115.html): Kleine Annehmlichkeiten für jeden Tag: Alles auswählen beim Verwerten, ein Anbiss-Alarm beim Angeln mit dem richtigen Köder, ein Warteschlangen-Alarm und eine Sperre für alles, was du trägst.
- [Fury's Tank Toolset](https://www.esoui.com/downloads/info5134-FurysTankTools.html): Für Tanks: eine Warnung, wenn dein Ziel nicht verspottet ist, eine Spott-Liste mit Timern, ein Messgerät, eine Seite mit deiner Schadensminderung gegen die Obergrenzen und eine vollständige Auswertung jedes Kampfes, die du speichern kannst.

Alle kostenlos auf ESOUI und in Minion.

## Lizenz

Kostenlos zu nutzen und zu teilen für nichtkommerzielle Zwecke unter der PolyForm Noncommercial License 1.0.0 (siehe [LICENSE](LICENSE)). Verkauf oder jede andere kommerzielle Nutzung braucht eine eigene Lizenz vom Autor.

Fehlerberichte und Ideen sind hier in den Issues willkommen.
