---
title: "Clarifier — Komplexe Probleme durch Klarheit überbrücken"
date: 2026-11-29
lastmod: 2026-11-30
draft: false
description: "AI und Dev liefern Spezifikationen in Minuten — doch die fehlenden Fachantworten stecken außerhalb von Git. Wie Clarifier eine einzige Offline-HTML-Datei als Brücke für BA, Requirements Engineer und PO baut."
tags: ["ai", "requirements-engineering", "process", "product-ownership", "spec-driven-development"]
categories: ["tech"]
personas: ["tech"]
---

> *Komplexe Probleme verschwinden nicht durch mehr Meetings. Man überbrückt sie durch Klarheit.*

## TL;DR — Die größten Vorteile & der Value Stream

AI und Spec-Driven Development haben das Schreiben von Specs und Code auf Minuten verkürzt. Der eigentliche Engpass liegt heute **zwischen Spec und Entscheidung** — bei Wartezeiten, Medienbrüchen und fehlendem Git-Zugang im Fachbereich. **Clarifier** schließt genau diesen Wertstrom in einem geschlossenen Kreislauf ohne Server, Login oder Copy-Paste:

```mermaid
flowchart LR
    A["1. Dev-Spec\n(Markdown / Spec Kit / OpenSpec)"] -->|"0 Server · 76–109 KB"| B["2. 1 Offline-HTML\n(Workshop- / Solo-Modus)"]
    B -->|"1 Entscheider (A) · 2–4 Optionen\nFakten ≠ Vorschlag · mootWhen"| C["3. Fach-Entscheidungen\n(ohne Git & Terminal)"]
    C -->|"CLR1:-Code / HTML\nmerge-answers"| D["4. Spec-Patch\n(0 offene Punkte)"]
```

| Hebel im Value Stream | Warum der klassische Weg bremst (Evidenz) | Was Clarifier konkret ändert |
|---|---|---|
| **1. Wartezeit statt Tippzeit kürzen** | In typischen Enterprise-Pipelines entfallen **85–95 % der Durchlaufzeit auf Wartezeiten** (5–15 % Flow Efficiency, Planview/Kersten; ~50 % Backlog-Wartezeit in der Pipeline bei [Bin Ali et al., 2015](https://doi.org/10.1016/j.infsof.2015.08.005)). Bei 10–15 % Flow Efficiency wirkt halbierte Wartezeit **6× bis 9× stärker** auf die Gesamt-Durchlaufzeit als doppelte Coding-Geschwindigkeit. | Komprimiert asynchrone Rückfrage-Schleifen und Warteschlangen zwischen Dev-Spec und Fachbereich auf einen direkt entscheidbaren Klärungsstand. |
| **2. Git-/Terminal-Lücke schließen** | SDD-Workflows erzeugen in Minuten lange Markdown-Specs, lassen Fachrollen aber außen vor ([Birgitta Böckeler / MartinFowler.com, 2025](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html); [Thoughtworks Radar, 2026](https://www.thoughtworks.com/radar/techniques/ai-driven-documentation-sprawl): *AI-driven documentation sprawl*). | Verpackt offene Punkte in **eine 76–109 KB Offline-HTML-Datei** (0 Runtime-Dependencies, 0 Login) — sofort nutzbar für PO, BA, Fachbereich und Legal im Browser. |
| **3. Klarheit statt Verantwortungsdiffusion** | In der NaPiRE-Studie über 228 Unternehmen sind **unvollständige Anforderungen (48 %)** und **Kommunikationsbrüche mit der Fachseite (41 %)** die Top-2-Probleme ([Méndez Fernández et al., 2017](https://arxiv.org/abs/1611.10288)); laut [PMI (2014)](https://www.pmi.org/-/media/pmi/documents/public/pdf/learning/thought-leadership/pulse/requirements-management.pdf) scheitern **47 %** erfolgloser Projekte an schwachem Requirements Management. Zudem melden **85 %** der Unternehmen in Bains RAPID-Studie (Rogers & Blenko, *HBR* 2006) Blockaden durch unklare Entscheidungsrollen. | **Genau ein Entscheider (`A`)** pro Frage, **2–4 geschlossene Optionen** mit begründetem Vorschlag (baut Choice Overload ab, [Chernev et al., 2015](https://doi.org/10.1016/j.jcps.2014.08.002)) und automatisches Ausblenden hinfälliger Folgefragen (`mootWhen`). Im `Steuerbox`-Fall: von gefühlten 40 IT-Fragen auf **9 echte Fachbereichs-Entscheidungen** (35/40 vorstrukturiert). |
| **4. Fakten von Design trennen** | Vermischt man prüfbare Fakten mit Design-Präferenzen, raten Menschen wie LLMs (epistemische Trennung von Fakten- vs. Wertprämissen nach Herbert Simon, 1947). | Strikte Trennung in **Vorschlag** vs. **Faktenfrage** (ohne geratene Option) — mit einem Klick filterbar für gezielte Fach-Rückfragen. |
| **5. Kein „Stille Post“-Verlust im Rückweg** | **71 %** der Führungskräfte halten Meetings für unproduktiv (Perlow et al., *HBR* 2017); Feldstudien belegen systematischen Kontextverlust an Übergabegrenzen ([Curtis, Krasner & Iscoe, *CACM* 1988](https://doi.org/10.1145/50087.50089)). | Deterministischer Rückweg per **gespeicherter HTML-Datei** oder kompaktem **`CLR1:`-Code** in `merge-answers` (inkl. Konflikterkennung und GitHub-Spec-Kit-Hook) — ohne manuelles Abtippen aus Protokollen. |

---

Die Spec steht. Das Dev-Team oder ein AI-Agent hat geliefert. Und mitten im Dokument stehen zwanzig offene Punkte.

Jetzt beginnt das Warten.

Das Entwicklungsteam nutzt `/clarify` im Terminal. Das funktioniert — solange nur Entwickler entscheiden. Aber die Hälfte der offenen Fragen gehört dem Fachbereich. Legal. Fachabteilung. Betrieb. Product Ownership. Und dort öffnet niemand ein Terminal oder einen GitHub Pull Request.

Also passiert das Übliche: E-Mail-Ketten über zwölf Empfänger. Screenshots in Teams. Ein 60-Minuten-Meeting, in dem sechs Leute warten, während zwei über Punkt 7 diskutieren. Und drei Tage später weiß wieder niemand, wer eigentlich entschieden hat.

## Das Nadelöhr ist nicht die Technik

Spec-Driven Development mit Tools wie GitHub Spec Kit oder OpenSpec ist extrem schnell geworden. Vom Ticket zur strukturierten `spec.md` dauert es Minuten. Aber zwischen Spezifikation und Code liegt eine Lücke.

Softwareentwicklung scheitert selten am Programmieren. Sie scheitert an ungeklärten Fachfragen, die im falschen Medium landen.

- **Das Dev-Team** liefert eine technische Spec mit expliziten offenen Punkten und Annahmen.
- **Der Fachbereich** braucht klare Entscheidungsfragen statt Markdown-Diffs im Repository.
- **Der BA, Requirements Engineer oder PO** sitzt dazwischen — und muss die fehlenden Antworten einsammeln.

Genau für diese Lücke habe ich **[Clarifier](https://github.com/bor1e/clarifier)** gebaut.

## Die Brücke: Spec → HTML → Entscheidungen

Die Aufgabenteilung ist simpel:

1. **Das Dev-Team liefert die Spec.** Egal ob klassische `plan.md`, GitHub Spec Kit (`spec.md` mit `[NEEDS CLARIFICATION]`) oder OpenSpec (`proposal.md`).
2. **Clarifier baut daraus genau eine HTML-Datei.** Offline-fähig. Ohne Server. Ohne Login. Ohne Git-Zugang für den Fachbereich.
3. **BA, Requirements Engineer oder PO sammelt die fehlenden Antworten ein.** Im Live-Refinement am geteilten Bildschirm oder gezielt im 1:1-Termin — und gibt die geklärten Entscheidungen sauber in die Spec zurück.

{{< figure src="clarifier-workflow.png" alt="Clarifier Workflow — Von der Dev-Spec über eine Offline-HTML-Datei zur Klärung durch BA, Requirements Engineer oder PO und zurück in die Spec" caption="Die Brücke: Dev liefert die Spec, Clarifier baut die Offline-HTML-Seite, BA/RE/PO sammelt die fehlenden Entscheidungen ein." >}}

## Warum das im Alltag funktioniert

Clarifier zwingt jede offene Frage in eine Form, die Business in zehn Sekunden beantworten kann statt in zehn Minuten zu diskutieren.

### 1. Geschlossene Optionen statt Prosa
Offene Fragen wie *„Wie soll der Export funktionieren?“* erzeugen Endlosschleifen. Clarifier macht daraus 2 bis 4 konkrete Optionen. Wo möglich, steht ein begründeter Vorschlag direkt dabei — deutlich als Vorschlag markiert, nicht als fertige Anforderung.

### 2. Vorschlag vs. Faktenfrage sauber getrennt
Eine Frage nach einer Architekturentscheidung braucht einen Vorschlag. Eine Frage nach einem bestehenden Gesetz, Namen oder externen Format darf **keinen** Vorschlag raten. Clarifier trennt beides strikt. Mit einem Klick filterst du alle Faktenfragen heraus und weißt sofort, wofür ein kurzer Fach-Call nötig ist.

### 3. Genau ein Entscheider pro Frage
Nichts bremst Projekte stärker als geteilte Verantwortung. Jede Frage hat auf der Oberfläche genau einen Entscheider (`A`). Keine zehn RACI-Abkürzungen auf der Karte, kein Rätselraten. Ein Klick auf **Product Owner** oder **Fachbereich** zeigt nur noch die eigenen Entscheidungen — der Rest bleibt als Kontext sichtbar.

### 4. Workshop-Modus als Standard
So wird in der Praxis geklärt: Der BA, Requirements Engineer oder Interviewer sitzt im Refinement — oft ohne selbst Teil des umsetzenden Dev-Teams zu sein — und teilt den Bildschirm. Clarifier startet deshalb direkt im **Workshop-Modus**. Name einmal eintragen, nach Rolle oder Use Case filtern, Entscheidungen live festhalten. Fragen, die eine Rückfrage brauchen, wandern mit einem Klick in **Rücksprache**. Fällt eine Frage bei jemand anderem an, geht sie per **Weiterleiten** weiter — auch an ad-hoc genannte Personen oder Stellen außerhalb der Teamliste. Wer doch lieber asynchron vorab antwortet, schaltet unten auf **Solo-Modus**.

### 5. Konsequente Folgefragen (`mootWhen`)
Entscheidet der Product Owner auf einen Klick *„Nur OIDC in v1“*, blenden alle SAML-Folgefragen sofort automatisch als hinfällig aus. Der Fachbereich verschwendet keine Minute an Fragen, die sich bereits erledigt haben.

### 6. Antworten kommen ohne Reibung zurück
Am Ende gibt es zwei einfache Wege zurück: **Antwort kopieren** erzeugt eine lesbare Zusammenfassung samt kompaktem `CLR1:`-Code für Teams, Slack oder E-Mail. **HTML speichern** sichert den Stand direkt lokal für Folgetermine. `merge-answers` liest ein oder mehrere Antworten ein, prüft Abhängigkeiten, erkennt Konflikte zwischen Entscheidern automatisch und erzeugt den fertigen Patch für die Spec — solange, bis **0 offene Punkte** übrig sind.

## Ein echter Praxisfall in Zahlen

Kein theoretisches Beispiel, sondern der anonymisierte Auslöser für das Tool (`Steuerbox`-Erweiterung aus dem Repository):

| Kennzahl | Ausgangslage in der Spec | Nach Clarifier-Strukturierung |
|---|---|---|
| Umfang | 22 offene Punkte + 5 nicht prüfbare Aussagen | 25 Themen, aufgeteilt in 40 geschlossene Teilfragen |
| Beteiligte Rollen | 7 Rollen laut Liste | Konzentriert auf die echten Entscheider |
| Arbeitslast Fachbereich | Gefühlt „40 offene IT-Fragen“ | **Nur 9 eigene Entscheidungen** |
| Vorarbeit / Vorschläge | Unstrukturierte Liste | 35 mit begründetem Vorschlag, **5 Faktenfragen** |

Aus einem schwer greifbaren Dokument wurde ein fokussierter Klärungsstand. Der Fachbereich sah auf den ersten Blick: Nur neun Entscheidungen liegen bei uns. Und die waren in einem Termin sauber durch.

## Clarifier im Vergleich

| Weg | Warum er im Alltag bremst | Was Clarifier anders macht |
|---|---|---|
| **60-Minuten-Meeting** | Sechs Personen warten, während zwei über Details streiten. Ergebnisse bleiben im Protokoll hängen. | Klare Filter nach Entscheider (`A`) und **Faktenfragen**, Entscheidungen direkt mit Option und Notiz dokumentiert. |
| **E-Mail-Thread / Confluence** | Antworten verteilen sich über zwölf Threads. Niemand weiß, welche Version gilt. | Eine Offline-Datei, ein Entscheider pro Frage, Konflikterkennung beim Merge per CLI. |
| **MS / Google Forms** | Verliert den Fachkontext, funktioniert nicht verlässlich offline, exportiert nicht in Markdown-Specs zurück. | 0 Server, 0 Login, eine Datei, deterministischer Export zurück in Spec und AI-Prompt. |

## Wann Clarifier passt — und wann nicht

Jedes Werkzeug hat klare Grenzen.

**Es passt**, wenn **drei oder mehr Parteien** (ein Teil außerhalb von Git) rund **10 bis 40 geschlossene Entscheidungen** auf einer weitgehend stehenden Spec schließen müssen — begleitet durch BA, PO oder Requirements Engineer.

**Lass es weg**, wenn alle Beteiligten ohnehin GitHub Reviews lesen, wenn es um weniger als acht Fragen geht (ein kurzer Call ist schneller) oder wenn ihr eine revisionssichere Compliance-Signatur mit Benutzerauthentifizierung braucht (Rollen in Clarifier sind bewusst selbstdeklarativ ohne Login).

## Lust auf einen kurzen Online-Kaffee?

Du willst sehen, wie sich so eine HTML-Klärungsseite im echten Browser anfühlt? Klick dich direkt durch die [interaktiven Live-Demos](https://bor1e.github.io/clarifier/) oder schau ins [GitHub-Repository](https://github.com/bor1e/clarifier) (`Zero Install` mit Node.js 20+).

Ihr steckt bei euch genau zwischen Dev-Spec und Fachbereich fest — oder wollt Clarifier an einem konkreten Beispiel durchsprechen? Meld dich gerne auf einen kurzen Austausch:

**[Hier direkt einen Online-Kaffee buchen](https://calendar.google.com/calendar/u/0/appointments/schedules/AcZssZ1Mf3n3Qrm55_ojnhOqnW_GV6ofis9b0zOOZzhkNqeEiv9SxXrI-1dljc0q6HLCsenhgxhui9qe)**

Wenn du den größeren Rahmen sehen willst, wie Fachseite und AI ohne Stille-Post-Verluste zusammenarbeiten, passt dieser Artikel direkt davor: [BA-Autonomie — Fachseite steuert, AI setzt um, Dev sichert ab](/tech/ba-autonomie/).

Die Entwicklung liefert die Spec. Clarifier liefert das HTML. BA, RE und PO liefern die fehlenden Antworten — und überbrücken komplexe Probleme durch Klarheit.

## Weiterführende Links

- **GitHub Repository & Doku:** [github.com/bor1e/clarifier](https://github.com/bor1e/clarifier)
- **Interaktive Live-Demos (DE & EN):** [bor1e.github.io/clarifier](https://bor1e.github.io/clarifier/)
- **Online-Kaffee buchen:** [Google Calendar Termin](https://calendar.google.com/calendar/u/0/appointments/schedules/AcZssZ1Mf3n3Qrm55_ojnhOqnW_GV6ofis9b0zOOZzhkNqeEiv9SxXrI-1dljc0q6HLCsenhgxhui9qe)
- **Verwandter Beitrag:** [BA-Autonomie — Fachseite steuert, AI setzt um, Dev sichert ab](/tech/ba-autonomie/)
