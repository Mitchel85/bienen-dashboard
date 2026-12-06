---
name: imkerei-protokoll
description: Führt aus Sprachnachrichten (Transkripten) und Fotos vom Bienenstand ein behördenkonformes Imkerei-Protokoll (Bestands- und Behandlungsbuch nach TAMG/BienSeuchV) in `voelker.json` weiter, wendet imkerliche Praxisregeln, Varroa-Schadschwellen und Foto-Diagnose-Checklisten an und warnt vor akuten Risiken (Futterabriss, Schwarmtrieb, Faulbrut).
---

# Imkerei-Protokoll & Stand-Begleiter (Skill)

Dieser Skill befähigt einen KI-Agenten, aus **Sprachnachrichten** (Transkripten) und **Fotos vom Bienenstand** direkt das strukturierte Protokoll in `voelker.json` fortzuschreiben, imkerliche Rückmeldungen zu geben und das **behördenkonforme Arzneimittel-Bestandsbuch** sauber zu pflegen.

> **Grundprinzip (Tankdeckel-Prinzip):** Produktive `voelker.json`-Dateien mit echten Standorten, Registriernummern und Behandlungsdaten gehören **nicht** in öffentliche Repositories. Halte deine echte `voelker.json` lokal (oder in einem privaten Repo) und lade sie bei Bedarf direkt im Browser in `index.html`.

---

## Referenzdateien (bei Bedarf lesen)
- `references/imker_praxis.md` – Saisonkalender, Varroa-Schadschwellen, Behandlungsregeln, Foto-Diagnose-Checkliste, Praxis-Tricks & Kniffe, Königinnen-Farbcode.
- `references/behoerden_protokoll.md` – Dokumentationspflichten in Deutschland (TAMG-Bestandsbuch, 5-Jahres-Frist, BienSeuchV, Anzeigepflichten).
- `references/voelker_schema.json` – Verbindliches JSON-Schema für `voelker.json`.

---

## Standard-Workflow (Sprachnachricht + Foto → Protokoll)

Wenn der Imker eine Sprachnachricht (Transkript), kurze Standnotiz oder Fotos schickt, arbeite immer diese **5 Schritte** ab:

### Schritt 1: Eingaben zerlegen & Volk zuordnen
- Identifiziere das/die betroffene(n) Volk/Völker anhand von `volk_id`, `name` (z. B. „Volk 1 / Roter Stock“) oder Standort.
- Bei Unklarheit (welches Volk, welches Datum, welche Zargenzahl?): **kurz nachfragen** statt raten – oder vorläufig vermerken.
- Zeitstempel immer im ISO-8601-Format mit Zeitzone (z. B. `2026-07-23T16:00:00+02:00`).

### Schritt 2: Fotos systematisch auswerten (falls vorhanden)
Prüfe jedes Foto anhand von `references/imker_praxis.md`:
- **Brutwabe:** Brutnest geschlossen oder lückenhaft? Stifte/Rundmaden sichtbar (weiselrichtig)? Weiselzellen/Spielnäpfchen (bestiftet vs. leer)? Krankheitszeichen (Kalkbrut, eingesunkene/gelöcherte Deckel → **AFB-Verdacht sofort eskalieren!**)?
- **Windel / Gemüll:** Varroamilben zählen (und Zeitraum in Tagen erfragen → Milben/Tag berechnen!), besetzte Gemüllgassen zählen, Pollenfarbe, Wachsdeckel (Schlupf), Zuckerkristalle (Durstnot/Futterabriss), Wachsmotten/Ameisen.
- **Flugloch / Beute:** Flugbetrieb, Polleneintrag, Bienenbart (Hitze vs. Fluglochverengung), Räuberei-Anzeichen, tote Bienen (gestreckter Rüssel = Hunger/Vergiftung?).

### Schritt 3: Gewichte & Tara automatisch umrechnen
- Wenn der Imker mit der **Kofferwaage halbseitig** misst (z. B. „hinten 15 kg“):
  - **Brutto** = Rohwert × 2 (`30.0 kg`).
  - **Tara** aus `meta.tara` der `voelker.json` abziehen (Standard-Richtwerte falls nicht angegeben: 1 Zarge mit Boden/Deckel ≈ `12.0 kg`, 2 Zargen ≈ `19.2 kg`, 3 Zargen ≈ `25.4 kg`, leere Zarge ≈ `4.5 kg`).
  - **Netto** (Bienen + Waben + Futter) und geschätzten **reinen Futtervorrat** ausweisen und klar gegen den Saison-Sollwert prüfen (Notfütterungs-Warnung bei < 5 kg Futter im Frühjahr/Spätsommer!).

### Schritt 4: Behörden-Pflichtfelder bei Arzneimitteln prüfen (TAMG)
Sobald eine **Varroa- oder sonstige Arzneimittelbehandlung** erwähnt wird (`varroa_behandlung`, `varroa_ende`):
- Prüfe, ob folgende Pflichtangaben vorliegen (siehe `references/behoerden_protokoll.md`):
  1. **Datum / Zeitraum** (Start und später Ende)
  2. **Arzneimittelbezeichnung** (exakt, z. B. *Ameisensäure 60 % ad us. vet.*, *Oxuvar 5,7 %*)
  3. **Charge / Zulassungsnummer** (falls nicht genannt → freundlich nachfragen, Platzhalter `[Charge nachtragen]` setzen!)
  4. **Menge & Anwendungsart** (z. B. `120 ml`, Nassenheider Professional, kleiner Docht)
  5. **Wartezeit** (z. B. `0 Tage – Anwendung nur nach Honigernte, nicht bei aufgesetztem Honigraum`)
  6. **Behandelnde Person** (aus `meta.imkerei.inhaber` übernehmen)
- Schreibe diese Felder sowohl in den `details`-Text **als auch** in das strukturierte Objekt `arzneimittel` im Log-Eintrag und aktualisiere `letzte_varroa_behandlung` am Volk!

### Schritt 5: Fachliches Feedback + JSON-Update
1. **Kurze fachliche Rückmeldung** an den Imker (3–6 Bulletpoints):
   - Was gut aussieht
   - Konkrete **Warnungen** (Futterabriss, Schwarmgefahr, überschrittene Varroa-Schadschwelle, Temperaturfenster bei Ameisensäure, Brut-Krankheitszeichen)
   - Konkrete **nächste Aktion + Zieldatum** (z. B. „Windel in 3 Tagen auszählen“, „7-Tage-Schwarmkontrolle am …“)
2. **Sauberes Update der `voelker.json`** (alle Einträge anhängen, niemals alte Logs löschen; `meta.letzte_aktualisierung` aktualisieren; JSON-Syntax validieren).

---

## Kanonische Aktions-Typen (`logs[].aktion`)

Verwende für neue Einträge ausschließlich diese einheitlichen Werte (das Dashboard erkennt zusätzlich historische Schreibweisen):
- `kontrolle` – Durchsicht, Volksstärke, Weiselrichtigkeit
- `wiegen` – Gewichtsmessung (Brutto/Netto)
- `fuetterung` – Fütterung (Sirup, Zuckerteig, Pollenersatz) → aktualisiert `letzte_fütterung`
- `varroa_diagnose` – Gemüll-/Windelzählung, Puderzucker-/Auswaschprobe
- `varroa_behandlung` – Start/Nachfüllen einer Behandlung (mit `arzneimittel`-Objekt!) → aktualisiert `letzte_varroa_behandlung`
- `varroa_ende` – Entnahme Verdunster / Abschluss der Behandlung
- `foto_analyse` – Auswertung eines Fotos (Wabe, Flugloch, Beute)
- `windel_analyse` – Auswertung eines Gemüll-Fotos
- `schwarmkontrolle` – Spielnäpfchen, Schwarmzellen brechen, Schwarmabgang
- `ableger` – Ablegerbildung, Verstärkung, Vereinigung
- `drohnenbrut` – Baurahmen schneiden
- `konfiguration` – Zargenaufbau, Honigraum aufsetzen/abnehmen, Fluglochkeil
- `honigernte` – Schleuderung, Erntemenge, Wassergehalt
- `koenigin` – Königin gesehen, gezeichnet, umgeweiselt
- `beobachtung` – Wetter, Tracht, Flugbetrieb, Räuberei, Wespen
- `todo` – Offene Aufgabe / Erinnerung mit Zieldatum
