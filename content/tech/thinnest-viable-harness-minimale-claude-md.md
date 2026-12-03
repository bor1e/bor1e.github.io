---
title: "The Thinnest Viable Harness: Warum eine minimale CLAUDE.md + arc42 jede 18-Monats-Plattform schlägt"
date: 2026-09-20
draft: false
description: "Große Unternehmen bauen 18 Monate an zentralen KI-Plattformen — und Teams blähen ihre CLAUDE.md auf tausende Tokens auf. Beide machen denselben Fehler. Wie Team Topologies, Simon Martinellis Minimal-CLAUDE.md und ArchUnit ein schlankes, prüfbares Harness ergeben."
tags: ["claude-code", "harness", "CLAUDE.md", "arc42", "archunit", "platform-engineering", "team-topologies", "java", "spring-boot", "enterprise"]
categories: ["tech"]
personas: ["tech"]
---

> *„Build the smallest platform that genuinely removes friction, treat the developers using it as customers, and grow it only when a real need pulls it."*
> — Matthew Skelton & Manuel Pais (*Team Topologies*, Thinnest Viable Platform)

---

## Die 18-Monats-Falle — auf Konzernebene und in einer einzigen Datei

Gregor Hohpe beschreibt in *Platform Strategy* ein Muster, das man in fast jedem größeren Unternehmen beobachten kann: Ein zentrales Team investiert 18 Monate in den Bau einer internen Cloud-Plattform, die Entwicklung „vereinheitlichen" soll. Wenn sie fertig ist, nutzt sie fast niemand. Progressive Teams empfinden sie als zu starr und bevormundend; weniger erfahrene Teams finden sie zu komplex.

Bei agentischer KI-Entwicklung wiederholt sich genau dieses Muster — auf zwei Ebenen gleichzeitig:

1. **Auf Organisationsebene** als zentrale „Enterprise AI Factory", die 18 Monate lang goldene Templates, Pflicht-Workflows und generische Wrapper baut, während Produktteams längst eigene Lösungen brauchen.
2. **Auf Team-Ebene** als eine einzige, auf 3.000 Tokens angewachsene `CLAUDE.md`, in die alles hineingeschüttet wird, was irgendwann einmal schiefging: Architekturprosa, Naming-Regeln, Release-Checklisten, Git-Konventionen und historische Workarounds.

Matthew Skelton hat im August 2026 in [*Reframing the AI-native SDLC in terms of stewardship boundaries*](https://matthewskelton.com/blog/reframing-the-ai-native-sdlc-in-terms-of-stewardship-boundaries) eine strukturelle Äquivalenz benannt, die beide Ebenen verbindet: **Menschliche kognitive Last (*Cognitive Load*) und das Kontextfenster eines LLM sind dasselbe Designproblem.** Überlädst du das eine mit irrelevantem Kontext, sinkt die Urteilsfähigkeit des Menschen. Überlädst du das andere mit 3.000 Tokens Dauerprosa, sinkt die Regeltreue des Modells.

Zalando hat in seinem Erfahrungsbericht vom August 2026 ([*Agentic Engineering at Zalando*](https://engineering.zalando.com/posts/2026/08/agentic-engineering-at-zalando-a-snapshot.html)) gezeigt, wie die Alternative auf Konzernskala (>250 Teams, 2.000 MAU) aussieht: Kein zentrales Tool-Mandat, keine 18-Monats-Zwangsplattform, sondern saubere Referenzkonfigurationen, geteilte Proxies für Identity/Kosten — und Autonomie bei den Teams.

Auf Repo-Ebene heißt dieses Prinzip **The Thinnest Viable Harness**. Und es beginnt bei der Frage, was in `CLAUDE.md` gehört — und was dort aktiv schadet.

---

## Das Anti-Pattern: Hoffnungen in Prosa verpacken

Simon Martinelli (Java Champion und Software-Architekt, [`martinelli.ch`](https://martinelli.ch/harness-engineering-why-a-minimal-claude-md-and-a-good-architecture-document-belong-together/)) bringt den Unterschied zwischen einer überladenen `CLAUDE.md` und echtem Harness Engineering auf einen Satz:

> *Prompt-Regeln wie „bitte halte unsere Schichtenarchitektur ein" sind Hoffnungen. Tests, die den Build rot werden lassen, sind Garantien.*

Wer eine 300-Zeilen-`CLAUDE.md` pflegt, bezahlt doppelt:
- **Ökonomisch:** Jeder Token in `CLAUDE.md` wird in jedem einzelnen Turn erneut in den Kontext geladen — egal ob du gerade ein Flyway-Skript schreibst oder einen CSS-Abstand korrigierst.
- **Qualitativ:** Je mehr widersprüchliche oder situationsabhängige Regeln dauerhaft im Systemprompt stehen, desto eher geht Regel Nr. 47 im Rauschen unter.

Die richtige Frage lautet also nicht: *„Wie erkläre ich Claude in `CLAUDE.md` alles über unser Projekt?"* Sondern: **„Wie zeige ich Claude in möglichst wenigen Zeilen, *wo* welche Wahrheit liegt — und *wer* sie deterministisch prüft?"**

---

## Was eine minimale `CLAUDE.md` stattdessen tut: Routing-Tabelle statt Enzyklopädie

Eine minimale `CLAUDE.md` löscht die Dokumentation nicht — sie **indiziert** sie. Sie beantwortet für jede Session genau fünf Dinge:

1. **Source-of-Truth-Rangfolge:** Was schlägt was bei Widersprüchen? (z. B. `docs/specs/` → `docs/architecture/arc42.md` → `docs/adr/` → Code)
2. **Stack & exakte Versionen:** Damit kein veraltetes API-Wissen aus dem Training geraten wird (z. B. Java 21, Spring Boot 3.4, Maven Wrapper, Angular 19).
3. **Autoritative Befehle:** Wie wird gebaut, getestet, gelintet und architektonisch verifiziert?
4. **Explizite Pointer („Wann du was liest"):** Klare Pfade auf `docs/architecture/arc42.md`, `docs/adr/`, Fachspezifikationen und `.claude/rules/` — geladen erst *bei Bedarf*.
5. **Wenige nicht-verhandelbare Leitplanken:** Nur Regeln, die wirklich in *jedem* Turn gelten und nicht bereits durch Linter oder Compiler abgefangen werden.

Im konkreten Vorher-Nachher-Diff für ein typisches Java/Spring-Boot-Backend sieht die Entschlackung so aus:

```diff
--- a/CLAUDE.md (3.100 Tokens, gewachsen über 6 Monate)
+++ b/CLAUDE.md (~420 Tokens, Routing-Tabelle)
@@ -1,118 +1,39 @@
-# OrderService Engineering Guide
-
-## Architektur & Design-Prinzipien
-Unser System folgt einer hexagonalen Architektur. Der Domain-Kern darf niemals
-Abhängigkeiten auf Spring, JPA oder REST-Controller haben. Alle eingehenden
-Requests gehen durch Adapter in `adapter/in/web`, rufen Application Services
-auf und nutzen Output-Ports in `application/port/out`. Vermeide Field Injection
-mit `@Autowired`, nutze immer Constructor Injection und Lombok oder Records.
-... [80 Zeilen Architekturprosa, JPA-Tipps und Error-Handling-Beispiele] ...
-
-## Team-Konventionen & Git-Workflow
-- Commits immer nach Conventional Commits (`feat:`, `fix:`, `refactor:`).
-- Für Datenbankänderungen nutzen wir Flyway unter `db/migration/Vxxx__...`.
-- Vor jedem Release: 1. Changelog aktualisieren, 2. Tag setzen, 3. ...
-... [45 Zeilen Checklisten und Frontend-Ausnahmen] ...
+# OrderService
+
+## Source of Truth (Rangfolge bei Konflikten)
+1. Fach-Specs: `docs/specs/`
+2. Architektur: `docs/architecture/arc42.md` und akzeptierte ADRs in `docs/adr/`
+3. Implementierung & ArchUnit-Tests (im Zweifel schlägt der grüne Test die Prosa)
+
+## Stack
+- Backend: Java 21, Spring Boot 3.4, PostgreSQL 16, Flyway, JUnit 5, ArchUnit
+- Frontend: Angular 19 (Standalone Components, Signals)
+
+## Verifikation (vor "fertig" zwingend grün)
+- `./mvnw test` — Unit-Tests & ArchUnit-Regeln
+- `./mvnw verify -Pintegration` — Integrationstests (Testcontainers)
+- `npm --prefix frontend test -- --watch=false` — Angular-Tests & Lint
+
+## Wann du welche Doku liest (On-Demand)
+- Modulgrenzen, Ports/Adapters, C4-Sichten → `docs/architecture/arc42.md`
+- Warum eine Technologie/Struktur gewählt wurde → `docs/adr/README.md`
+- Neue Fachlogik oder Akzeptanzkriterien → zugehörige Datei in `docs/specs/`
+- Pfad-spezifische Code-Konventionen → automatisch über `.claude/rules/`
+- Mehrstufige Workflows (Release, Migration, Review) → `.claude/skills/`
+
+## Harte Leitplanken (immer gültig)
+- Keine Secrets, Tokens oder echte Kundendaten in Code, Tests oder Logs.
+- Wenn eine Spec mehrdeutig ist oder einem ADR widerspricht: stoppen und fragen, nicht raten.
```

Die gesamte Architektur bleibt erhalten — aber sie liegt dort, wo auch menschliche Entwickler nachschauen (`arc42.md` und `docs/adr/`), während Claude sie nur dann lädt, wenn die Aufgabe es erfordert.

---

## Wohin mit Team-Konventionen und Architekturregeln?

In [Post 2 dieser Serie](/tech/das-harness-in-fuenf-schichten/) haben wir die fünf Schichten von Claude Code betrachtet. In Verbindung mit Simon Martinellis Trennlinie zwischen **Tests** und **Hooks** ergibt sich für Enterprise-Teams eine klare Verteilungsmatrix:

| Schicht / Artefakt | Was gehört hierhin? | Wann geladen? | Durchsetzung | Token-Kosten pro Turn | Gilt auch für Menschen (`git clone`)? |
|---|---|---|---|---|---|
| **`~/.claude/CLAUDE.md`** | Persönliche Arbeitsweise (Antwortsprache, Editor-Vorlieben) | Immer (lokal) | Best Effort (Prompt) | Niedrig (privat) | Nein (lokal) |
| **`./CLAUDE.md`** | Source-of-Truth-Rangfolge, Stack, Build-Befehle, Doku-Pointer | Immer (jeder Turn) | Best Effort (Prompt) | ~350–500 Tokens | Ja (Onboarding-Map) |
| **`docs/architecture/arc42.md` & `docs/adr/`** | Systemkontext, Bausteinsicht, Bounded Contexts, Architekturentscheidungen | **On-Demand** via Pointer | Referenz / Review | **0**, bis gelesen | Ja (Single Source of Truth) |
| **`.claude/rules/*.md`** | Pfad-gebundene Team-Konventionen (Spring, Angular, Flyway, Tests) | **Nur bei passendem `paths:`-Glob** | Best Effort (kontextnah) | **0**, bis Pfad berührt | Teilweise (im Repo versioniert) |
| **`.claude/skills/*/SKILL.md`** | Mehrstufige Prozeduren (Release, DB-Migration, Refactoring) | **Progressive Disclosure** bei Task-Match | Prozedural (Prompt) | Nur Frontmatter-Kurzbeschreibung | Teilweise |
| **ArchUnit / Checkstyle / ESLint / CI** | Schichten, Paketabhängigkeiten, Constructor Injection, API-Verträge | Bei `./mvnw test` / CI | **Deterministisch (Build bricht)** | **0** im Prompt | **Ja — 100 % identisch für Mensch & Agent** |
| **Claude Code Hooks** | Reine Session-Mechanik (z. B. kein „fertig" ohne Testlauf, Secret-Blocker) | Tool-Event / Turn-Ende | **Deterministisch (Exit-Code)** | **0** im Prompt | Nein (Agent-spezifisch) |

Martinellis wichtigste Regel steckt in der letzten Spalte: **Alles, was sich gegen das Repository prüfen lässt, gehört in normale Tests und CI — nicht in Claude-spezifische Hooks.** Warum? Weil Maven, JUnit und ArchUnit nach einem `git clone` sofort für *jeden* Entwickler, jede IDE und jeden beliebigen Agenten (Claude Code, Codex, Gemini CLI) gleichermaßen gelten. Hooks bleiben für das reserviert, was nur die Agenten-Session betrifft (siehe [Post 5](/tech/sensoren-und-hooks/)).

### Konkretes Beispiel 1: Pfad-gebundene Konventionen in `.claude/rules/`

Statt Spring-Konventionen in der globalen `CLAUDE.md` mitzuschleppen, liegen sie in `.claude/rules/spring-backend.md` und laden nur, wenn Claude tatsächlich Backend-Java-Dateien anfasst:

```markdown
---
paths:
  - "src/main/java/**/*.java"
  - "src/test/java/**/*.java"
---

# Spring-Backend-Konventionen

- Services und Controller nutzen ausschließlich Constructor Injection (kein `@Autowired` auf Feldern).
- DTOs in `adapter/in/web` und `adapter/out` sind Java `record`s; Domain-Entities verlassen niemals den Application-Service in Richtung Controller.
- Neue DB-Änderungen immer als vorwärtskompatible Flyway-Migration unter `src/main/resources/db/migration/` anlegen; bestehende `V*__*.sql` niemals nachträglich editieren.
- Fachliche Details und erlaubte Abhängigkeiten stehen in `docs/architecture/arc42.md` (Abschnitt 5: Bausteinsicht).
```

### Konkretes Beispiel 2: Die Architekturregel aus Prosa in ArchUnit übersetzen

Die eigentliche Schichten- und Injection-Disziplin gehört nicht einmal als Hoffnung in `.claude/rules/` — sie gehört in einen ausführbaren Test unter `src/test/java/.../ArchitectureRulesTest.java`:

```java
package com.customerfit.orders.architecture;

import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

import static com.tngtech.archunit.library.Architectures.layeredArchitecture;
import static com.tngtech.archunit.library.GeneralCodingRules.NO_CLASSES_SHOULD_USE_FIELD_INJECTION;

@AnalyzeClasses(
    packages = "com.customerfit.orders",
    importOptions = { ImportOption.DoNotIncludeTests.class }
)
class ArchitectureRulesTest {

    @ArchTest
    static final ArchRule hexagonalLayerBoundaries =
        layeredArchitecture()
            .consideringAllDependencies()
            .layer("Adapters").definedBy("..adapter..")
            .layer("Application").definedBy("..application..")
            .layer("Domain").definedBy("..domain..")
            .whereLayer("Adapters").mayNotBeAccessedByAnyLayer()
            .whereLayer("Application").mayOnlyBeAccessedByLayers("Adapters")
            .whereLayer("Domain").mayOnlyBeAccessedByLayers("Application", "Adapters");

    @ArchTest
    static final ArchRule noFieldInjection = NO_CLASSES_SHOULD_USE_FIELD_INJECTION;
}
```

Wenn ein Agent (oder ein neuer Kollege am Freitagabend) im Domain-Kern plötzlich ein Spring-Repository direkt einbindet oder `@Autowired` auf ein Feld schreibt, gibt es keine Diskussion und keinen Prompt-Drift. `./mvnw test` schlägt sofort mit präziser Paket- und Zeilennennung fehl — und der Agent korrigiert den Verstoß selbst, bevor er den Task überhaupt als erledigt meldet.

---

## Token- und Cache-Ökonomie: Ein ehrliches Rechenmodell

Um den Effekt einer schlanken `CLAUDE.md` realistisch einzuordnen, lohnt sich statt Bauchgefühl ein transparentes **Rechenmodell** auf Basis von Anthropics dokumentierten Prompt-Caching-Faktoren:

- Bei Anthropics Standard-TTL (5 Minuten) kostet ein **Cache Write** das **1,25-Fache** des Basis-Input-Preises, ein **Cache Read** nur das **0,1-Fache** (auf neueren 5.5-Varianten teils 0,05x).
- Läuft der Cache zwischen zwei Arbeitsschritten ab (z. B. nach >5 Minuten Meeting oder Review), springt der Preis für diese Tokens um den Faktor **12,5×** (1,25 / 0,1) zurück auf den vollen Rewrite.

Rechnen wir denselben 40-Turn-Arbeitstag mit **2 Cache-Abläufen (>5 Minuten)** durch — einmal mit 3.000 Tokens Dauerballast in `CLAUDE.md`, einmal mit 450 Tokens Routing-Tabelle (unter der Annahme, dass `arc42.md` mit 1.200 Tokens nur in den 10 Architektur-Turns einmalig gelesen wird):

| Metrik (40 Turns, 2× Cache-Ablauf) | Überladene `CLAUDE.md` (3.000 Tokens) | Minimale `CLAUDE.md` (450 Tokens) + On-Demand `arc42.md` | Delta |
|---|---|---|---|
| **Fixer `CLAUDE.md`-Prefix pro Turn** | 3.000 Tokens | 450 Tokens | -85 % |
| **Cache-Writes für `CLAUDE.md` (3×: Start + 2 Abläufe)** | 9.000 Tokens (× 1,25) | 1.350 Tokens (× 1,25) | -7.650 Write-Tokens |
| **Cache-Reads für `CLAUDE.md` (37×)** | 111.000 Tokens (× 0,1) | 16.650 Tokens (× 0,1) | -94.350 Read-Tokens |
| **On-Demand-Lesen von `arc42.md` (10 Turns)** | *(schon im Prefix enthalten)* | 1.200 Read-Anteil bei Bedarf | gezielt geladen |
| **Aufmerksamkeits-Rauschen pro Turn** | Hoch (irrelevant für 80 % der Turns) | Minimal (nur Routing + aktuelle `.claude/rules/`) | Weniger Regel-Drift |

Wichtiger als die reinen Cent-Beträge am Prefix selbst ist der zweite Effekt: **Aufmerksamkeitsverdünnung**. In einer 3.000-Token-`CLAUDE.md` konkurrieren Java-Packaging-Regeln mit Frontend-CSS-Hinweisen und Release-Prozeduren um denselben Fokus — und verdrängen im Zweifel genau die fachliche Spec, an der der Agent gerade arbeitet.

---

## Die Human-LLM-Schleife: Wie du deine gewachsene `CLAUDE.md` heute entschlackst

Die typische Fehlerdynamik in Teams verläuft fast immer gleich: Ein Agent bricht eine Konvention → ein Entwickler ergänzt aus Frust drei neue Absätze in `CLAUDE.md` → nach drei Monaten hat die Datei 250 Zeilen → der Agent übersieht Regel Nr. 47 → das Team fügt noch strengere Großbuchstaben-Regeln (*„WICHTIG: NIEMALS..."*) hinzu, was das Signal-Rausch-Verhältnis weiter verschlechtert.

Der Ausweg ist kein besseres Prompt-Wording, sondern konsequentes **Triage-Refactoring**: Jede Zeile in `CLAUDE.md` muss begründen, warum sie nicht in `arc42.md`, `.claude/rules/`, `.claude/skills/` oder einem deterministischen Test besser aufgehoben ist.

<details>
  <summary>Exaktes Audit-Prompt zum Entschlacken deiner CLAUDE.md (ohne direkte Änderungen)</summary>

```markdown
Analysiere unsere bestehende `./CLAUDE.md` (und ggf. `~/.claude/CLAUDE.md`) als erfahrener Harness-Architekt.
Nimm noch KEINE Änderungen an Dateien vor — zeige zuerst eine vollständige Klassifikation und einen Vorschlag als Diff.

Klassifiziere jeden Abschnitt und jede einzelne Regel nach genau einer Kategorie:
1. KEEP (Routing/Befehle): Gehört in die minimale CLAUDE.md (< 500 Tokens), weil sie in JEDEM Turn gilt (Source-of-Truth-Rangfolge, Stack-Versionen, Build/Test-Befehle, Doku-Pointer).
2. MOVE -> docs/architecture/: Architekturerklärung oder Begründung, die On-Demand in `arc42.md` oder ein ADR gehört.
3. MOVE -> .claude/rules/: Konvention, die nur für bestimmte Dateipfade/Module gilt (gib konkretes `paths:`-Glob an).
4. MOVE -> .claude/skills/: Mehrstufige Prozedur/Checkliste, die nur bei bestimmten Aufgaben gebraucht wird.
5. REPLACE -> ArchUnit/Linter/CI: Strukturelle oder stilistische Regel, die sich deterministisch durch einen Test oder Linter erzwingen lässt (nenne konkretes Tool/Regel).
6. DELETE: Veraltet, redundant oder reines LLM-Wunschdenken ohne Mehrwert.

Ausgabeformat:
- Tabelle: [Aktuelle Regel/Abschnitt] | [Kategorie] | [Ziel] | [Begründung]
- Vorschlag für die neue minimale `./CLAUDE.md` als `diff`-Block
- Liste aller Regeln aus Kategorie 5, die als nächstes in Tests/CI wandern sollten.
```

</details>

---

## Failure Modes

- **Nur löschen, ohne umzuziehen.** Wer Regeln aus `CLAUDE.md` streicht, ohne sie in `arc42.md`, `.claude/rules/` oder `ArchUnit` aufzufangen, verliert echtes Domänenwissen statt Ballast.
- **Tote Pointer.** Ein Verweis auf `docs/architecture/arc42.md`, der auf eine veraltete Datei von 2023 zeigt, ist schlimmer als gar kein Pointer — dann halluziniert der Agent gegen veraltete Architektur.
- **Alles in Claude-Hooks statt in CI.** Wenn eine Regel auch für menschliche Entwickler und andere Agenten gelten soll, gehört sie in `./mvnw test` / CI, nicht exklusiv in `.claude/settings.json`.
- **18 Monate am perfekten „Enterprise Harness" bauen.** Fang mit *einem* Projekt, *einer* 40-Zeilen-`CLAUDE.md` und *zwei* ArchUnit-Tests an — und erweitere erst, wenn echte Reibung im Alltag danach zieht.

---

## Die Faustregel

> *Deine `CLAUDE.md` ist eine Straßenkarte, kein Gesetzbuch. Erklärungen gehören in `arc42` und ADRs, Pfad-Konventionen in `.claude/rules/`, Workflows in Skills — und alles, was nicht gebrochen werden darf, in Tests, die den Build rot färben.*

---

## Weiterführende Quellen

- **Simon Martinelli** — [*Harness Engineering: Why a Minimal CLAUDE.md and a Good Architecture Document Belong Together*](https://martinelli.ch/harness-engineering-why-a-minimal-claude-md-and-a-good-architecture-document-belong-together/) (September 2026) — die direkte Vorlage für die Trennung von minimaler `CLAUDE.md`, `arc42`-Dokument und deterministischen `ArchUnit`-Sensoren.
- **Matthew Skelton** — [*Reframing the AI-native SDLC in terms of stewardship boundaries*](https://matthewskelton.com/blog/reframing-the-ai-native-sdlc-in-terms-of-stewardship-boundaries) (August 2026) & **Team Topologies** ([`teamtopologies.com/ai`](https://teamtopologies.com/ai)) — zum *Thinnest Viable Platform*-Prinzip und der Gleichsetzung von Team-Cognitive-Load und LLM-Kontextfenstern.
- **Gregor Hohpe** — *Platform Strategy* — zur 18-Monats-Falle zentraler Plattformen, die sowohl für fortgeschrittene als auch für weniger reife Teams am Bedarf vorbeibauen.
- **Zalando Engineering** — [*Agentic Engineering at Zalando: A Snapshot*](https://engineering.zalando.com/posts/2026/08/agentic-engineering-at-zalando-a-snapshot.html) (August 2026) — Praxisbericht über Plattform-Autonomie und Referenzkonfigurationen auf >250-Team-Skala.
- **Verwandte Posts in diesem Blog:** [Post 2: Das Harness in fünf Schichten](/tech/das-harness-in-fuenf-schichten/) · [Post 5: Sensoren und Hooks](/tech/sensoren-und-hooks/) · [Post 12: Modelle werden Commodity. Das Harness nicht](/tech/modelle-commodity-harness-nicht/).
