# Elastic integrations : Endpoint, mobile and email security

6 intégrations Elastic Agent / Fleet pour les postes, les mobiles, la messagerie et la sensibilisation, prêtes à installer sur une stack Elastic.
Ce dépôt fait partie d'un ensemble de 8 dépôts par famille (liste en bas de page).

> ⚠️ Statut : version 0.1.0, contribution personnelle réalisée avec l'aide de l'IA. Chaque intégration est proposée à Elastic dans une PR sur [elastic/integrations](https://github.com/elastic/integrations) ; aucune n'est encore acceptée. Les tests `elastic-package` sur une stack réelle n'ont tourné que pour `webex`.

## Installer

Les paquets construits (`<nom>.zip` + `all-integrations.zip`) sont publiés dans la [release *latest*](../../releases/latest), reconstruite par GitHub Actions à chaque push sur `main`.

**Une seule intégration (interface Kibana)** : *Integrations → Upload integration*, puis choisir `<nom>.zip`.

**Toutes, ou une sélection (API Fleet)** :

```bash
export KIBANA_URL=https://mon-kibana:5601
export KIBANA_API_KEY=<clé API avec droits Fleet / Integrations>
./install.sh all
./install.sh automox ninjaone
```

**Développeurs** : `cd packages/<nom> && elastic-package build`, puis `elastic-package install` sur une stack locale.
Le workflow *test-package* (Actions → Run workflow) lance les tests `elastic-package` d'un package sur une stack Elastic éphémère.

## Intégrations

| Package | Titre | Description | Kibana | PR Elastic |
|---|---|---|---|---|
| `automox` | Automox | Collect the Automox console audit trail (OCSF events) with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23180](https://github.com/elastic/integrations/pull/23180) |
| `ninjaone` | NinjaOne | Collect activities (alerts, remote actions, logins, script runs) from NinjaOne RMM with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23191](https://github.com/elastic/integrations/pull/23191) |
| `ivanti_device_control` | Ivanti Device and Application Control | Collect Ivanti Device and Application Control blocks, audits and device events from the Windows event log with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23186](https://github.com/elastic/integrations/pull/23186) |
| `knowbe4` | KnowBe4 | Collect phishing security test results and user risk scores from KnowBe4 with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23187](https://github.com/elastic/integrations/pull/23187) |
| `hoxhunt` | Hoxhunt | Collect user-reported phishing incidents from Hoxhunt Respond with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23185](https://github.com/elastic/integrations/pull/23185) |
| `material_security` | Material Security | Receive Material Security issue (detection) changes and audit logs by webhook with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23188](https://github.com/elastic/integrations/pull/23188) |

## À venir

Intégrations retenues pour cette famille dans le [lot 3 (décision Go / No-Go)](https://github.com/zmour/elastic-integrations/blob/main/docs/lot3-go-no-go.md), pas encore construites :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `cofense_triage` | Cofense Triage | APPROVE | Datadog ; parser Google SecOps + SOAR ; FortiSOAR |
| `ossec` | OSSEC | APPROVE | Sentinel ; Datadog ; parser Google SecOps |
| `halcyon` | Halcyon Anti-Ransomware | APPROVE | Sentinel ; Google SecOps ; Hunters ; Stellar Cyber |
| `lookout_mes` | Lookout Mobile Endpoint Security | APPROVE | Sentinel ; Splunkbase (2 apps) ; Google SecOps ; Sekoia |
| `zimperium` | Zimperium MTD | APPROVE | Sentinel |
| `samsung_knox` | Samsung Knox Asset Intelligence | APPROVE | Sentinel |
| `valimail` | Valimail Enforce | APPROVE | Sentinel (ValimailEnforce) |

Lot 4 ([décision Go / No-Go détaillée](docs/lot4-go-no-go.md)) :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `postfix` | Postfix | APPROVE | Discuss : plusieurs fils, dont une demande d'intégration officielle ; Datadog postfix ; Google SecOps |
| `seraphic` | Seraphic Security | APPROVE | Sentinel : SeraphicSecurity |
| `talon` | Talon (Prisma Access Browser) | HOLD | Sentinel : Talon ; Google SecOps ; racheté par Palo Alto Networks, à confirmer |

## Autres familles

- [elastic-identity-integrations](https://github.com/zmour/elastic-identity-integrations) : les sources d'identité, d'IAM et de PAM
- [elastic-threat-intel-integrations](https://github.com/zmour/elastic-threat-intel-integrations) : la threat intelligence, la déception et la surface d'attaque
- [elastic-cloud-saas-integrations](https://github.com/zmour/elastic-cloud-saas-integrations) : les plateformes cloud, le CNAPP et l'audit des applications SaaS
- [elastic-devsecops-integrations](https://github.com/zmour/elastic-devsecops-integrations) : le CI/CD, la sécurité du code, les dépôts d'artefacts et les passerelles d'API
- [elastic-infrastructure-integrations](https://github.com/zmour/elastic-infrastructure-integrations) : la virtualisation, les équipements réseau, les bases de données et les serveurs d'applications
- [elastic-data-protection-integrations](https://github.com/zmour/elastic-data-protection-integrations) : la sauvegarde et le stockage
- [elastic-network-security-integrations](https://github.com/zmour/elastic-network-security-integrations) : les pare-feu, proxys, NDR, VPN et la micro-segmentation

## Licence

Elastic License 2.0 (`source.license` de chaque manifest).
