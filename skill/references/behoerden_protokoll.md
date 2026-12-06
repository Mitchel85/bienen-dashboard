# Behördenkonforme Dokumentation für Imkereien (Deutschland)

> **Hinweis:** Diese Übersicht fasst die üblichen Dokumentationspflichten in Deutschland für die strukturierte Protokollführung zusammen. Sie ersetzt keine Rechtsberatung; maßgeblich sind im Zweifel die Vorgaben des zuständigen **Veterinäramts** und der **Tierseuchenkasse**.

---

## 1. Melde- und Registrierungspflicht (BienSeuchV)
- **Standortmeldung (§ 1a BienSeuchV):** Jeder Bienenstandort und die Anzahl der Völker müssen spätestens bei Beginn der Haltung beim zuständigen **Veterinäramt** gemeldet werden. Man erhält eine **Registriernummer** (oft auch für die Tierseuchenkasse erforderlich).
- **Wichtige Daten im Protokoll (`meta.imkerei`):**
  - Name & Anschrift des Halters
  - Registriernummer (Veterinäramt / HIT-Nr.)
  - Hauptstandort(e) mit Gemarkung/Adresse
  - Beutensystem & Anzahl Völker
- **Gesundheitszeugnis (§ 5 BienSeuchV):** Bei Verbringen von Bienenvölkern an einen anderen Standort (Wanderung, Verkauf) ist ein amtliches Gesundheitszeugnis (Freiheit von Amerikanischer Faulbrut) erforderlich.

---

## 2. Arzneimittel-Bestandsbuch (TAMG – 5 Jahre Aufbewahrungspflicht!)
Honigbienen gelten rechtlich als **lebensmittelliefernde Tiere**. Sobald apothekenpflichtige oder verschreibungspflichtige Tierarzneimittel (z. B. *Ameisensäure 60 % ad us. vet.*, *Oxuvar 5,7 %*, *Milchsäure 15 % ad us. vet.*, *Thymovar*, *Bayvarol* etc.) angewendet werden, besteht eine **Dokumentations- und 5-jährige Aufbewahrungspflicht** (Bestandsbuch nach Tierarzneimittelgesetz – TAMG).

### Pflichtangaben pro Behandlungseintrag
Der Agent muss bei jedem Eintrag mit `aktion: "varroa_behandlung"` (oder sonstiger Arzneimittelgabe) folgende Felder im Objekt `arzneimittel` erfassen bzw. fehlende Angaben beim Imker abfragen:

| Feld in `voelker.json` | Behörden-Anforderung | Beispiel |
|---|---|---|
| `timestamp` | Datum der Anwendung (Start & Ende) | `2026-07-23T16:00:00+02:00` |
| `volk_id` / `name` / `standort` | Identität & Anzahl der behandelten Völker | `Volk 1 (Roter Stock), Stand Obstwiese` |
| `arzneimittel.mittel` | Exakte Bezeichnung des Tierarzneimittels | `Ameisensäure 60 % ad us. vet. (Serumwerk)` |
| `arzneimittel.charge` | Chargennummer (und ggf. Zul.-Nr.) | `CH-2026-0412` |
| `arzneimittel.menge` | Verabreichte Menge je Volk | `120 ml` |
| `arzneimittel.anwendung` | Art der Anwendung / Applikator | `Nassenheider Professional (kleiner Docht)` |
| `arzneimittel.wartezeit` | Wartezeit für Honig | `0 Tage (nur nach Honigernte, ohne Honigraum)` |
| `arzneimittel.anwender` | Name der behandelnden Person | `Max Mustermann` |
| `arzneimittel.zeitraum_ende` | Ende der Behandlung / Entnahme | `2026-08-06` |

### Wichtige Grundregeln für den Agenten
1. **Nur zugelassene Tierarzneimittel (`ad us. vet.`):** Technische Säuren aus dem Baumarkt/Chemikalienhandel sind für die Behandlung von Bienenvölkern **nicht zulässig** – der Agent muss bei entsprechender Erwähnung sofort warnen!
2. **Honigraum-Sperre:** Niemals Säurebehandlungen dokumentieren oder empfehlen, solange noch ein Honigraum für den Verzehr aufsitzt.
3. **Unveränderte Historie:** Einmal erfasste Behandlungseinträge werden im Protokoll nicht stillschweigend gelöscht; Korrekturen erfolgen als nachvollziehbarer Nachtrag.
4. **Druck-/PDF-Nachweis:** Das HTML-Dashboard (`index.html`) erzeugt im Reiter **„Behörden-Bestandsbuch“** aus diesen Einträgen automatisch eine druckfertige Nachweistabelle für Kontrollen des Veterinäramts.

---

## 3. Anzeigepflichtige Bienenseuchen (sofortige Eskalation!)
Bei Verdacht auf folgende Seuchen muss der Agent **unmissverständlich** auf die gesetzliche Anzeigepflicht beim Veterinäramt hinweisen:
- **Amerikanische Faulbrut (AFB)** (*Paenibacillus larvae*)
- **Kleiner Beutenkäfer** (*Aethina tumida*)
- **Tropilaelaps-Milbe** (*Tropilaelaps spp.*)
