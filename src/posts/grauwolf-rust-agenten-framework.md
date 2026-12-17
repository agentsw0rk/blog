---
layout: post.njk
title: "ahornblatt: Warum ich ein eigenes Agenten-Framework in Rust gebaut habe"
description: "Agenten aus einer JSON-Spec, interpretiert oder als Rust-Crate kompiliert, mit WASM-Sandbox für Tools und SPIFFE-Identität im Cluster. Und was ahornblatt anders macht als kagent und Koog."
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
Laptop bis in einen kontrollierten Kubernetes-Cluster. Und was ahornblatt anders
macht als kagent und Koog.*

> **Hinweis:** Das Projekt hieß bei Erscheinen dieses Artikels noch Grauwolf
> und heißt inzwischen ahornblatt. Namen, Befehle und Links sind angepasst.

Im [letzten Artikel](/posts/spiffe-ki-agenten-delegation/) ging es um die
Frage, wer eigentlich handelt, wenn ein KI-Agent auf Jira, Git oder eine
interne API zugreift, und in wessen Auftrag. Beim Schreiben ist mir
aufgefallen, dass ich die Antwort darauf in jedem Framework, das ich kannte,
selbst nachbauen musste. Identität, Egress-Regeln, Tool-Isolation und
Delegation lagen immer in der Plattform drumherum.

<!-- TODO Arek: Hier eine konkrete Situation einbauen. Welcher Agent, welches
Framework, wo genau hast du was nachrüsten müssen, und wann war der Punkt,
an dem du gesagt hast „ich baue das selbst“? 3–5 Sätze reichen. -->

So ist [ahornblatt](https://github.com/agentsw0rk/ahornblatt) entstanden, ein
Agenten-Framework in Rust. Es ist noch jung (Version 0.2.0, vor dem ersten
Release), aber weit genug, dass ich zeigen möchte, wie es funktioniert und wo
es sich von kagent und Koog unterscheidet.

## Ein Agent als JSON-Spec

In ahornblatt beschreibt man einen Agenten als JSON-Dokument mit Modell,
Systemprompt, Typen, Tools und einem Ablaufgraphen. Ein minimaler Agent:

```json
{
  "spec_version": 1,
  "name": "assistant",
  "model": { "provider": "ollama", "id": "qwen3.5:9b" },
  "system_prompt": "You are a helpful assistant. Answer briefly.",
  "strategy": { "kind": "single_run" }
}
```

```bash
OLLAMA_HOST=localhost:11434 ahornblatt spec run assistant.json "What is the capital of France?"
```

Für einfache Fälle reichen fertige Strategien wie `single_run`, `react`,
`verified` oder `chat`. Komplexere Agenten bekommen einen eigenen Graphen
mit Subgraphen, parallelen Zweigen, `for_each`, Planern und anderen Agenten
als Schritten.

Die Spec wird streng geprüft. Ein unbekanntes Feld ist ein Fehler, und die
Meldung zeigt per JSON-Pointer auf die Stelle. Das war mir wichtig, weil
inzwischen ein guter Teil meiner Specs von Coding-Agenten geschrieben wird,
und die korrigieren sich deutlich zuverlässiger, wenn der Fehler präzise ist.
ahornblatt bringt dafür auch einen eigenen Builder-Agenten mit, der Specs
schreibt und repariert.

<!-- TODO Arek: Gibt es ein Beispiel, wo eine lockere Validierung dich
(oder einen Coding-Agenten) mal in die Irre geführt hat? Das würde den
Absatz tragen. -->

## Dieselbe Spec, interpretiert oder kompiliert

`ahornblatt spec run` liest die Spec zur Laufzeit, gut zum Ausprobieren.
`ahornblatt spec generate` erzeugt aus derselben Spec ein eigenständiges,
typgeprüftes Rust-Crate, auf Wunsch als HTTP-Service mit Dockerfile:

```bash
ahornblatt spec generate assistant.json --out assistant --service --check
cargo build --release --features service --manifest-path assistant/Cargo.toml
```

Beide Wege laufen auf derselben Graph-Engine, und Äquivalenztests prüfen,
dass sich interpretierter und generierter Agent gleich verhalten. Auf diesen
Teil habe ich die meiste Zeit verwendet.

<!-- TODO Arek: Warum war das so aufwendig? Was ist beim Generieren
auseinandergelaufen, und wie haben die Äquivalenztests das gefunden?
Das ist vermutlich die interessanteste Stelle im ganzen Artikel. -->

Am Ende steht ein einzelnes, statisch gebautes Binary ohne Python-Laufzeit
und ohne JVM. Wer Agenten lieber direkt in Rust schreibt, kann statt der Spec
auch einen typisierten Builder verwenden.

## Was ein Tool darf

Tools sind der Teil eines Agenten, der tatsächlich etwas in der Welt
verändert, und deshalb der gefährlichste. Tool-Code aus Specs wird nach WASM
kompiliert und läuft in einer wasmtime-Sandbox statt im Prozess des Agenten.
Tool-Pakete kommen aus OCI-Registries oder Git, werden in `ahornblatt.lock`
gepinnt und müssen signiert sein. Welche Registries und Git-Hosts überhaupt
in Frage kommen, steht in `ahornblatt.toml`.

Die eingebauten Tools sind absichtlich knapp gehalten. `fetch` erreicht nur
freigegebene Hosts, `run_command` muss man explizit einschalten und bekommt
eine Programm-Allowlist. Einzelne Tools lassen sich zusätzlich hinter eine
menschliche Freigabe stellen.

Nach außen spricht ahornblatt MCP, als Client und als Server, und A2A. Ein
Agent kann also andere Agenten aufrufen oder selbst von einem Coding-Agenten
benutzt werden.

## Im Cluster

Für Kubernetes gibt es `ahornblatt-k8-ops`, und hier landen die Ideen aus dem
SPIFFE-Artikel in der Praxis. Agenten bekommen eine Workload-Identität über
SPIRE und sprechen per mTLS miteinander. Wer wen aufrufen darf, wird
ausdrücklich freigegeben (`ahornblatt-k8-ops agent allow`). Secrets kommen aus
OpenBao oder Vault, angemeldet wird sich mit einem SPIFFE-JWT statt mit
langlebigen Tokens.

Den Egress leitet ahornblatt aus der Spec ab. `ahornblatt spec egress` ermittelt
die Ziele, die ein Agent braucht, und `agent deploy --egress` macht daraus
eine NetworkPolicy. Was nicht in der Spec steht, ist aus dem Pod heraus nicht
erreichbar.

Handelt ein Agent im Auftrag eines Menschen, meldet sich dieser über Entra ID
an. Daraus entstehen Transaction Tokens, die über OpenBao Transit signiert
werden, und der Claim `on_behalf_of` erscheint in Events und Traces. Im
Nachhinein lässt sich so sagen, für wen ein Agent was getan hat.

Dazu kommen die Dinge, die man im Betrieb irgendwann braucht: Budgets für
Schritte, Tool-Aufrufe, Tokens und Kosten, Checkpoints vor jedem Knoten (ein
abgebrochener Lauf geht mit `ahornblatt spec resume` weiter), Retries,
Fallback-Modelle und Traces über OpenTelemetry, auch über A2A- und
MCP-Aufrufe hinweg.

```bash
ahornblatt-k8-ops doctor
ahornblatt-k8-ops agent deploy --harness harnesses/assistant.harness.json
```

Die Voraussetzungen sind entsprechend hoch: Kubernetes 1.25+ mit einem CNI,
das NetworkPolicies durchsetzt, dazu SPIRE und OpenBao. In fünf Minuten steht
das nicht. In einer Umgebung mit echten Daten möchte ich aber genau dieses
Setup haben.

## Modelle und schnelle Entscheidungen

ahornblatt ist an keinen Anbieter gebunden. Ollama, OpenAI-kompatible
Endpunkte, Anthropic, Gemini und Bedrock werden unterstützt, und eine Spec
kann Anbieter pro Subgraph mischen. Die Vorklassifikation läuft dann lokal
auf Ollama, und nur der schwierige Schritt geht an ein großes Modell. Für RAG
und Gedächtnis nutzt ahornblatt PostgreSQL mit pgvector.

Viele Schritte in einem Agenten sind eigentlich Entscheidungen. Gehört das
Ticket zu Billing oder Technik? Ist die Anfrage dringend? Im
[Artikel über Jev](/posts/jev-system-one-modell/) habe ich beschrieben, warum
dafür ein System-One-Modell mit typisierten, kalibrierten Antworten besser
passt als ein Sprachmodell, dessen Text man erst parsen muss.

In ahornblatt gibt es dafür den `decide`-Knoten. Er stellt eine typisierte
Frage (Auswahl, Ja/Nein mit Schwelle oder Bewertung auf einer Skala), und
`on_decision`-Kanten verzweigen auf die Antwort. Beantworten kann sie das
Modell des Agenten oder Jev, das über den Dienst RKEV bereitgestellt wird
(Decider `system_one`, konfiguriert über `RKEV_BASE_URL` und
`RKEV_API_KEY`). Weil der Antwortraum in der Spec steht, gibt es keinen
Parser-Code und keine Retries wegen kaputtem JSON, und das große Modell wird
für Routing gar nicht erst gefragt. RKEV landet wie jeder andere Host in der
abgeleiteten Egress-Liste.

## kagent, Koog und ahornblatt

Zwei Projekte habe ich mir vorher genau angesehen.
[kagent](https://github.com/kagent-dev/kagent) ist ein CNCF-Projekt, in dem
Agenten, Modellkonfigurationen und MCP-Server Kubernetes-Ressourcen sind, die
man per YAML und GitOps verwaltet. Mit UI, CLI und fertigen Tools für
Kubernetes, Istio, Helm, Argo und Prometheus.
[Koog](https://github.com/JetBrains/koog) ist das Framework von JetBrains für
Kotlin und Java. Agenten werden im Code beschrieben und in die eigene
Anwendung eingebettet, etwa in Spring Boot oder Ktor, auf JVM, JS, WasmJS und
iOS.

| | ahornblatt | kagent | Koog |
| --- | --- | --- | --- |
| Sprache | Rust | Go und Python | Kotlin und Java |
| Agentendefinition | JSON-Spec oder Rust-Builder | Kubernetes-CRDs | Kotlin- oder Java-Code |
| Läuft auf | Laptop, Container, Kubernetes | Kubernetes | überall, wo die Anwendung läuft |
| Tool-Isolation | WASM-Sandbox, signierte Pakete | über MCP-Server | im Prozess der Anwendung |
| Identität und Egress | SPIFFE/SPIRE, OpenBao, NetworkPolicy aus der Spec | Sache der Plattform | Sache der Anwendung |

Die Tabelle beruht auf der Dokumentation der Projekte, nicht auf längerem
eigenen Betrieb von kagent oder Koog.

Der größte Unterschied liegt darin, wo Sicherheit wohnt. Bei kagent und Koog
kümmern sich Plattform oder Anwendung um Identität, Egress und Tool-Isolation.
Das ist eine nachvollziehbare Entscheidung, sie hält das Framework schlank.
ahornblatt baut diese Dinge ein, weil ich sie sonst in jedem Projekt neu
zusammenstecke.

Der zweite Unterschied ist die Spec. kagent ist deklarativ, braucht aber
einen Cluster. Koog läuft überall, ist aber Code. Eine ahornblatt-Spec läuft
lokal ohne Cluster, lässt sich versionieren und reviewen, und der Agent, den
ich auf dem Laptop teste, ist derselbe, der später im Cluster läuft.

Der dritte ist die Größe. Ein generierter Agent ist ein einzelnes Binary und
braucht zur Laufzeit rund 3 MB.

<!-- TODO Arek: Wie gemessen (RSS im Leerlauf? Image-Größe?), mit welchem
Agenten, und was zeigt derselbe Agent in einer Python- oder JVM-Runtime?
Ohne Messung lieber die Zahl weglassen. -->

Damit werden viele kleine Agenten bezahlbar, jeder mit eigener Identität,
eigenen Egress-Regeln und nur den Tools, die er wirklich braucht. Ein großer
Agent, der alles darf, ist dann nicht mehr die billigste Option.

Wo die anderen vorne liegen, ist ebenso klar. kagent ist reifer, hat eine
große Community und bringt fertige Ops-Tools für das Cloud-Native-Umfeld mit.
Wer GitOps lebt und Agenten vor allem für den Kubernetes-Betrieb will, ist
dort gut aufgehoben. Koog ist die naheliegende Wahl für Teams auf der JVM oder
für Agenten, die in einer bestehenden Spring- oder Android-Anwendung leben
sollen. ahornblatt lohnt sich, wenn Agenten mit sensiblen Daten im eigenen
Cluster arbeiten und Identität und Delegation von Anfang an stimmen müssen.

## ahornblatt studio

Neben dem Open-Source-Kern (Apache-2.0) entsteht **ahornblatt studio**, ein
visueller Editor für die Spec. Man baut den Ablaufgraphen auf einem Canvas,
ein Assistent hilft beim Entwerfen, und über einen MCP-Endpunkt können auch
Coding-Agenten in Studio arbeiten. Was dort entsteht, ist dieselbe JSON-Spec
wie auf der Kommandozeile. Studio ist die Enterprise-Komponente und nicht Teil
der Open-Source-Distribution. Interesse lässt sich über die
[Website](https://ahornblatt.agentswork.de/) melden. Inzwischen gibt es dazu einen
[eigenen Artikel](/posts/ahornblatt-studio/).

## Stand, Pläne und Mitmachen

ahornblatt ist in Version 0.2.0. APIs können sich noch ändern, das Spec-Format
ist aber versioniert. Als Nächstes stehen das neue Studio-Frontend an,
GitHub-Workspaces für Agenten, SPIFFE-Federation über Trust-Domain-Grenzen,
kontrollierter Netzwerkzugriff für WASM-Tools, ein neues Tool-ABI auf Basis
von WIT, CEL-Ausdrücke für Kanten sowie Anbindungen an ACP, Redis und
Langfuse.

Bisher ist ahornblatt vor allem mein Projekt, und ich suche Leute, die
mitmachen wollen, bei der Graph-Engine und dem Generator in Rust, bei SPIFFE,
OpenBao und NetworkPolicies, bei der WASM-Sandbox, beim Studio-Frontend oder
einfach beim Bauen echter Agenten mit ehrlichem Feedback. Über hundert ADRs,
ein Architektur-Test (`cargo xtask check-arch`) und eine `AGENTS.md` pro
Crate erleichtern den Einstieg, auch mit dem eigenen Coding-Agenten. Am
einfachsten über ein
[Issue im Repository](https://github.com/agentsw0rk/ahornblatt/issues) oder
direkt bei mir.

Ausprobieren geht mit dem öffentlichen Container-Image oder der CLI
(Rust 1.85+):

```bash
docker pull ghcr.io/agentsw0rk/ahornblatt:0.2.0
cargo install --git https://github.com/agentsw0rk/ahornblatt ahornblatt-cli
```

Mehr steht auf [ahornblatt.agentswork.de](https://ahornblatt.agentswork.de/) und
im [Repository](https://github.com/agentsw0rk/ahornblatt), inklusive deutschem
Handbuch.
