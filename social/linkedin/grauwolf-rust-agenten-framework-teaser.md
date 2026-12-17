# LinkedIn Teaser: ahornblatt

KI-Agenten greifen auf Jira, Git und interne APIs zu. Identität, Egress und
Tool-Isolation muss man dafür meist selbst um das Framework herum bauen.

Deshalb habe ich ahornblatt entwickelt: ein Agenten-Framework in Rust. Ein
Agent ist eine JSON-Spec. Sie läuft interpretiert auf dem Laptop oder wird zu
einem Rust-Binary mit rund 3 MB Laufzeit pro Agent. Tools laufen in einer
WASM-Sandbox, Agenten sprechen per SPIFFE-mTLS, Egress-Regeln entstehen aus
der Spec. Entscheidungen übernimmt auf Wunsch Jev über RKEV, ohne
Parser-Code. Mit ahornblatt studio entstehen Specs visuell im Browser.

Im Artikel zeige ich, wo sich ahornblatt von kagent und Koog unterscheidet, wo
die beiden vorne liegen und was als Nächstes kommt.

Und: Ich suche Verstärkung. Wer Lust auf Rust, Kubernetes-Security, WASM oder
Frontend hat, meldet sich gern.

Artikel:
https://blog.agentswork.de/posts/grauwolf-rust-agenten-framework/

#Rust #AIAgents #Kubernetes #SPIFFE #OpenSource
