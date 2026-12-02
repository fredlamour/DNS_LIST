# ALLOWLIST
Listes de domaines autorises (abonnement Pi-hole, type allowlist).

- `allow-default.txt` : 44 domaines exacts autorises pour le groupe Default.
- `allow-microsoft-telemetrie.txt` : telemetrie Microsoft Office (groupes Default + Enfants).
- `allow-enfants-test.txt` : 10 domaines de diagnostics Windows pour le groupe Enfants, conserves : les rapports Family Safety remontent avec (bilan du 01/12/2026). Le nom "test" est historique.

Limite Pi-hole : une liste d'autorisation ne gere que des domaines exacts. Le format `||domaine^` (sous-domaines compris) n'y est pas pris en compte ; les autorisations avec sous-domaines restent donc des regex dans le menu Domaines.
