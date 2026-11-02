# LinkedIn Teaser: Scion im Agenten-Workflow

Ein Coding-Agent kommt mit Git gut zurecht.

Mehrere Agenten parallel sind eine andere Sache: Jeder braucht einen eigenen
Klon oder Worktree, einen Branch, einen Push und einen Pull Request.

Deshalb verwende ich fuer Agenten-Workflows Scion. Historie und teure
Operationen liegen auf dem Server, lokal landet nur, was eine Aufgabe braucht.

Am wichtigsten sind dabei zwei getrennte Schritte:

- `commit` speichert die Aenderung auf dem Server
- `land` bringt sie nach dem Review in `main`

Der Agent darf also jederzeit speichern und teilen. Integriert wird nur, was
freigegeben ist.

Das hat seinen Preis. Review und CI muss man selbst anbinden, und Scion prueft
nur den textuellen Merge. Liefert die API eine Zahl und der Client erwartet
Text, laeuft der Merge sauber durch und `main` ist trotzdem kaputt.

Ich habe dazu einen Artikel geschrieben: Wie mein Ablauf aussieht, was sich
gegenueber Git aendert und fuer wen sich Scion lohnt.

Artikel:
https://blog.agentswork.de/posts/scion-git-coding-agenten/

#Scion #AIAgents #AgenticDevelopment #DeveloperTools #SoftwareEngineering
