# LinkedIn Teaser: Grauwolf

KI-Agenten greifen auf Jira, Git und interne APIs zu. Identität, Egress und
Tool-Isolation muss man dafür meist selbst um das Framework herum bauen.

Deshalb habe ich Grauwolf entwickelt: ein Agenten-Framework in Rust. Ein
Agent ist eine JSON-Spec. Sie läuft interpretiert auf dem Laptop oder wird
zu einem schlanken Rust-Binary für den Cluster. Tools laufen in einer
WASM-Sandbox, Agenten sprechen per SPIFFE-mTLS, und Egress-Regeln entstehen
aus der Spec.

Im Artikel zeige ich, wie Grauwolf funktioniert und wo es sich von kagent und
Koog unterscheidet. Und wo die beiden vorne liegen.

Artikel:
https://blog.agentswork.de/posts/grauwolf-rust-agenten-framework/

#Rust #AIAgents #Kubernetes #SPIFFE #SoftwareEngineering
