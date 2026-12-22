# ALLOWLIST
Listes de domaines autorises (abonnement Pi-hole, type allowlist).

- `allow-default.txt` : 64 domaines exacts et 2 regles avec sous-domaines, autorises pour le groupe Default.
- `allow-microsoft-telemetrie.txt` : telemetrie Microsoft Office (groupes Default + Enfants).
- `allow-enfants-test.txt` : 10 domaines de diagnostics Windows pour le groupe Enfants, conserves : les rapports Family Safety remontent avec (bilan du 01/12/2026). Le nom "test" est historique.

Sous-domaines : dans une liste d'autorisation, Pi-hole v6 lit le format `@@||domaine^` (domaine et tous ses sous-domaines). Sans les `@@`, la ligne est ignoree. Les noms simples restent des domaines exacts.
