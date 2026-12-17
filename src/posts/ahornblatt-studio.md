---
layout: post.njk
title: "ahornblatt studio: Agenten zeichnen, starten und betreiben"
description: "Ein visueller Editor, der direkt die JSON-Spec eines Agenten schreibt, mit Run-Panel, eingebautem Assistenten, MCP-Zugang für Coding-Agenten und einem geführten Weg bis in den Kubernetes-Cluster."
date: 2026-12-17T09:00:00+01:00
author: arek
tags:
  - AI Agents
  - Rust
  - Kubernetes
  - Softwareentwicklung
---

*Ein visueller Editor, der direkt die JSON-Spec eines Agenten schreibt. Mit
Run-Panel, eingebautem Assistenten und einem geführten Weg bis in den
Kubernetes-Cluster.*

Ein Agent ist bei mir eine JSON-Datei. Sie legt fest, welches Modell läuft,
welche Werkzeuge der Agent benutzen darf, wie viele Schritte, Token und
Sekunden er verbrauchen darf und was er im Netz erreicht. Das Projekt heißt
ahornblatt und ist in Rust geschrieben. Bis vor Kurzem hieß es Grauwolf, und
unter diesem Namen habe ich es im
[letzten Artikel](/posts/grauwolf-rust-agenten-framework/) vorgestellt.

Die Datei lässt sich von Hand schreiben, und das habe ich lange so gemacht.
Bei einem kleinen Agenten geht das gut. Sobald aber ein Graph mit mehreren
Knoten, Werkzeugpaketen und Unteragenten entsteht, sieht man in der JSON-Datei
nicht mehr, wie die Teile zusammenhängen. Und zum Ausprobieren musste ich
jedes Mal in die Kommandozeile wechseln. Ich wollte sehen, was ich baue, und
es im selben Fenster starten. Dafür gibt es jetzt ahornblatt studio.

Dieser Artikel stellt das Studio vor. Er ist der erste einer Reihe, in der
ich einzelne Teile davon genauer ansehe.

## Was das Studio ist

Das Studio ist ein visueller Editor für Specs. Über die Menüs *Agent*,
*Tools*, *Resources* und *Harness* legst du Knoten auf eine Fläche und
verbindest sie mit Kanten. Das Studio schreibt dabei die Spec-Datei selbst.
Es gibt kein Zwischenformat und keine Übersetzung. Was auf der Fläche steht,
ist der Inhalt der JSON-Datei, und genau diese Datei führt `ahornblatt spec
run` auf der Kommandozeile aus.

Die Knoten kommen aus dem Knotenkatalog der Laufzeit. Jeder Knoten auf der
Fläche ist also genau ein Baustein, den es auch in der Spec gibt. Ein Fehler
wird an dem Knoten angezeigt, an dem er steckt, und nicht erst beim Start.

<figure class="illustration">
  <img src="/assets/img/ahornblatt-studio/arbeitsflaeche.webp" alt="Die Oberfläche von ahornblatt studio: links der Datei-Explorer des Workspaces, in der Mitte ein Harness-Rahmen mit einem Agenten-Knoten und einem angeschlossenen Tool-Paket, rechts das Assistenten-Panel, unten das Run-Panel mit dem Budget von 100 Schritten, 200000 Token und 300 Sekunden." loading="lazy">
  <figcaption>Ein Workspace im Studio: der Harness als Rahmen um den Agenten, rechts der Assistent, unten das Run-Panel mit dem Budget aus der Spec.</figcaption>
</figure>

Das Studio ist ein einzelnes Programm, `ahornblatt-studio`. Es liefert den
Editor im Browser aus und läuft auf deinem Rechner. Du legst Workspaces an,
jeder ein eigener Ordner mit Specs, den Dateien, auf die sie verweisen, einer
Werkzeug-Policy und einer Lockdatei. Ein Workspace sieht die Dateien eines
anderen nicht.

Das Studio gehört zur Enterprise-Ausgabe. Der Kern von ahornblatt ist Open
Source unter Apache 2.0, der Code des Studios liegt nicht im öffentlichen
Repository.

## Ausprobieren, ohne den Editor zu verlassen

Eine Spec lässt sich im Studio direkt starten. Unten läuft ein Run-Panel mit
dem Text des Modells, so wie er ankommt. Werkzeugaufrufe sind eingeklappt und
lassen sich öffnen. Ruft der Agent ein Werkzeug auf, für das eine Freigabe
verlangt ist, erscheint ein Knopf, und der Lauf wartet, bis du entschieden
hast. Zu jedem Lauf gehören die Ereignisse und der Verbrauch.

API-Schlüssel und Modelllisten pflegst du im Studio. Wie viele Schritte,
Token und Sekunden ein Lauf höchstens bekommt, steht in der Spec und wird im
Panel angezeigt.

## Der Assistent

Neben der Fläche sitzt ein Assistent. Er baut Specs, Werkzeugdateien und
Harnesses mit einem Sprachmodell, über dieselben Werkzeuge, die auch ich in
der Oberfläche benutze. Man sieht die Änderungen live auf der Fläche, jede
lässt sich rückgängig machen, und Speichern oder das Schreiben von Harnesses
passiert erst nach deiner Freigabe. Welches Modell er nutzt, wählst du im
Panel. Das Studio sagt dort auch offen, dass der Inhalt des Workspaces, den
der Assistent liest, an den Modellanbieter geht.

Der Assistent ist selbst ein ahornblatt-Agent, den das Studio über A2A
anspricht. Das Studio hält die Werkzeuge und die Freigaben.

Zuletzt habe ich ihn gefragt, warum ein Testlauf meines Agenten
fehlgeschlagen war. Statt nur die Fehlermeldung umzuformulieren, hat er die
Delegation geprüft, um die es im
[Artikel über SPIFFE](/posts/spiffe-ki-agenten-delegation/) ging: Der
Aufrufer war die Identität des Studios, das Token für meine Person war
vorhanden und gültig und lief in etwa 15 Minuten ab, und das Feld für den
Zweck des Auftrags war leer. Sein Fazit: Der Agent handelt in meinem Namen.
Genau diese Frage, wer eigentlich handelt, wollte ich im Studio beantwortet
sehen, ohne Logs zu lesen.

Dazu kommt ein zweiter Weg. Ein Coding-Agent wie Claude Code kann sich über
MCP mit dem Studio verbinden und dieselben Specs bearbeiten, während du auf
der Fläche zuschaust.

## Von der Spec zum laufenden Agenten

Eine Spec auf dem eigenen Rechner ist der Anfang. Das Studio führt dich
weiter bis in einen Kubernetes-Cluster. Eine geführte Einrichtung fragt nach
Kubeconfig, Git-Repository, Registry, Builder-Image und OpenBao-Token, prüft
den Cluster und bereitet die Agenten vor. Aus einer Spec entsteht ein
Harness: eine Datei, die beschreibt, wie der Agent läuft. Sie nennt Replikas,
Speicher, Zeitpläne und die Gegenstellen, die ihn aufrufen dürfen. Das Studio
erzeugt daraus das Projekt, baut das Image, schiebt es in die Registry und
deployt es.

<figure class="illustration">
  <img src="/assets/img/ahornblatt-studio/kubernetes.webp" alt="Der Kubernetes-Reiter des Studios: links die Liste der Agenten im Cluster, rechts die drei abgeschlossenen Schritte Generate project, Build and push und Deploy mit Status ready 1/1, darunter die Reiter Overview, Callers, Test call, Logs und Activity." loading="lazy">
  <figcaption>Projekt erzeugen, Image bauen, deployen: der Weg in den Cluster in drei Schritten, danach Testaufruf, Logs und Aktivität am selben Ort.</figcaption>
</figure>

Danach steht ein Testaufruf gegen den laufenden Agenten bereit. Ist für einen
Agenten eine Freigabe konfiguriert, wartet der Lauf im Cluster auf deine
Entscheidung. Im Studio sind das zwei Knöpfe, Freigeben und Ablehnen, mit
einem Feld für die Begründung.

Das Studio kann auch selbst als Pod im Cluster laufen.
`ahornblatt-k8-ops studio deploy` installiert es. Erreichbar sein sollte es
dann nur über einen Port-Forward oder einen Tunnel mit eigener Anmeldung,
nie über einen offenen Port.

## Worker

Dazu kommt der Agententyp Worker. Ein normaler Agent trägt sein Verhalten in
der Spec. Bei einem Worker kommt die Spec erst mit der Aufgabe an. Jede
Aufgabe läuft in einer frischen Sitzung ohne Gedächtnis. Was ein Worker
höchstens darf, legt eine Hülle fest, die der Betreiber schreibt: erlaubte
Modelle, Werkzeuge, Hosts und Grenzen. Eine Aufgabe darf diese Hülle nur
enger machen. Das Studio prüft die Spec vor dem Senden gegen die Hülle und
zeigt jeden Verstoß an der Stelle, an der er steht. Dazu gibt es einen
eigenen Artikel.

## Warum es so gebaut ist

Das Studio ist aus einem früheren Projekt von mir entstanden, einem
visuellen Editor für Agenten-Graphen mit einem Kotlin-Backend. Als ahornblatt
Laufzeit, Codegenerierung, Deployment, Identität und Werkzeugkatalog selbst
in Rust hatte, wäre ein Kotlin-Backend, das nur in ahornblatt übersetzt, ein
zweites Modell auf einem zweiten Stack gewesen. Jede Änderung am Spec-Format
hätte ich zweimal nachziehen müssen. Ich habe das Frontend behalten und das
Backend in Rust neu geschrieben. Es legt eine versionierte API unter
`/api/v1` offen, und aus ihrer OpenAPI-Beschreibung wird der
TypeScript-Client des Frontends erzeugt.

## Was als Nächstes kommt

Dieser Artikel zeigt nur die Oberfläche. In den nächsten Texten nehme ich
einzelne Teile auseinander:

- wie der Assistent Specs mit dir im Gespräch erarbeitet
- wie ein Agent vom Studio in den Cluster kommt und wie er dort Identität und
  Netzwerkrechte bekommt
- wie Freigaben funktionieren, wenn ein Lauf auf einen Menschen wartet
- wie Worker mit ihrer Hülle aufgebaut sind

Wenn dich eines davon zuerst interessiert, schreib es mir. Mehr zu ahornblatt
steht auf [ahornblatt.agentswork.de](https://ahornblatt.agentswork.de/).
