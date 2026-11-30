---
layout: post.njk
title: "Grauwolf: Warum ich ein eigenes Agenten-Framework in Rust gebaut habe"
description: "Agenten aus einer JSON-Spec, interpretiert oder als Rust-Crate kompiliert, mit WASM-Sandbox für Tools und SPIFFE-Identität im Cluster. Und was Grauwolf anders macht als kagent und Koog."
date: 2026-11-30T09:00:00+01:00
author: arek
tags:
  - AI Agents
  - Rust
  - Kubernetes
  - Security
  - Softwareentwicklung
---

*Agenten aus einer JSON-Spec, interpretiert oder als Rust-Crate kompiliert, vom
Laptop bis in einen kontrollierten Kubernetes-Cluster. Und was Grauwolf anders
macht als kagent und Koog.*

---

Im [letzten Artikel](/posts/spiffe-ki-agenten-delegation/) ging es um eine
unbequeme Frage: Wer handelt eigentlich, wenn ein KI-Agent auf Jira, Git oder
eine interne API zugreift, und für wen? Beim Schreiben ist mir klar geworden,
dass ich diese Frage in den Frameworks, die ich kannte, immer selbst
nachrüsten musste. Identität, Egress-Regeln, Tool-Isolation und Delegation
waren Aufgaben der Plattform drumherum, nicht des Frameworks.

Daraus ist [Grauwolf](https://github.com/agentsw0rk/grauwolf) entstanden.
Das Motto: **„Run with the pack. Trust no one.“** Das Ziel steht auf
[grauwolf.agentswork.de](https://grauwolf.agentswork.de/) gleich ganz oben:
KI-Agenten bauen, die man in Produktion betreiben kann. Eine JSON-Spec,
interpretiert oder nach Rust kompiliert, und mit Identität, Secrets und
Policies nach Kubernetes ausgeliefert.

---

## Ein Agent ist eine Spec, kein Programm

In Grauwolf beschreibt man einen Agenten als JSON-Dokument: Modell,
Systemprompt, Typen, Tools und einen Ablaufgraphen aus Knoten und Kanten. Ein
minimaler Agent sieht so aus:

```json
{
  "spec_version": 1,
  "name": "assistant",
  "model": { "provider": "ollama", "id": "qwen3.5:9b" },
  "system_prompt": "You are a helpful assistant. Answer briefly.",
  "strategy": { "kind": "single_run" }
}
```

Ausführen lässt er sich direkt:

```bash
OLLAMA_HOST=localhost:11434 grauwolf spec run assistant.json "What is the capital of France?"
```

Für einfache Fälle gibt es fertige Strategien wie `single_run`, `react`,
`verified` oder `chat`. Wer mehr braucht, baut einen eigenen Graphen mit
Subgraphen, parallelen Zweigen, `for_each`-Fan-out, Entscheidungsknoten,
Planern (LLM-Plan oder GOAP) und anderen Agenten als Schritte.

Die Spec wird streng geprüft. Unbekannte Felder führen zum Fehler, und jede
Fehlermeldung zeigt per JSON-Pointer auf die betroffene Stelle. Das klingt nach
einem Detail. Es ist aber genau das, was man braucht, wenn nicht nur Menschen,
sondern auch Coding-Agenten Specs schreiben. Grauwolf bringt dafür sogar einen
eigenen Builder-Agenten mit, der Specs schreibt und repariert. Jede Spec lässt
sich außerdem als Mermaid-Diagramm ausgeben.

---

## Interpretiert oder kompiliert, mit gleichem Verhalten

Der Teil, auf den ich am meisten Zeit verwendet habe: Dieselbe Spec läuft auf
zwei Wegen.

1. **Interpretiert:** `grauwolf spec run` liest die Spec zur Laufzeit. Ideal
   zum Ausprobieren und Iterieren.
2. **Generiert:** `grauwolf spec generate` erzeugt daraus ein eigenständiges,
   typgeprüftes Rust-Crate, auf Wunsch als HTTP-Service mit Dockerfile.

```bash
grauwolf spec generate assistant.json --out assistant --service --check
cargo build --release --features service --manifest-path assistant/Cargo.toml

grauwolf spec generate assistant.json --dockerfile --out assistant-image
docker build --network none -t assistant assistant-image
```

Beide Wege laufen auf derselben Graph-Engine. Äquivalenztests sorgen dafür,
dass sich ein interpretierter und ein generierter Agent gleich verhalten. Man
prototypt also schnell und liefert am Ende ein kleines, statisch gebautes
Binary aus, ohne Python-Laufzeit, ohne JVM und ohne Umbau.

Neben der Spec gibt es eine dritte Einstiegstür: einen typisierten
Rust-Builder für alle, die ihren Agenten lieber direkt im Code beschreiben.

---

## Tools laufen in einer Sandbox

Tools sind der gefährlichste Teil eines Agenten. Grauwolf behandelt sie
entsprechend:

- **Tool-Code aus Specs wird nach WASM kompiliert** und läuft in einer
  wasmtime-Sandbox, nicht im Prozess des Agenten.
- **Tool-Pakete kommen aus OCI-Registries oder Git** und werden in
  `grauwolf.lock` gepinnt. Signaturen sind Pflicht: cosign-kompatibel für OCI,
  SSH-signierte Commits oder Tags für Git.
- **Eine Tool-Policy in `grauwolf.toml`** legt fest, welche Registries und
  Git-Hosts überhaupt erlaubt sind.
- **Eingebaute Tools sind bewusst eng**: `fetch` nur für freigegebene Hosts,
  `run_command` nur opt-in, mit Programm-Allowlist und Freigabe pro Aufruf.
- **Human-in-the-Loop**: Ausgewählte Tools lassen sich hinter eine menschliche
  Freigabe stellen.

Natürlich spricht Grauwolf auch MCP, als Client über stdio, Streamable HTTP
und HTTP+SSE und als Server unter `/mcp`. Dazu kommt A2A mit Agent Card unter
`/.well-known/agent-card.json`. Ein Agent kann so andere Agenten aufrufen oder
selbst von Coding-Agenten genutzt werden.

---

## Zero Trust im Cluster

Für den Betrieb in Kubernetes gibt es `grauwolf-k8-ops`. Es setzt die Ideen
aus dem SPIFFE-Artikel konkret um:

- **Workload-Identität mit SPIFFE/SPIRE:** Agenten sprechen per mTLS
  miteinander. Wer welchen Agenten aufrufen darf, wird explizit erlaubt:
  `grauwolf-k8-ops agent allow`.
- **Secrets aus OpenBao oder Vault**, mit SPIFFE-JWT-Login statt verteilter
  Langzeit-Tokens.
- **Egress aus der Spec abgeleitet:** `grauwolf spec egress` ermittelt, welche
  Ziele ein Agent braucht. `agent deploy --egress` macht daraus eine
  NetworkPolicy. Ein Agent kann nur erreichen, was in seiner Spec steht.
- **Handeln im Auftrag von Menschen:** Anmeldung über Entra ID, daraus
  Transaction Tokens, signiert über OpenBao Transit. Der Claim
  `on_behalf_of` taucht in Events und Traces auf. Damit ist nachvollziehbar,
  für wen ein Agent gehandelt hat.
- **Budgets pro Lauf:** Schritte, Tool-Aufrufe, Tokens und Kosten lassen sich
  begrenzen.
- **Checkpoints vor jedem Knoten:** Ein abgebrochener Lauf lässt sich mit
  `grauwolf spec resume` fortsetzen. Dazu kommen Retries,
  Fallback-Modelle und ein Response-Cache.

Beobachtbarkeit kommt über OpenTelemetry nach den GenAI-Konventionen. Ruft
ein Agent einen anderen über A2A oder MCP auf, bleibt alles in einem Trace.

Der Weg in den Cluster ist kurz. `grauwolf-k8-ops doctor` prüft die
Umgebung, danach wird der Agent aus einer Harness-Datei ausgerollt:

```bash
grauwolf-k8-ops agent deploy --harness harnesses/assistant.harness.json
```

Images lassen sich im Cluster bauen, Updates laufen als Rolling Update.

Voraussetzungen sind entsprechend: Kubernetes 1.25+ mit einem CNI, das
NetworkPolicies durchsetzt, SPIRE und OpenBao. Das ist kein Setup für fünf
Minuten. Es ist das Setup, das ich in einer Umgebung mit echten Daten haben
möchte.

---

## Grauwolf, kagent und Koog im Vergleich

Grauwolf ist nicht im luftleeren Raum entstanden. Zwei Projekte, die ich mir
genau angesehen habe, sind [kagent](https://github.com/kagent-dev/kagent) und
[Koog](https://github.com/JetBrains/koog). Beide sind gut, sie lösen aber ein
anderes Problem.

**kagent** ist ein Kubernetes-natives Framework und ein Projekt der Cloud
Native Computing Foundation. Agenten, Modellkonfigurationen und MCP-Server sind
Custom Resources (`Agent`, `ModelConfig`, `RemoteMCPServer`), die man per
YAML und GitOps verwaltet. Ein Controller verwaltet Sessions in PostgreSQL,
dazu kommen UI, CLI und fertige MCP-Tools für Kubernetes, Istio, Helm, Argo
und Prometheus.

**Koog** ist das Agenten-Framework von JetBrains für Kotlin und Java. Agenten
werden im Code beschrieben, laufen auf JVM, JS, WasmJS und iOS und lassen sich
in Spring Boot und Ktor einbetten. Es bringt Graph-Workflows, Persistenz,
History-Kompression und Observability mit Langfuse und W&B Weave mit.

| | Grauwolf | kagent | Koog |
| --- | --- | --- | --- |
| Sprache | Rust | Go und Python | Kotlin und Java |
| Agentendefinition | JSON-Spec oder Rust-Builder | Kubernetes-CRDs in YAML | Kotlin- oder Java-Code |
| Ausführung | Interpretiert oder als Rust-Crate generiert | Controller und Agent-Runtimes im Cluster | In der eigenen JVM- oder Multiplatform-Anwendung |
| Laufumgebung | Laptop, Container, Kubernetes | Kubernetes | Überall, wo die Anwendung läuft |
| Tool-Isolation | WASM-Sandbox, signierte Tool-Pakete | Über MCP-Server | Tools im Prozess der Anwendung |
| Identität und Egress | SPIFFE/SPIRE, OpenBao, NetworkPolicy aus der Spec | Mittel der Kubernetes-Plattform | Aufgabe der Host-Anwendung |
| Web-UI | grauwolf studio: visueller Spec-Editor (Enterprise) | Agenten verwalten und chatten | Nicht im README beschrieben |
| Handeln für Menschen | Transaction Tokens, `on_behalf_of` in Traces | Nicht im README beschrieben | Nicht im README beschrieben |

Daraus ergeben sich für mich sechs Vorteile von Grauwolf.

### 1. Eine Spec, zwei Ausführungswege

kagent ist deklarativ, braucht aber den Cluster. Koog läuft überall, ist aber
Code. Grauwolf verbindet beides: Die Spec ist deklarativ und versionierbar,
läuft lokal ohne Cluster und wird für den Betrieb zu einem schlanken Binary.
Der Agent, den ich auf dem Laptop teste, ist derselbe, der im Cluster läuft.

### 2. Sicherheit ist Teil des Frameworks

Bei kagent und Koog liegen Workload-Identität, Egress-Kontrolle und
Tool-Isolation bei der Plattform oder der Anwendung. Das ist eine legitime
Designentscheidung. Grauwolf geht den umgekehrten Weg: SPIFFE-Identität,
signierte Tools, WASM-Sandbox, abgeleitete NetworkPolicies und Delegation sind
eingebaut. Man muss sie nicht erst zusammenstecken.

### 3. Kleiner Laufzeit-Fußabdruck

Ein generierter Grauwolf-Agent ist ein einzelnes Rust-Binary. Es gibt keine
Python-Laufzeit wie bei den Python-Runtimes von kagent und keine JVM wie bei
Koog. Das bedeutet schnellen Start und eine kleine Angriffsfläche im
Container. Wie klein der Fußabdruck konkret ist, zeigt Punkt 6.

### 4. Gebaut für die Arbeit mit Coding-Agenten

Die strenge Spec mit generiertem JSON-Schema, präzise Fehlermeldungen, ein
MCP-Endpunkt und eine `AGENTS.md` pro Crate machen Grauwolf zu einem
Framework, das Coding-Agenten gut bedienen können. Ein Architektur-Test
(`cargo xtask check-arch`) und über hundert ADRs halten die Struktur stabil,
auch wenn viel Code von Agenten mitgeschrieben wird.

### 5. grauwolf studio: Agenten im Browser bauen

kagent hat eine Web-UI, um Agenten zu verwalten und mit ihnen zu chatten.
Grauwolf geht mit **grauwolf studio** einen Schritt weiter: Studio ist ein
visueller Editor für die Spec selbst. Den Ablaufgraphen baut man auf einem
Canvas, ein Assistent hilft beim Entwerfen und Reparieren, und über einen
eigenen MCP-Endpunkt können auch Coding-Agenten direkt in Studio arbeiten.

Das Ergebnis ist keine UI-eigene Konfiguration, sondern dieselbe JSON-Spec, die
auch auf der Kommandozeile läuft. Was im Browser entsteht, lässt sich
versionieren, reviewen, lokal testen und als Rust-Binary ausliefern. Studio
läuft auf Wunsch im Cluster und rollt Harnesses dort direkt aus.

Studio ist die Enterprise-Komponente von Grauwolf und nicht Teil der
Open-Source-Distribution. Der Kern mit Spec, Interpreter, Generator, CLI und
`grauwolf-k8-ops` bleibt Apache-2.0.

### 6. Rund 3 MB Laufzeit pro Agent

Ein generierter Grauwolf-Agent braucht zur Laufzeit rund **3 MB pro Agent**.
Zum Vergleich: Eine Python-Runtime oder eine JVM belegt schon vor der ersten
Zeile Agentenlogik ein Vielfaches davon.

Das verändert, wie man mit Agenten plant. Statt eines großen Agenten, der
alles darf, werden viele kleine, eng zugeschnittene Agenten bezahlbar: jeder
mit eigener SPIFFE-Identität, eigenen Egress-Regeln und eigenen Tools. Der
Speicher des Nodes geht an die Arbeit der Agenten statt an ihre Laufzeit, und
auch Edge-Geräte oder kleine Cluster kommen in Frage. Weniger Laufzeit bedeutet außerdem weniger
Abhängigkeiten im Container und damit eine kleinere Angriffsfläche.

### Wo die anderen vorne liegen

Fairerweise: kagent ist reifer, hat eine große Community und fertige
Ops-Tools für das Cloud-Native-Ökosystem. Wer Agenten vor allem für den
Kubernetes-Betrieb will und GitOps lebt, ist dort gut aufgehoben. Koog ist die
naheliegende Wahl, wenn das Team auf der JVM zu Hause ist oder Agenten direkt
in eine Spring- oder Android-Anwendung einbetten möchte.

Grauwolf passt, wenn Agenten mit sensiblen Daten arbeiten, im eigenen
Cluster laufen sollen und Identität, Egress und Delegation nicht als
Nachgedanke behandelt werden dürfen. Und wenn viele kleine Agenten statt
weniger großer das Ziel sind.

### Was als Nächstes kommt

Grauwolf ist noch vor dem ersten Release, die Roadmap ist entsprechend voll.
Als Nächstes stehen an:

- **grauwolf studio** mit dem neuen Frontend als nächster großer Schritt
- **GitHub-Workspaces**, damit Agenten direkt in Repositories arbeiten können
- **SPIFFE-Federation**, damit Agenten über Trust-Domain-Grenzen hinweg
  sicher zusammenarbeiten
- **Netzwerkzugriff für WASM-Tools**, kontrolliert über dieselben
  Egress-Regeln wie der Agent selbst
- **Eigene WASM-Knoten** im Ablaufgraphen und ein neues Tool-ABI auf Basis
  von WIT und Capabilities
- **CEL-Ausdrücke** für Kanten im Graphen
- **Weitere Anbindungen** wie ein ACP-Adapter, Redis als Store und Langfuse
  für die Beobachtbarkeit

### Ich suche Verstärkung

Grauwolf ist bisher vor allem mein Projekt. Damit daraus ein Rudel wird,
suche ich Verstärkung. Besonders freue ich mich über Menschen, die Lust haben
auf:

- **Rust**, von der Graph-Engine über den Code-Generator bis zu den Adaptern
- **Kubernetes und Security**, also SPIFFE/SPIRE, OpenBao und NetworkPolicies
- **WASM**, Tool-Sandbox und das neue Tool-ABI
- **Frontend** für grauwolf studio
- **Praxis**: echte Agenten bauen, Specs ausprobieren, Feedback und Doku

Gute ADRs, Architektur-Tests und eine `AGENTS.md` pro Crate machen den
Einstieg leichter, auch mit dem eigenen Coding-Agenten an der Seite. Wer
mitmachen möchte, meldet sich am besten über ein
[Issue im Repository](https://github.com/agentsw0rk/grauwolf/issues) oder
direkt bei mir.

---

## Modelle: frei wählbar

Grauwolf ist nicht an einen Anbieter gebunden. Unterstützt werden Ollama,
OpenAI und kompatible Endpunkte, Anthropic (mit Prompt Caching), Google Gemini
und Amazon Bedrock, dazu OpenRouter, DeepSeek, Mistral, Groq und weitere über
das OpenAI-Format. Eine Spec kann Anbieter pro Subgraph mischen und
Fallback-Modelle angeben. So läuft die Vorklassifikation lokal auf Ollama und
nur der schwierige Schritt auf einem großen Modell. Für RAG und Gedächtnis
nutzt Grauwolf PostgreSQL mit pgvector.

---

## Schnelle Entscheidungen mit Jev und RKEV

Viele Schritte in einem Agenten sind gar keine Textaufgabe, sondern eine
Entscheidung. Gehört das Ticket zu Billing oder Technik? Ist die Anfrage
dringend? Braucht der nächste Schritt das teure Modell? Im
[Artikel über Jev](/posts/jev-system-one-modell/) habe ich beschrieben, warum
dafür ein System-One-Modell besser passt als ein Sprachmodell: typisierte
Antworten mit kalibrierter Wahrscheinlichkeit statt eines Strings, den man erst
parsen muss.

In Grauwolf ist das ein eigener Knotentyp. Ein `decide`-Knoten stellt eine
typisierte Frage zu einem Wert, und `on_decision`-Kanten verzweigen auf die
Antwort. Es gibt dieselben drei Arten wie bei Jev:

- **Auswahl** aus mehreren Optionen
- **Ja oder Nein** mit einer Schwelle für die Wahrscheinlichkeit
- **Bewertung** auf einer geordneten Skala

Beantworten kann die Frage das Modell des Agenten oder Jev selbst. Jev wird
über RKEV bereitgestellt, den Dienst, an den Grauwolf die Entscheidung
weitergibt. In der Spec nennt die Entscheidung dafür den Decider
`system_one`, die Verbindung kommt aus `RKEV_BASE_URL` und `RKEV_API_KEY`.

Das bringt drei Dinge:

- **Kein Parser-Code:** Der Antwortraum steht in der Spec. Ungültige Werte
  kann es nicht geben, also auch keine Retries wegen kaputtem JSON.
- **Schneller und günstiger:** Routing-Entscheidungen brauchen keinen Aufruf
  eines großen Modells mehr. Das große Modell bleibt für die Schritte, die
  wirklich Sprache brauchen.
- **Nachvollziehbar:** Die Entscheidung ist ein typisierter Wert im Graphen
  und taucht wie jeder andere Schritt in Events und Traces auf.

Auch hier gilt das Zero-Trust-Prinzip: RKEV steht wie
Modell-Hosts und MCP-Server in der Egress-Liste, die `grauwolf spec egress`
aus der Spec ableitet.

---

## Wie es weitergeht

Grauwolf steht unter der Apache-2.0-Lizenz und ist aktuell in Version 0.1.4,
also vor dem ersten Release. APIs können sich noch ändern, das Spec-Format ist
aber versioniert (`spec_version: 1`). Interesse an grauwolf studio lässt
sich über die Website melden.

Zum Ausprobieren gibt es ein öffentliches Container-Image ohne Login oder die
CLI für Rust 1.85 oder neuer:

```bash
docker pull ghcr.io/agentsw0rk/grauwolf:0.1.4
cargo install --git https://github.com/agentsw0rk/grauwolf grauwolf-cli
```

Mehr Informationen gibt es auf
[grauwolf.agentswork.de](https://grauwolf.agentswork.de/) und im
[Repository](https://github.com/agentsw0rk/grauwolf), inklusive deutschem
Handbuch. Feedback, Issues und Pull Requests sind willkommen.

Run with the pack. Trust no one.
