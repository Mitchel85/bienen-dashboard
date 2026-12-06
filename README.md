# Bienen-Dashboard & Imkerei-Protokoll-Skill

Lokal im Browser lauffähiges **Imkerei-Dashboard** mit druckfertigem **Behörden-Bestandsbuch (TAMG / BienSeuchV)** – kombiniert mit einem wiederverwendbaren **KI-Agenten-Skill** für Sprachnachrichten und Fotos direkt vom Bienenstand.

**Live-Demo (mit fiktiven Beispieldaten):** https://mitchel85.github.io/bienen-dashboard/

---

## 1. Das Prinzip (Tankdeckel-Prinzip)
- Die HTML-Datei (`index.html`) enthält **keine echten Standdaten**.
- Im Repository liegt ausschließlich eine anonymisierte **Demo-`voelker.json`**.
- Ihre eigene, produktive `voelker.json` ziehen Sie einfach per Drag-and-Drop in das Dashboard – die Auswertung und der PDF-/Druck-Export des Bestandsbuchs erfolgen zu **100 % lokal im Browser**.

---

## 2. Der Imker-Skill für KI-Agenten (`skill/`)

Im Ordner [`skill/`](skill/) liegt ein sofort nutzbarer Agenten-Skill:
- [`skill/SKILL.md`](skill/SKILL.md) – Workflow: **Sprachnachricht (Transkript) + Fotos vom Bienenstand → fachliche Prüfung → strukturiertes Update in `voelker.json`**.
- [`skill/references/imker_praxis.md`](skill/references/imker_praxis.md) – Saisonkalender, Varroa-Schadschwellen, Behandlungsregeln (AS/OS/MS, Temperaturfenster), Foto-Diagnose-Checkliste (Brutwabe, Windel, Flugloch, Faulbrut-Alarm) sowie Praxis-Tricks (Kofferwaage, Königinnen-Farbcode).
- [`skill/references/behoerden_protokoll.md`](skill/references/behoerden_protokoll.md) – Dokumentationspflichten in Deutschland (TAMG-Bestandsbuch, 5-Jahres-Frist, BienSeuchV, Anzeigepflichten).
- [`skill/references/voelker_schema.json`](skill/references/voelker_schema.json) – Verbindliches JSON-Schema für `voelker.json`.

### Verwendung mit einem Agenten (z. B. Antigravity, Hermes, Claude Code)
1. Ordner `skill/` (oder dieses Repo) für den Agenten verfügbar machen.
2. Sprachnachricht (Transkript) und/oder Fotos vom Bienenstand an den Agenten schicken.
3. Der Agent prüft Plausibilität, Tara-Gewichte, Varroa-Schadschwellen sowie TAMG-Pflichtfelder (Mittel, Charge, Menge, Wartezeit) und schreibt die Einträge sauber in Ihre lokale `voelker.json`.

---

*Hinweis: Die Vorlagen ersetzen keine tierärztliche oder rechtliche Beratung; maßgeblich sind die Vorgaben Ihres zuständigen Veterinäramts.*
