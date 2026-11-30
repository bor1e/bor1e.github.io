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

<section class="tldr-block" aria-labelledby="tldr-heading">
  <h2 id="tldr-heading">TL;DR: Vom Engpass zum geschlossenen Value Stream</h2>
  <p class="tldr-intro">AI und Spec-Driven Development verkürzen das Schreiben von Specs und Code auf Minuten. Der eigentliche Engpass liegt heute zwischen Spec und Entscheidung: bei Wartezeiten, Medienbrüchen und fehlendem Git-Zugang im Fachbereich. Clarifier schließt diesen Wertstrom ohne Server, Login oder Copy-Paste.</p>
  <div class="value-stream" role="list" aria-label="Clarifier Value Stream in vier Schritten">
    <div class="vs-step" role="listitem">
      <span class="vs-num">1</span>
      <span class="vs-title">Dev-Spec</span>
      <span class="vs-meta">Markdown, Spec Kit oder OpenSpec</span>
    </div>
    <div class="vs-arrow" aria-hidden="true">
      <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
    </div>
    <div class="vs-step" role="listitem">
      <span class="vs-num">2</span>
      <span class="vs-title">Offline-HTML</span>
      <span class="vs-meta">1 Datei (76–109 KB), 0 Server, 0 Login</span>
    </div>
    <div class="vs-arrow" aria-hidden="true">
      <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
    </div>
    <div class="vs-step" role="listitem">
      <span class="vs-num">3</span>
      <span class="vs-title">Entscheidungen</span>
      <span class="vs-meta">1 Entscheider (A), 2–4 Optionen, mootWhen</span>
    </div>
    <div class="vs-arrow" aria-hidden="true">
      <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3 8h10M9 4l4 4-4 4"/></svg>
    </div>
    <div class="vs-step vs-step--end" role="listitem">
      <span class="vs-num">4</span>
      <span class="vs-title">Spec-Patch</span>
      <span class="vs-meta">CLR1-Merge, 0 offene Punkte</span>
    </div>
  </div>
  <ul class="tldr-levers">
    <li class="tldr-lever">
      <div class="tldr-metric">6× bis 9× Hebel<span class="tldr-metric-sub">Wartezeit vs. Coding</span></div>
      <div class="tldr-body"><strong>Wartezeit statt Tippzeit kürzen</strong>In typischen Enterprise-Pipelines entfallen 85–95 % der Durchlaufzeit auf Wartezeiten. Clarifier komprimiert Rückfrage-Schleifen zwischen Dev-Spec und Fachbereich statt nur Code schneller zu generieren.</div>
    </li>
    <li class="tldr-lever">
      <div class="tldr-metric">76–109 KB<span class="tldr-metric-sub">0 Server · 0 Login</span></div>
      <div class="tldr-body"><strong>Die Git- und Terminal-Lücke schließen</strong>PO, BA, Fachbereich und Legal klären offene Punkte direkt im Browser, ohne Repository-Zugang oder lange Markdown-Diffs.</div>
    </li>
    <li class="tldr-lever">
      <div class="tldr-metric">40 → 9 Fragen<span class="tldr-metric-sub">Steuerbox-Praxisfall</span></div>
      <div class="tldr-body"><strong>Klarheit statt Verantwortungsdiffusion</strong>Genau ein Entscheider (<code>A</code>) pro Frage, 2 bis 4 geschlossene Optionen mit begründetem Vorschlag (35/40 vorstrukturiert) und automatisches Ausblenden hinfälliger Folgefragen (<code>mootWhen</code>).</div>
    </li>
    <li class="tldr-lever">
      <div class="tldr-metric">Fakten ≠ Design<span class="tldr-metric-sub">Kein Raten bei Fakten</span></div>
      <div class="tldr-body"><strong>Prüfbare Fakten sauber von Vorschlägen trennen</strong>Architektur-Entscheidungen tragen einen begründeten Vorschlag; echte Faktenfragen bleiben bewusst ohne geratene Antwort und sind mit einem Klick filterbar.</div>
    </li>
    <li class="tldr-lever">
      <div class="tldr-metric">0 Copy-Paste<span class="tldr-metric-sub">Deterministischer Merge</span></div>
      <div class="tldr-body"><strong>Kein „Stille Post“-Verlust im Rückweg</strong>Antworten fließen per gespeicherter HTML-Datei oder kompaktem <code>CLR1:</code>-Code über <code>merge-answers</code> (mit Konflikterkennung und GitHub-Spec-Kit-Hook) direkt zurück in die Spec.</div>
    </li>
  </ul>
  <details class="tldr-sources">
    <summary>Quellen &amp; empirische Grundlagen anzeigen</summary>
    <ul>
      <li><strong>Flow Efficiency &amp; Wartezeit-Hebel:</strong> Planview/Kersten (5–15 % Flow Efficiency in Enterprise-Pipelines; halbierte Wartezeit wirkt 6× bis 9× stärker als doppelte Coding-Geschwindigkeit) sowie industrielle VSM-Simulationen bei Ericsson (<a href="https://doi.org/10.1016/j.infsof.2015.08.005">Bin Ali, Petersen &amp; de França, 2015</a>: ~50 % Backlog-Wartezeit).</li>
      <li><strong>SDD &amp; Markdown-Engpass:</strong> <a href="https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html">Birgitta Böckeler (MartinFowler.com, 2025)</a> zu Markdown-Review-Müdigkeit und fehlender Stakeholder-Einbindung; <a href="https://www.thoughtworks.com/radar/techniques/ai-driven-documentation-sprawl">Thoughtworks Technology Radar (2026)</a> zu <em>AI-driven documentation sprawl</em>.</li>
      <li><strong>Anforderungen, Rollen &amp; Choice Overload:</strong> NaPiRE-Studie über 228 Unternehmen (<a href="https://arxiv.org/abs/1611.10288">Méndez Fernández et al., 2017</a>: 48 % unvollständige Anforderungen, 41 % Kommunikationsbrüche als häufigster Abbruchgrund), <a href="https://www.pmi.org/-/media/pmi/documents/public/pdf/learning/thought-leadership/pulse/requirements-management.pdf">PMI (2014)</a> (47 % gescheiterter Projekte), Bain RAPID (Rogers &amp; Blenko, <em>HBR</em> 2006: 85 % Entscheidungsblockaden durch unklare Rollen) und <a href="https://doi.org/10.1016/j.jcps.2014.08.002">Chernev et al. (2015)</a> zu Choice Overload.</li>
      <li><strong>Fakten vs. Design &amp; Übergabeverlust:</strong> Epistemische Trennung von Fakten- und Wertprämissen (Herbert Simon, 1947); Meeting-Ineffizienz (Perlow et al., <em>HBR</em> 2017: 71 % halten Meetings für unproduktiv) und Kontextverlust an Übergabegrenzen (<a href="https://doi.org/10.1145/50087.50089">Curtis, Krasner &amp; Iscoe, <em>CACM</em> 1988</a>).</li>
    </ul>
  </details>
</section>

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
