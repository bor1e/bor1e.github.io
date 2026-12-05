---
title: "Eigene Software Factory aufbauen: Vom Hype um 11.000 PRs zu einem schlanken Email-Clarifier-Workflow"
date: 2026-12-05
draft: false
description: "Primärquellen-Check zu SpaceXSI, Stripe, Ramp und StrongDM — plus ein vollständiger Architektur-Blueprint für eine asynchrone Software Factory mit Email-Clarifier-Gate, State-Rehydration, Restate-Awakeables und Schutz gegen Indirect Prompt Injection."
tags: ["software-factory", "claude-code", "harness", "hitl", "clarifier", "restate", "github-actions", "security", "architecture"]
categories: ["tech"]
personas: ["tech"]
---

> *Invertierte Vertrauenspyramide: Den größten Teil des Aufwands in Codebase-Architektur, Typen, Linter und deterministische Verifikation investieren — und nur eine dünne Schicht Prosa-Regeln darüber legen.*
> — Kernthese der *Inverse Pyramid of Trust* (sinngemäß nach Lauren Tan, AI Engineer Code 2026)

---

## 1. Realitätscheck statt LinkedIn-Mythos

Alle paar Wochen kursiert eine neue „Software Factory"-Zusammenfassung. Zuletzt hieß es auf LinkedIn, **SpaceX** betreibe die beste Software Factory der Welt: *11.000 PRs pro Monat, 0,5 % Revert-Rate, React `useEffect` verboten, 99 % der Kommentare verboten, TLA+ und Lean überall, und Entwicklerin Cindy verbrenne 70 % ihrer Tokens für Verifikation.*

Wer für das eigene Engineering-Design auf die Primärquellen schaut — **Lauren Tans (`@poteto`)** 17-Minuten-Vortrag [*„All Code Is Slop (Except Mine)"*](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine) beim AI Engineer Code 2026 ([YouTube](https://www.youtube.com/watch?v=O_zcc6Xl12g)) sowie ihr Open-Source-Plugin [`cursor/plugins/tree/main/pstack`](https://github.com/cursor/plugins/tree/main/pstack) — findet fünf wichtige Einordnungen:

1. **Nicht SpaceX-Raketen, sondern das Grok-Bot-Team:** Die 11.000 PRs stammen aus *einem* Monat eines Electron-Desktop-Teams bei **SpaceXSI** (*SpaceX Super Intelligence LLC*, vormals xAI — seit Februar 2026 SpaceX-Tochter, die über Tochtergesellschaften auch Cursor betreibt). Rund 227 Contributors (inklusive Drive-by-Commits; Tan selbst ~3.000 PRs) lieferten dabei ~1 Release pro Tag. Die ~0,5 % Revert-Rate erfasst allerdings keine Bugs, die über Folge-PRs vorwärts gefixt wurden. Der interne Rahmen **Dune** überträgt direkte Lektionen aus Cursors Electron-Codebase (z. B. Dependency-Graph-Checks und Lints gegen Cross-Imports zwischen `electron-main` und `electron-renderer`).
2. **`pstack` ist Cursor-nativ — nutzt aber standardmäßig Claude-Modelle:** Das MIT-lizenzierte Repo (`643` Dateien, `60` Skills) ist nativ für **Cursor** geschrieben (`.cursor-plugin/plugin.json`, Cursor `/loop` und Cursor-Tool-Namen); Claude Code wird über einen sekundären Adapter in `docs/harness/claude-code.md` unterstützt. Die vorkonfigurierten Standard-Modelle sind dennoch **Anthropic Claude** (`claude-opus-5-5-xhigh-fast` / `claude-fable-5-2-high`, ergänzt um `gemini-4-neon-xhigh` für Cross-Vendor-Judging).
3. **„Cindy" ist extern, und „Bombadil" ist Open Source von Antithesis:** Die zitierte Entwicklerin mit 70 % Verifikations-Tokens ist **Cindy Sridharan** aus einem öffentlichen Tweet — keine SpaceXSI-Mitarbeiterin. Und das Property-based UI-Testing stammt aus [`antithesishq/bombadil`](https://github.com/antithesishq/bombadil) (MIT, Linear Temporal Logic Invariants).
4. **TLA+ und Lean sind dort experimentell, kein Produktionsstandard:** Tan sagt im Transkript ausdrücklich, dass sie mit TLA+ (Cross-Device-Notifications) und Lean (flackerfreie Virtualisierung) experimentieren — *„certainly not a silver bullet"*.
5. **Der eigentliche Kern heißt *Inverse Pyramid of Trust*:** Die geringste Hebelwirkung hat Prosa (Regeln, Skills). Das Fundament sind Architektur (Dune), statische Checks, Runtime-Checks (Chrome DevTools Protocol) und Property-Tests.

Auch andere dokumentierte Engineering-Factories ziehen eine klare Grenze:

- **Stripe Minions:** Slack-getriggerte Hintergrund-Agenten in isolierten AWS-EC2-Devboxen liefern **>1.300 PRs pro Woche** — bei **100 % menschlichem PR-Review** vor dem Merge.
- **Ramp Inspect:** Läuft in isolierten Modal-Sandboxes nach der Devise *„the Body over the Brain"* — geschlossene Laufzeit-Verifikation (Tests, API-Calls, Logs, Deploy-Previews) schlägt Prompt-Tuning.
- **Spotify Honk:** Claude-Code-basierte Hintergrund-Agenten auf Backstage/Fleet-Management-Basis; Spotifys wichtigste Warnung lautet, dass **Code Review zum primären Engpass wird**, sobald Agenten asynchron PRs erzeugen.
- **StrongDM Dark Factory** ([`factory.strongdm.ai`](https://factory.strongdm.ai)): Das Gegenextrem ohne menschlich geschriebenen oder reviewten Code — erfordert einen eigenen **Digital Twin Universe** (Verhaltensklone von Okta, Jira, Slack) und Token-Budgets um ~1.000 \$ pro Entwickler und Tag. Als Nordstern für Szenario-Validierung lehrreich, für Tag 1 klares Over-Engineering.

---

## 2. Die State Machine für das Email-Clarifier-Gate

In [Clarifier](/tech/clarifier/) ging es um die HTML-Brücke zwischen Git-Spezifikation und Fachseite. In einer asynchronen Software Factory verschiebt sich dasselbe Problem in die Laufzeit-Orchestrierung:

- **Ungeprüftes Raten:** Der Agent füllt Lücken mit plausiblen Annahmen und kommentiert Workarounds in den Code.
- **Blockierendes Warten:** Der Worker bleibt im Terminal oder Container offen, bis ein Timeout zuschlägt.
- **Saubere State Machine (`0` Idle-Compute):** Der Worker durchläuft `[PREP] -> [AWAITING_CLARIFICATION] -> [RESUMED] -> [VERIFY] -> [PR]`. Sobald Fakten fehlen oder eine schwer umkehrbare Architekturentscheidung offen ist, persistiert er den Zustand auf dem Feature-Branch, beendet den Runner und wartet auf eine kryptografisch signierte Entscheidung.

```mermaid
stateDiagram-v2
  [*] --> PREP: Ticket / Dispatch
  PREP --> VERIFY: Spec eindeutig
  PREP --> AWAITING_CLARIFICATION: Open Questions -> Commit CLARIFIER_STATE.json
  AWAITING_CLARIFICATION --> AWAITING_CLARIFICATION: 0 Idle Compute (E-Mail mit Einmal-Link)
  AWAITING_CLARIFICATION --> RESUMED: Signiertes Clarifier-JSON + Nonce OK
  RESUMED --> VERIFY: Deterministische Umsetzung + Rebase-Check
  VERIFY --> PR: Build + Lint + ArchUnit + Tests gruen
  PR --> [*]: Human Review & Merge
```

### Der Datenvertrag: `CLARIFIER_STATE.json` auf dem Feature-Branch

Statt opaker CLI-Session-Logs liegt der Zustand explizit, git-diffbar und harness-agnostisch auf dem Branch:

```json
{
  "schema_version": "1.0",
  "workflow_id": "wf-2026-12-05-ord-418",
  "gate_id": "gate-1",
  "gate_count": 1,
  "max_gates": 2,
  "status": "AWAITING_CLARIFICATION",
  "base_branch": "main",
  "branch": "factory/ord-418-invoice-export",
  "actor_email": "owner@example.org",
  "questions": [
    {
      "id": "q1",
      "kind": "fact",
      "prompt": "Welches Aufbewahrungs-Cutoff gilt für Storno-PDFs im Export?",
      "options": [
        { "id": "A", "label": "Kalenderjahr (01.01.–31.12.)" },
        { "id": "B", "label": "Gleitende 10 Jahre ab Buchungsdatum" }
      ]
    },
    {
      "id": "q2",
      "kind": "design",
      "prompt": "Wie soll der Export ausgeliefert werden?",
      "options": [
        { "id": "A", "label": "Asynchroner Job + Presigned Object-Storage-Link" },
        { "id": "B", "label": "Synchroner HTTP-Stream im Request" }
      ],
      "recommended_option_id": "A",
      "rationale": "Vermeidet Gateway-Timeouts bei >10.000 Belegen."
    }
  ],
  "answers": {},
  "expires_at": "2026-12-08T21:00:00Z"
}
```

---

## 3. Architektur-Entscheidungen im Vergleich

### A) Orchestrierung für mehrtägige Pausen

| Option | Pause / Resume-Mechanismus | Idle Compute | Self-Host & DSGVO (DE) | Betriebsaufwand | Wann wählen? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub Actions + `CLARIFIER_STATE.json`** | Workflow beendet sich; Resume via `repository_dispatch` | **Null** | SaaS GHA (oder DE Self-Hosted Runner; GitHub-Metadaten bleiben US-Cloud) | **Minimal (0 Extra-Infra)** | **Phase 1 MVP** — ideal zum Validieren des Flows ohne eigene Server. |
| **Restate** ([`restate.dev`](https://restate.dev)) | **Awakeables** (`ctx.awakeable()`) + `POST /restate/awakeables/{id}/resolve` | **Null** | **Sehr stark** — einzelne Rust-Binary + lokales Volume, **keine externe DB** | **Niedrig** (1 kleiner DE-VPS) | **Phase 2 (DSGVO-Favorit)** für durable Timeouts, Reminder und Replay. |
| **Cloudflare Workflows** | `step.waitForEvent('name', { event, timeout })` | **Null** | SaaS-only (EU-Pinning abhängig von Data-Localization-Tarif) | **Niedrig** auf CF | Dünner Orchestrator; schwere Builds laufen auf externen Runnern. |
| **LangGraph** | `interrupt()` + Checkpointer (`AsyncPostgresSaver`) + `Command(resume=...)` | **Null** | Self-hostable (Python/JS + Postgres) | **Mittel** | Wenn der Agent-Graph ohnehin tief in Python/LangGraph lebt. |
| **Temporal** | Workflow Signals / Updates | **Null** | Self-hostable, aber mehrteilig | **Sehr hoch** (Cluster + DB) | Erst wenn ein Plattform-Team Temporal bereits produktiv betreibt. |

### B) Rückkanal: Signierter Clarifier-Link vs. E-Mail-Antwort (Inbound Webhook)

| Kriterium | Outbound-E-Mail + signiertes Clarifier-HTML-Formular *(Default)* | Inbound-E-Mail-Antwort (Resend Inbound / Cloudflare / Postmark) |
| :--- | :--- | :--- |
| **Eingabeformat** | **Deterministisches JSON** (disjunkte Options-IDs `A \| B \| C`) | Freitext + zitierte Threads + Firmen-Signaturen; fragile MIME-Bereinigung |
| **Sicherheit** | HMAC-SHA256-Einmal-Token (+ optional Corporate SSO/OIDC auf dem Formular) | SPF/DKIM/DMARC + strikte Sender-Allowlist + HMAC-`Reply-To`-Tag; größere Injection-Fläche |
| **IT-/DNS-Hürde** | **Minimal** — nur ausgehende E-Mail, **keine MX-Änderung** | Subdomain-MX-Routing oder IMAP-Polling-Zugang erforderlich |
| **2026-Anbieterlage** | Jeder EU-SMTP / Postmark / Resend Outbound | [Resend Inbound](https://resend.com/docs/inbound) (live seit Nov. 2025, Metadata-first `email.received`), [Cloudflare Email Workers](https://developers.cloudflare.com/email-routing/email-workers/) (natives SPF/DKIM/DMARC), [Postmark Inbound](https://postmarkapp.com/developer/webhooks/inbound-webhook) |

---

## 4. Konkrete Blueprints (Hardened TypeScript, Restate & GHA)

### A) Gehärteter Token-Verifier für den Clarifier-Resume-Webhook (TypeScript)

Ein klassischer Review-Bug bei selbstgebauten HMAC-Verifikationsfunktionen sind stringbasierte Längenvergleiche auf Base64url-Strings, ungefangenes `JSON.parse` oder fehlende Bindung an den Ziel-Gate-Kontext. Diese Variante prüft rohe 32-Byte-SHA-256-Digests konstantzeitsicher, erzwingt `workflowId`/`gateId`-Match und konsumiert den Einmal-Nonce atomar:

```typescript
import { createHmac, timingSafeEqual } from "node:crypto";

export interface ClarifierGateTokenPayload {
  workflowId: string;
  gateId: string;
  actorEmail: string;
  nonce: string;
  expEpochSec: number;
}

export interface NonceStore {
  /** Atomically marks nonce as used; returns false if already consumed or unknown. */
  consumeOnce(nonce: string, expiresAtEpochSec: number): Promise<boolean>;
}

const BASE64URL_SHA256_RE = /^[A-Za-z0-9_-]{43}$/;

export async function verifyClarifierActionToken(
  token: string,
  secret: string,
  expected: { workflowId: string; gateId: string },
  nonceStore: NonceStore,
  nowEpochSec = Math.floor(Date.now() / 1000),
): Promise<ClarifierGateTokenPayload> {
  if (secret.length < 32) {
    throw new Error("HMAC secret must be at least 32 characters");
  }

  const parts = token.split(".");
  if (parts.length !== 2) {
    throw new Error("Malformed action token format");
  }

  const [encodedPayload, providedSig] = parts;
  if (!BASE64URL_SHA256_RE.test(providedSig)) {
    throw new Error("Malformed signature encoding");
  }

  const providedMac = Buffer.from(providedSig, "base64url");
  const expectedMac = createHmac("sha256", secret)
    .update(encodedPayload)
    .digest();

  if (
    providedMac.length !== expectedMac.length ||
    !timingSafeEqual(providedMac, expectedMac)
  ) {
    throw new Error("Invalid token signature");
  }

  let parsed: unknown;
  try {
    parsed = JSON.parse(
      Buffer.from(encodedPayload, "base64url").toString("utf8"),
    );
  } catch {
    throw new Error("Malformed token JSON payload");
  }

  if (typeof parsed !== "object" || parsed === null) {
    throw new Error("Invalid token payload object");
  }

  const payload = parsed as Partial<ClarifierGateTokenPayload>;
  if (
    typeof payload.workflowId !== "string" ||
    typeof payload.gateId !== "string" ||
    typeof payload.actorEmail !== "string" ||
    typeof payload.nonce !== "string" ||
    typeof payload.expEpochSec !== "number"
  ) {
    throw new Error("Incomplete token claims");
  }

  if (
    payload.workflowId !== expected.workflowId ||
    payload.gateId !== expected.gateId
  ) {
    throw new Error("Token scope mismatch");
  }

  if (payload.expEpochSec <= nowEpochSec) {
    throw new Error("Clarifier link expired");
  }

  const firstUse = await nonceStore.consumeOnce(
    payload.nonce,
    payload.expEpochSec,
  );
  if (!firstUse) {
    throw new Error("Clarifier token already used (replay blocked)");
  }

  return payload as ClarifierGateTokenPayload;
}
```

### B) Phase-2-Orchestrierung mit `@restatedev/restate-sdk` (Awakeables)

Auf einer einzelnen Restate-Instanz suspendiert der Handler ohne laufenden Container und erwacht exakt dann, wenn der verifizierte Webhook `POST /restate/awakeables/{id}/resolve` aufruft:

```typescript
import * as restate from "@restatedev/restate-sdk";

export interface TicketRequest {
  ticketId: string;
  branch: string;
  actorEmail: string;
}

export interface ClarifierAnswers {
  gateId: string;
  selections: Record<string, string>;
  answeredBy: string;
}

export const clarifierFactory = restate.service({
  name: "ClarifierFactory",
  handlers: {
    runTicket: async (ctx: restate.Context, req: TicketRequest) => {
      const prep = await ctx.run("prep-spec", () =>
        runPrepWorker(req.ticketId, req.branch),
      );

      if (prep.needsClarification) {
        const { id: awakeableId, promise } = ctx.awakeable<ClarifierAnswers>();

        await ctx.run("send-clarifier-email", () =>
          sendClarifierEmail(req.actorEmail, awakeableId, prep.gateId),
        );

        // Suspends durably with 0 idle compute until POST /restate/awakeables/{id}/resolve
        const answers = await promise;

        await ctx.run("apply-answers", () =>
          commitClarifierAnswers(req.branch, answers),
        );
      }

      return ctx.run("implement-and-open-pr", () =>
        runBuildAndOpenPr(req.ticketId, req.branch),
      );
    },
  },
});
```

*(Die Hilfsfunktionen `runPrepWorker`, `sendClarifierEmail`, `commitClarifierAnswers` und `runBuildAndOpenPr` kapseln den jeweiligen Runner-Aufruf über HTTP oder CLI.)*

### C) Phase-1-Workflow-Diff: Vom „ratenden Agenten" zum deterministischen Clarifier-Gate

Beachte vier technische Details im Diff: `concurrency` gegen doppelte Resume-Läufe, explizite CLI-Budget-/Tool-Grenzen (`--max-turns`, `--max-budget-usd`, `--disallowedTools`), Commit/Push von `CLARIFIER_STATE.json` **vor** dem E-Mail-Versand und Status-Prüfung statt bloßer Dateiexistenz:

```diff
--- a/.github/workflows/agent-worker.yml (naiver Hintergrund-Loop)
+++ b/.github/workflows/agent-worker.yml (Clarifier-Gate + 0 Idle Compute)
@@ -1,14 +1,33 @@
 name: Agent Worker
 on:
   workflow_dispatch:
+    inputs:
+      workflow_id: { required: true, type: string }
+      branch: { required: true, type: string }
+concurrency:
+  group: factory-${{ inputs.workflow_id }}
+  cancel-in-progress: false
 jobs:
   run:
     runs-on: ubuntu-latest
     steps:
       - uses: actions/checkout@v4
-      - name: Run agent end-to-end
-        run: |
-          claude -p "Implementiere Ticket #$TICKET_ID und eröffne einen PR.
-          Wenn etwas unklar ist, triff eine sinnvolle Annahme und dokumentiere sie im Kommentar."
+        with:
+          ref: ${{ inputs.branch }}
+      - name: Prep & Clarification Check
+        run: |
+          claude -p --output-format json --max-turns 8 --max-budget-usd 0.50 \
+            --disallowedTools "Bash,Edit,WebFetch,WebSearch" \
+            --allowedTools "Read,Glob,Grep,Write(CLARIFIER_STATE.json)" \
+            "Prüfe Spec und Architektur. Bei Unklarheiten oder Faktenfragen: NICHT raten,
+             keine Workarounds, keine Code-Kommentare — schreibe CLARIFIER_STATE.json
+             mit status=AWAITING_CLARIFICATION und max. 5 geschlossenen Fragen."
+      - name: Commit State & Dispatch Clarifier Email
+        if: ${{ success() }}
+        run: |
+          if [ "$(jq -r '.status' CLARIFIER_STATE.json 2>/dev/null)" = "AWAITING_CLARIFICATION" ]; then
+            git config user.name "clarifier-bot" && git config user.email "bot@example.org"
+            git add CLARIFIER_STATE.json && git commit -m "Pause for clarification" && git push
+            ./scripts/send-clarifier-email.sh CLARIFIER_STATE.json
+          fi
+      # Job endet hier mit 0 Idle-Compute; Resume via repository_dispatch: clarifier_resolved
```

---

## 5. State-Rehydration, Concurrency & Failure Modes

### Warum frische Rehydration `--resume <session_id>` auf Dauerläufern schlägt

Auf ephemeren CI-Runnern ist ein `--resume <session_id>` über mehrere Tage aus zwei Gründen brüchig:

1. **Verfallener Session- und Cache-Zustand:** Lokale Session-Transkripte liegen im Runner-Dateisystem (`~/.claude/projects/`), nicht im Git-Repo. Und selbst wenn man sie cached, läuft Anthropics Standard-Prompt-Cache bereits nach 5 Minuten ab (nächster Turn zahlt `1.25x` Cache-Write statt `0.1x` Cache-Read).
2. **Sauberer Neustart über Git-State:** Wenn der Resume-Worker schlicht `git checkout <branch>` ausführt, eine minimale `CLAUDE.md` (<500 Tokens) plus `CLARIFIER_STATE.json` (mit befülltem `answers`-Objekt) liest, ist der gesamte Zustand git-auditierbar, reproduzierbar und nicht an ein einziges Agenten-CLI gebunden.

### Vier konkrete Failure Modes und ihre Gegenmaßnahmen

1. **Doppel-Klick oder Webhook-Replay:** Atomares `consumeOnce` auf den Nonce, Restates idempotentes `/resolve` und ein GHA-`concurrency`-Lock verhindern zwei parallele Implementierungs-Runs auf demselben Branch.
2. **Klärungs-Ping-Pong-Endlosschleife:** Hartes `max_gates: 2` in `CLARIFIER_STATE.json` plus `--max-turns` und `--max-budget-usd` im CLI brechen Endlos-Rückfragen deterministisch ab und eskalieren an ein menschliches Ticket.
3. **Base-Branch-Drift während mehrtägiger Pause:** Während das E-Mail-Gate wartet, wandert `main` weiter. Der Resume-Job beginnt immer mit `git fetch origin main` + Mergeability-/Rebase-Check und bricht bei Konflikten sauber ab, statt kaputte Auto-Merges zu bauen.
4. **Still abgeschwächte Tests oder CI-Bypass:** Schutz über `CODEOWNERS` / `PreToolUse` auf `.github/workflows/`, `CLAUDE.md`, `.claude/settings.json` und ArchUnit-Regeln — ein Agent darf keine Verifier lockern, um grün zu werden.

---

## 6. Bedrohungsmodell: Die *Lethal Trifecta* entschärfen

Sobald ein Coding-Agent externe Nachrichten (E-Mails, Formular-Notizen, GitHub-Issues) liest **und** Shell-/Git-Zugriff hat, entsteht Simon Willisons **Lethal Trifecta** (OWASP LLM01 / Agentic Applications): Zugriff auf private Daten + Kontakt mit nicht-vertrauenswürdigem Input + Ausführung/Kommunikation nach außen.

System-Prompts stoppen keine indirekte Prompt-Injection. Die Isolation muss architektonisch sein:

- **Schema-Zwang statt Freitext:** Clarifier-Antworten liefern nur vordefinierte Options-IDs (`A | B | C`). Falls jemals E-Mail-Antworten oder freie Notizen zugelassen werden, extrahiert zuerst ein **tool-loses Quarantäne-Modell** (kein Bash-, Datei- oder Netz-Zugriff) strikt typisierte Felder.
- **Egress-Allowlist & Secret-Trennung:** Die Coding-Sandbox darf ausgehend ausschließlich das LLM-Gateway und benötigte Paket-Registries erreichen. Keine Produktions-Secrets und kein `HMAC_SECRET` in der Coding-Sandbox — nur ein kurzlebiges, auf den Feature-Branch begrenztes Git-Token.
- **PR-Only-Exit-Gate:** Die Factory pusht niemals direkt auf `main`. Ohne grüne deterministische CI und menschliches Approval erfolgt kein Merge.

---

## 7. Budget- & Messmodell (Hypothese vor Pilot-Telemetrie)

Aus der Literatur lassen sich harte Grenzen für das eigene Kosten- und Qualitäts-Monitoring ableiten — echte Produktionszahlen müssen danach im eigenen Pilot-Repo über `CLAUDE_CODE_ENABLE_TELEMETRY=1` und `ccusage` gemessen werden:

| Phase / Komponente | Hard-Cap / Richtwert (Design-Annahme) | Was gemessen wird |
| :--- | :--- | :--- |
| **Prep-Check (`claude -p`)** | Hart gedeckelt: `--max-turns 8`, `--max-budget-usd 0.50` | **False-Pause-Rate:** Wie oft pausiert der Agent unnötig trotz eindeutiger Spec? |
| **Clarifier-Pause (E-Mail-Wartezeit)** | **0 \$ Idle-Compute** (Runner / Handler terminiert bzw. suspendiert) | **Gate-Cycle-Time:** Median von E-Mail-Versand bis Webhook-Submit |
| **Resume + Verification Loop** | Orientierung: ~70 % Verifikations-Anteil (Cindy Sridharan / Lauren Tan) | **Verification-Token-Anteil** & **Cost per Merged PR** (`ccusage`) |
| **Orchestrierung (Phase 1 vs. Phase 2)** | Phase 1: 0 Extra-Infra · Phase 2: 1 kleiner DE-VPS (Restate, 0 ext. DB) | **Rework-Rate:** Anteil gemergter Factory-PRs mit Bugfix-Follow-up binnen 7 Tagen |

---

## 8. Der 4-Stufen-Fahrplan

1. **Stufe 0 — Fundament (*Inverse Pyramid of Trust*):** Pilot-Repo mit [minimaler `CLAUDE.md` + `arc42`](/tech/thinnest-viable-harness-minimale-claude-md/), Typen, Lintern und ArchUnit-Regeln in CI absichern.
2. **Stufe 1 — Kleinstes Clarifier-Gate (0 Extra-Infra):** GitHub Actions (`--allowedTools`, `--max-budget-usd`) + `CLARIFIER_STATE.json` auf dem Branch + signierter Clarifier-Link + `repository_dispatch`.
3. **Stufe 2 — DSGVO-saubere Persistenz & Proof-Artefakte:** Migration auf **Restate** (`ctx.awakeable()`) auf einem deutschen VPS + automatische PR-Proof-Artefakte (Test-Logs, ArchUnit-Report, Screenshots oder `Bombadil`-LTL-Checks).
4. **Stufe 3 — Selektive Outer Loops:** Erst bei niedriger Rework-Rate nächtliche Maintenance- oder Fuzzing-Loops ergänzen — weiterhin hinter dem menschlichen PR-Review.

---

## 9. Das exakte Clarifier-Gate-Prompt & Human-LLM-Schleife

<details>
  <summary>Exaktes Prompt-Template für den Prep-Agenten vor dem Email-Clarifier-Gate</summary>

```markdown
Du arbeitest autonom auf Branch `{{BRANCH}}` an Ticket `{{TICKET_ID}}`.

Verbindliche Arbeitsregeln:
1. Lies zuerst `CLAUDE.md` und prüfe, ob Spec + Architektur (`docs/architecture/`) für eine eindeutige Umsetzung ausreichen.
2. Wenn fachliche Fakten fehlen, Anforderungen mehrdeutig sind oder eine schwer umkehrbare Architekturentscheidung offen ist:
   - RATE NICHT und baue KEINE spekulativen Workarounds.
   - Schreibe KEINE entschuldigenden TODO- oder Rechtfertigungs-Kommentare in Produktcode.
   - Erzeuge stattdessen `CLARIFIER_STATE.json` mit `status: "AWAITING_CLARIFICATION"` und maximal 5 präzisen Fragen (`kind: "fact" | "design"`).
   - Jede Frage hat genau 2 bis 4 disjunkte Optionen; nur bei `kind: "design"` darfst du `recommended_option_id` + kurze Begründung setzen — bei `kind: "fact"` NIEMALS raten.
   - Beende deinen Lauf sauber, damit das Email-Clarifier-Gate ausgelöst wird.
3. Wenn alle Fragen bereits in `CLARIFIER_STATE.json -> answers` beantwortet sind:
   - Prüfe zuerst, ob `{{BRANCH}}` sauber auf den aktuellen Stand von `main` rebast werden kann; bei Konflikten sauber abbrechen.
   - Setze exakt die gewählten Optionen um, ohne die Entscheider-Wahl still zu überstimmen.
   - Führe die vollständige Verifikations-Suite aus (`CLAUDE.md`) und erstelle erst bei grünem Ergebnis den PR.
```

</details>

**Was sich in der Human-LLM-Interaktion dadurch verändert:** Solange ein Agent implizit auf „immer einen Diff liefern" optimiert ist, kaschiert er Lücken durch Annahmen und erklärende Kommentare — und verlagert die Diagnosekosten ins PR-Review. Sobald ein deterministischer JSON-Exit (`AWAITING_CLARIFICATION`) den Abbruch als gültigen, erwünschten Zustand etabliert, bleibt der Code frei von geratenen Workarounds, und jede offene Fachfrage wird vor dem Implementierungslauf sauber im Branch dokumentiert.

---

## Weiterführende Quellen

- **Lauren Tan (`@poteto`)** — [*„All Code Is Slop (Except Mine)"*](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine) (AI Engineer Code 2026, Nov. 2026, [YouTube](https://www.youtube.com/watch?v=O_zcc6Xl12g)) und [`github.com/cursor/plugins/tree/main/pstack`](https://github.com/cursor/plugins/tree/main/pstack).
- **Claude Code Headless & Restate Awakeables:** [Anthropic Claude Code CLI Docs](https://code.claude.com/docs/en/cli-reference) (`-p`, `--allowedTools`, `--disallowedTools`, `--max-turns`, `--max-budget-usd`) · [Restate Awakeables Docs](https://docs.restate.dev/develop/ts/awakeables) (`ctx.awakeable()`, `POST /restate/awakeables/{id}/resolve`).
- **Antithesis** — [`github.com/antithesishq/bombadil`](https://github.com/antithesishq/bombadil) — Open-Source Property-based UI-Testing mit Linear Temporal Logic.
- **Inbound-E-Mail-Webhooks (2026):** [Resend Inbound](https://resend.com/docs/inbound) · [Cloudflare Email Workers](https://developers.cloudflare.com/email-routing/email-workers/) · [Postmark Inbound](https://postmarkapp.com/developer/webhooks/inbound-webhook).
- **HITL & Industrie-Referenzen:** [`humanlayer/humanlayer`](https://github.com/humanlayer/humanlayer) · [StrongDM Software Factory](https://factory.strongdm.ai).
- **Verwandte Posts in diesem Blog:** [Clarifier — Komplexe Probleme durch Klarheit überbrücken](/tech/clarifier/) · [The Thinnest Viable Harness: Warum eine minimale CLAUDE.md + arc42 jede 18-Monats-Plattform schlägt](/tech/thinnest-viable-harness-minimale-claude-md/).
