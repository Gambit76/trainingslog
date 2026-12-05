# Trainingslog-App

iPhone-Web-App (PWA) als Frontend für das Google Sheet **Trainingslog**. Läuft eigenständig über GitHub Pages, liest Trainingsplan und Log und schreibt Sätze direkt ins Sheet. Funktioniert auch offline.

## Aufbau

| Pfad | Zweck | Wo es läuft |
|---|---|---|
| `index.html` | Die komplette App (Oberfläche + Logik) | GitHub Pages |
| `sw.js` | Offline-Cache. **Bei jeder Änderung `VERSION` hochzählen** | GitHub Pages |
| `manifest.webmanifest`, `icons/` | Name und Icon auf dem Home-Bildschirm | GitHub Pages |
| `apps-script/info.txt` | Verweis: `Api.gs` liegt im privaten Repo `Gambit76/apps-script` (Ordner `trainingslog/`) | Apps Script im Sheet, **neben** dem bestehenden `Code.gs` |
| `docs/Einrichtung.md` | Ersteinrichtung Schritt für Schritt | – |
| `docs/APP-STANDARD.md` | Gemeinsamer Design- und Technik-Standard der drei Apps (hell/dunkel, Einstellungen, Versionen) | – |

Im Repo liegen **keine** Zugangsdaten. Web-App-URL und Schlüssel werden nur in der installierten App auf dem iPhone gespeichert.

## Update veröffentlichen

1. Dateien ändern.
2. In `sw.js` die Zeile `const VERSION = "trainingslog-vN"` um eins erhöhen.
3. Committen und pushen:
   ```bash
   git add -A
   git commit -m "Kurze Beschreibung"
   git push
   ```
4. Nach 1–2 Minuten ist die neue Version online. App auf dem iPhone **zweimal** öffnen.

**Änderungen an `Api.gs` (privates Repo `Gambit76/apps-script`)** landen nicht automatisch im Sheet: Inhalt im Apps-Script-Editor in die Datei `Api` kopieren, speichern, dann **Bereitstellen → Bereitstellungen verwalten → Bearbeiten → Version: Neue Version → Bereitstellen** (URL bleibt gleich).

## Funktionen (Stand v9)

- **Eintragen:** Datum (heute), Workout A/B im Wechsel, Übungen aus dem Blatt „Trainingsplan“, gruppiert nach Supersätzen.
- **Auswahlräder** für Gewicht (fest 0,5-kg-Schritte) und Wiederholungen. Vorbelegt mit dem Wert vom letzten Mal (grau). Rad öffnen und schließen übernimmt ihn, „–“ ganz oben leert, „Anderer Wert …“ ganz unten für freie Eingabe.
- **Speichern** ist sofort lokal gesichert und wird ins Sheet übertragen, offline sobald wieder Netz da ist. Gleiches Datum + Workout + Übung überschreibt die vorhandene Zeile (auch vom Button angelegte), keine Duplikate.
- **Empfehlung fürs nächste Mal (v9, ab v20 mit Treppe):** Pro Übung ein Kasten „↑ Steigern / → Halten / ↓ Zurück“ mit Begründung, Gewicht je Runde (z. B. „26 · 26 · 28 kg“). Die Räder sind mit der Empfehlung vorbelegt, „Empfehlung übernehmen“ füllt alle drei Sätze. Regeln (doppelte Progression nach der Notiz „Progressionsregel“, Wdh.-Bereich aus Spalte „Wdh.“ im Trainingsplan), entschieden wird pro Runde:
  - Gerade Sätze, alle 3 an der Obergrenze → Treppe startet: nur Runde 3 aufs nächste Gewicht, Runde 1+2 bleiben. Seitheben und Reverse Flys erst, wenn alle 3 Sätze mit gleichem Gewicht an der Obergrenze lagen.
  - Gerade Sätze im Bereich → halten, Ziel 3 × Obergrenze.
  - Treppe läuft (gemischte Gewichte): Halten alle Runden mit dem höchsten Gewicht die Untergrenze, zieht die nächste Runde mit (3, dann 2, dann 1).
  - Fällt eine Runde unter die Untergrenze, geht nur diese Runde zurück aufs vorige Gewicht (höchstens eine Stufe), die anderen bleiben – erst beim zweiten Mal in Folge mit demselben Gewicht oder bei mehr als 2 Wdh. darunter; beim ersten Mal wird gehalten (Toleranz, v26).
  - Stufe je Gerät (Spalte „Gerät“ im Trainingsplan, sonst Übungsname): Station/Kabelzug 5 kg, SZ-Stange 2,5 kg, Smartlock 2 kg, einzelne Kurzhanteln 2,5 kg. Feste Stufen pro Übung über `STEP_OVERRIDE` in `index.html`.
- **Verlauf:** letzte 30 Einheiten.
- **Mobility:** Checkbox „Mobility-Routine gemacht“ am Ende von Workout A/B oder eigener Tab mit Schalter pro Tag und 14-Tage-Übersicht. Im Sheet als Zeile mit Workout „Mobility“, Spalte J = ✓.
- **Übungen:** Nachschlagewerk mit Strichfiguren (Start/Ende) und Ausführungshinweisen für alle Übungen aus Workout A, B und der Mobility-Routine. Statisch in `index.html` (`EXERCISES`), läuft offline.
- **Display an:** Schalter oben neben „Aktualisieren“. Hält den Bildschirm in den Reitern Eintragen, Mobility und Übungen wach (Screen Wake Lock, braucht iOS 18.4 oder neuer in der installierten App). In Verlauf und Statistik schaltet sich der Bildschirm normal aus. Einstellung wird gemerkt.
- **Statistik:** Workouts, Gesamtvolumen, letzte 4 Wochen vs. davor, Volumen pro Einheit (A/B), pro Woche/Monat, Kraftentwicklung je Übung als geschätztes Max (Epley: Gewicht × (1 + Wdh./30), Wdh. über 12 zählen nicht mit, bester Satz je Einheit) plus Top-Gewicht, ganz oben. Volumen = Σ Gewicht × Wiederholungen (wie im Sheet-Dashboard) steht darunter als Nebenwert.

## Versionen

- **v1** – Eintragen, Verlauf, Offline-Warteschlange
- **v2** – Auswahlräder, Statistik-Tab
- **v3** – Feste 0,5-kg-Schritte
- **v4** – Räder mit Wert vom letzten Mal vorbelegt
- **v5** – Mobility-Routine: Checkbox am Ende von Workout A/B und eigener Tab für separate Einträge (nur ob und wann, Spalte J „Gemacht“; braucht neue `Api.gs`)
- **v6** – Reiter „Übungen“ mit Schaubildern und Ausführungshinweisen
- **v7** – Checkbox „Mobility-Routine gemacht“ ohne „im Anschluss“, Mobility-Übung „L-Sit mit Rotation“ ergänzt
- **v8** – Schalter „Display an“ (Bildschirm bleibt beim Training an)
- **v21** – Statistik: Kraftentwicklung zeigt das geschätzte Max (Epley) statt nur das schwerste Gewicht und steht vor dem Volumen; Volumen als Nebenwert gekennzeichnet
- **v22** – Empfehlung: Bei Bereichen wie 12–15 wird schon ab 14 Wdh. in allen drei Sätzen gesteigert (Reserve); Schulterübungen (Seitheben, Reverse Flys) bleiben streng bei der Obergrenze
- **v23** – Volumen zählt Kurzhantel-Übungen (Floor Press, KH-Rudern, Rum. Kreuzheben, Seitheben, Reverse Flys, Hammercurls) doppelt, weil das eingetragene Gewicht pro Hantel/Seite gilt; wirkt auch rückwirkend. Geschätztes Max bleibt unverändert
- **v27** – Ton am Pausenende: hängender Tonkontext wird beim Timerstart durch einen frischen ersetzt und nach dem Display-an-Video erneut geweckt (der zunächst dazu gebaute Audio-Element-Ersatz-Ton wurde in v28 wieder entfernt)
- **v28** – Audio-Element-Ersatz-Ton entfernt: iOS pausierte damit die laufende Musik; der Pausen-Ton läuft wieder nur über Web Audio und stört andere Wiedergabe nicht
- **v29** – Musik anderer Apps läuft beim Pausen-Timer weiter: Audio-Sitzung wird auf „ambient“ gesetzt (mischt sich mit Musik, pausiert sie nicht)
- **v26** – Toleranz in der Empfehlung: Verfehlt eine Runde die Untergrenze einmal (um bis zu 2 Wdh.), bleibt das Gewicht; zurück erst beim zweiten Mal in Folge mit demselben Gewicht oder bei mehr als 2 Wdh. darunter
- **v25** – Ton am Pausenende zuverlässiger: Ton-Kontext wird bei jedem Fingertipp, beim Zurückkehren in die App und direkt vor dem Ton wieder aufgeweckt (iOS legt ihn nach Sperre, App-Wechsel oder dem Display-an-Video still)
- **v24** – Hinweis „Fürs nächste Training“ aktualisiert sich jetzt auch beim Status-Update (Sync bei fokussiertem Feld, Eingabe), nicht nur beim vollständigen Neuzeichnen
- **v20** – Empfehlung nach Treppen-Progression: pro Runde statt alle drei Sätze auf einmal (Steigern: zuerst nur Runde 3; Zurück: nur die durchgefallene Runde); „Einmal unter der Untergrenze = halten, zweimal = zurück“ entfällt
- **v19** – „Fürs nächste Training“ dezent: gestrichelter Rahmen, grau, ohne Ampelfarben (klar getrennt von der Empfehlung für heute)
- **v18** – Nach dem Speichern zeigt jede vollständige Übung („Nächstes Mal“) sofort die Empfehlung fürs nächste Training, auch am selben Tag
- **v17** – Timer ohne „+30“; „Display an“ hält den Bildschirm auch ohne Fingertipp wach (stummes Unsichtbar-Video als Fallback zur Wake-Lock-API)
- **v16** – Pausen-Timer fest oben in der Kopfzeile neben Datum und Workout (immer sichtbar, ein Tipp startet die Standardpause, +30 s und Stopp während des Laufs); Standardpause und Ton in den Einstellungen
- **v14** – Seitheben: Hinweise klarer (Oberkörper aufrecht, Arme in der Skapula-Ebene als V, Daumen oben)
- **v13** – Feste Stufen: Bizepscurls SZ 2,5 kg, Hammercurls Smartlock 2 kg
- **v12** – Seitheben / Reverse Flys: nächstes real verfügbares Gewicht (Smartlock 2er-Schritte + Einzelhanteln 2,5er), Kreuzheben fest SZ 2,5 kg
- **v11** – Feste 2,5-kg-Stufe für Rum. Kreuzheben, Reverse Flys, Seitheben
- **v10** – Gewichtsstufen fest je Gerät statt aus dem Verlauf abgeleitet
- **v9** – Automatische Empfehlung fürs nächste Training (Steigern/Halten/Zurück) mit vorbelegten Rädern
