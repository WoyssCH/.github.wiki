# Repository-Namenskonvention — Organisation

Zweck
- Einheitliche, leicht lesbare und maschinenfreundliche Benennung von GitHub-Repositories innerhalb unserer Organisation.
- Verbesserung der Auffindbarkeit, Automatisierbarkeit (CI/CD, Skripte) und Konsistenz in Dokumentation und Deployments.

Geltungsbereich
- Gilt für alle neuen Repositories und für die Umbenennung bestehender Repositories.
- Ausnahmen nur nach Genehmigung in Form eines Issue (z. B. externe Forks, Legacy-Archiv-Repos).

Grundprinzipien
- Kleinbuchstaben, nur a–z, 0–9 und Bindestrich (-)
- Bindestriche als Trenner (kebab-case)
- Keine Leerzeichen, Unterstriche oder Sonderzeichen
- Prägnant, sprechend, maximal ca. 100 Zeichen
- Suffix zur Klassifikation (service, lib, infra, docs, site, cli, agent, instance, test)

Namensmuster
- "<team>-<produkt>-<komponente>-<purpose-or-type>"

Elemente
- team: kurze Bezeichnung des verantwortlichen Teams oder Owners (z. B. woyss, ops, infra). Optional wenn Owner bereits klar ist.
- produkt: Name des Produkts oder Projekts (z. B. realtime, alpa-voice)
- komponente: konkreter Teil oder Modul (z. B. agent, backend, api, ui, bridge)
- purpose-or-type: Klassifizierer/Suffix (z. B. service, lib, infra, docs, site, cli, instance)

Beispielstruktur
- woyss-realtime-agent-service
- woyss-realtime-audio-bridge
- alpa-voice-api-service
- ops-terraform-infra
- shared-utils-py-lib
- marketing-website-site
- alpa-voice-docs

Konkrete Empfehlungen
- Kleinbuchstaben und Bindestriche: woyss-realtime-agent-instance (nicht Woyss_Realtime_Agent_Instance oder WoyssRealtimeAgent).
- Suffixen: Verwende eines der standardisierten Suffixe: service, lib, infra, docs, site, cli, agent, instance, tool, test.
  - Beispiele: payments-service, auth-lib, platform-infra, docs-marketing
- Sprache/Dialekt: Wenn relevant, ISO-Standards verwenden:
  - Für normale Sprachen: -lang-de, -lang-en (z. B. docs-lang-de)
  - Für spezielle Dialekte (z. B. Schweizerdeutsch): bevorzugt ISO 639-3 (gsw) oder -lang-de-ch wenn nötig; Dokumentiere die Entscheidung im Repo-Readme.
- Versions-/Umgebungs-Kennzeichnungen: NICHT im Hauptrepo-Namen. Nutze Branch-/Tag-Konventionen oder Umgebungs-Parameter.
- Temporäre / experimentelle Repos: prefix wip- oder exp- (z. B. wip-new-voice-prototype). Entfernen oder umbenennen, sobald stabil.

Validierungs-Regex
- Zulässige Namen (vereinfachte Regex):
  ^[a-z0-9]+(-[a-z0-9]+)*$
- Empfehlung mit verpflichtendem Suffix (optional, als Policy):
  ^[a-z0-9]+(-[a-z0-9]+)*-(service|lib|infra|docs|site|cli|agent|instance|tool|test)$

Gute vs. schlechte Beispiele
- Gut:
  - woyss-realtime-agent-service
  - alpa-voice-api-service
  - ops-terraform-infra
  - shared-utils-py-lib
- Schlecht:
  - Woyss-Realtime-Agent-Instance (Großbuchstaben)
  - woyss_realtime_agent (Unterstrich)
  - realtimeAgent (CamelCase)
  - repo123!!! (Sonderzeichen)

Spezialfälle und Hinweise
- Mono-Repo vs. Multi-Repo
  - Mono-Repo: prefix mono- oder bezeichne als product-monorepo-site
  - Modular-Repos: benenne nach Produkt + Modul
- Bibliotheken / SDKs: verwende die Sprache als Suffix oder Topic (z. B. shared-utils-py-lib) und lege zusätzlich topics/README fest
- Forks: Verwende üblicherweise den originalen Namen; kennzeichne in Beschreibung/Topics
- Archivierte Repositories: behalte Namen, ergänze topic "archived" und setze Status in README

Migration / Umbenennungs-Checklist (wenn bestehende Repos angepasst werden)
1. Entscheidung treffen & Stakeholder informieren (Owner, CI-Owner, Integrationsbesitzer).
2. Prüfen aller Abhängigkeiten (CI/CD, Terraform, Submodule, Pipelines, Webhooks, Deployment-Skripte, externe Integrationen).
3. Backup/Tag oder Snapshot erstellen.
4. Repository umbenennen (GitHub bietet Redirects).
5. Update:
   - CI/CD Workflows (yml), Secrets, Platform-Sh config
   - Deployments/Infrastructure (z. B. container tags, DNS-Einträge, Env-Variablen)
   - Dokumentation (README, Links)
   - Alle Referenzen in anderen Repos
6. Tests durchlaufen lassen (end-to-end).
7. Stakeholder informieren, ggf. deprecation-redirect für alte Links.

Automatisierung & Durchsetzung
- GitHub Repository Template(s) mit Namensbeispielen und Topics.
- Organisationale Checkliste beim Anlegen eines Repos (GitHub Issue Template oder Form).
- Optional: GitHub Action / Serverless Hook, der beim Erstellen neuer Repos prüft, ob der Name der Regex entspricht und ein Warn-Label oder Block auslöst.
- Topics/Labels: ergänze jedes Repo mit Topics: team:<team>, type:<service|lib|infra|docs>, lang:<py|ts|go>

Dokumentation & README
- Jedes Repo muss im README kurz erläutern: owner/team, produkt, kurzbeschreibung, verwendete Suffixe/Topics, Link zur Namenskonvention.