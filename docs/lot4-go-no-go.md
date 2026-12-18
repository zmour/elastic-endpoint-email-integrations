# Lot 4 : décision Go / No-Go (endpoint-email)

Candidats évalués le 18/12/2026 avec la matrice Go / No-Go : absents du catalogue Elastic (525 packages) et sans PR ouverte sur elastic/integrations (404 PR vérifiées). 2 retenu(s) (APPROVE), 1 en réserve ou en attente de preuve. Aucune intégration n'est encore construite.

| Package | Produit | Décision | Preuve de demande | Collecte envisagée | Lien de preuve |
|---|---|---|---|---|---|
| `postfix` | Postfix | APPROVE | Discuss : plusieurs fils, dont une demande d'intégration officielle ; Datadog postfix ; Google SecOps | syslog / filestream (corrélation par queue ID) | [lien](https://discuss.elastic.co/t/elastic-agent-and-postfix-logs/275872) |
| `seraphic` | Seraphic Security | APPROVE | Sentinel : SeraphicSecurity | CEL / webhook : événements de sécurité navigateur | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SeraphicSecurity) |
| `talon` | Talon (Prisma Access Browser) | HOLD | Sentinel : Talon ; Google SecOps ; racheté par Palo Alto Networks, à confirmer | CEL | — |
