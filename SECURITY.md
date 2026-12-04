# Politique de sécurité

## Versions maintenues

Seule la dernière release publiée sur ce dépôt reçoit des correctifs de sécurité.

## Signaler une faille

Ne décrivez jamais une faille dans une issue publique.
Utilisez l'onglet **Security** → **Report a vulnerability** de ce dépôt.
Nous répondons sous 72 heures.

## Contrôles automatiques

| Contrôle | Outil | Quand | Bloquant |
| --- | --- | --- | --- |
| Secrets | Push protection GitHub + gitleaks (job `secrets`, action épinglée par empreinte) | À chaque push (GitHub) ; sur chaque PR et chaque push sur `main` (gitleaks, tout l'historique) | Oui : push refusé par GitHub ; check obligatoire du ruleset et aucun déploiement si `secrets` échoue |
| Dépendances | `npm audit --audit-level=high` (job `ci`), `dependency-review` (PR), Dependabot (npm + actions) | Audit : chaque PR et push sur `main` ; revue : chaque PR ; Dependabot : chaque lundi | Oui pour les failles hautes/critiques (checks obligatoires) ; Dependabot propose des PR, qui passent la même CI |
| Analyse du code | CodeQL, requêtes `security-extended` (workflow `CodeQL`) | Chaque PR et chaque push sur `main` | Oui : règle « code scanning » du ruleset, fusion bloquée si CodeQL trouve une alerte de sécurité de gravité haute ou critique |
| Durcissement | helmet, express-rate-limit (100 req/min/IP), corps JSON ≤ 10 ko ; tests unitaires + test de fumée | Tests : chaque PR ; test de fumée : chaque déploiement staging et production | Oui : CI rouge, ou déploiement en échec si les en-têtes sont absents |
| Provenance | SBOM CycloneDX (`npm sbom`) + attestation `actions/attest-build-provenance` | À chaque construction sur `main` | Non : la vérification (`gh attestation verify`) est manuelle ; elle n'est pas faite avant le déploiement |