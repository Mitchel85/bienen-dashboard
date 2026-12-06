# Bienen-Dashboard & Imkerei-Protokoll-Skill

Betriebs-Dashboard für die drei Völker am Garagen-Dach, mit druckfertigem
**Behörden-Bestandsbuch (TAMG / BienSeuchV)** – plus wiederverwendbarer
**KI-Agenten-Skill** für Sprachnachrichten und Fotos direkt vom Bienenstand.

**Live:** https://mitchel85.github.io/bienen-dashboard/

---

## 1. Dashboard (`index.html`)

Eine Datei, kein Server, keine externen Skripte.

- **Volksübersicht** – Gewicht brutto/netto, Aufbau, Königin, letzte Aktionen je
  Kategorie (🍯 Fütterung, 🩺 Varroa, 🚫 Schwarmzellen, 🔍 Beobachtung, 👑 Königin), Hinweise
- **Chronik** – die neuesten 80 Einträge mit Kategorie-Icon und Farbe
- **Bestandsbuch (TAMG)** – eigene Tabelle nach dem Tierarzneimittelgesetz:
  Zeitraum, Volk, Mittel, Charge, Menge/Anwendung, Wartezeit, Anwender.
  Der Button **🖨️ Bestandsbuch (TAMG)** druckt ausschließlich diesen Abschnitt
  (bzw. speichert ihn als PDF) – 5 Jahre Aufbewahrungspflicht.
- **Export** – CSV (Excel) und formatierter Text-Bericht
- **Datenquelle** – lädt `voelker.json` zur Laufzeit; ist das nicht möglich
  (`file://`, offline), greift der eingebettete Stand

### Tankdeckel-Prinzip

Der Button **📂 Eigene voelker.json laden** (oder Drag & Drop auf die gestrichelte
Leiste) liest eine lokale Datei im Browser. Nichts wird übertragen, nichts hochgeladen.
Die Statusanzeige oben rechts zeigt die Quelle: `Live: voelker.json`,
`Offline – eingebetteter Stand` oder `Lokal geladen: <Datei>`.

---

## 2. Der Imker-Skill für KI-Agenten (`skill/`)

Im Ordner [`skill/`](skill/) liegt ein sofort nutzbarer Agenten-Skill:
- [`skill/SKILL.md`](skill/SKILL.md) – Workflow: **Sprachnachricht (Transkript) + Fotos vom Bienenstand → fachliche Prüfung → strukturiertes Update in `voelker.json`**
- [`skill/references/imker_praxis.md`](skill/references/imker_praxis.md) – Saisonkalender, Varroa-Schadschwellen, Behandlungsregeln (AS/OS/MS, Temperaturfenster), Foto-Diagnose-Checkliste (Brutwabe, Windel, Flugloch, Faulbrut-Alarm) sowie Praxis-Tricks (Kofferwaage, Königinnen-Farbcode)
- [`skill/references/behoerden_protokoll.md`](skill/references/behoerden_protokoll.md) – Dokumentationspflichten in Deutschland (TAMG-Bestandsbuch, 5-Jahres-Frist, BienSeuchV, Anzeigepflichten)
- [`skill/references/voelker_schema.json`](skill/references/voelker_schema.json) – verbindliches JSON-Schema für `voelker.json`

### Verwendung mit einem Agenten (z. B. Antigravity, Hermes, Claude Code)

1. Ordner `skill/` (oder dieses Repo) für den Agenten verfügbar machen.
2. Sprachnachricht (Transkript) und/oder Fotos vom Bienenstand an den Agenten schicken.
3. Der Agent prüft Plausibilität, Tara-Gewichte, Varroa-Schadschwellen sowie
   TAMG-Pflichtfelder (Mittel, Charge, Menge, Wartezeit) und schreibt die Einträge
   sauber in die lokale `voelker.json`.

### Pflichtfelder, die der Agent nachfragt

Bei jeder Behandlung: **Datum/Zeitraum**, **Mittel** (exakt, `ad us. vet.`),
**Charge**, **Menge und Anwendungsart**, **Wartezeit**, **behandelnde Person**.
Fehlt die Charge, setzt der Agent den Platzhalter `[Charge nachtragen]` – genau der
steht im Bestandsbuch, solange die Angabe fehlt.

---

## 3. Datenmodell

`voelker.json` ist ein flaches Objekt mit Volk-IDs als Schlüssel, **kein** Array:

```json
{
  "1": { "volk_id": "1", "name": "Roter Stock", "zargen": 2, "logs": [ ... ] },
  "2": { ... },
  "3": { ... },
  "meta": { "letzte_aktualisierung": "2026-09-17", "tara": { ... }, "imkerei": { ... } }
}
```

Parsing: `Object.keys(data).filter(k => k !== "meta")`.

Für das Bestandsbuch liest das Dashboard `meta.imkerei` (Name, Inhaber,
Registriernummer, Hauptstandort) und je Behandlung das optionale Objekt
`arzneimittel` (`mittel`, `charge`, `menge`, `anwendung`, `wartezeit`, `anwender`,
`zeitraum_ende`). Fehlt es, werden Mittel und Menge aus dem Log-Text erkannt und
die Charge als offener Platzhalter ausgewiesen.

---

*Die Vorlagen ersetzen keine tierärztliche oder rechtliche Beratung; maßgeblich sind
die Vorgaben Ihres zuständigen Veterinäramts.*
