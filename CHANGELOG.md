# Journal des versions

## 1.0.0 — décembre 2026

Version remise pour le projet de session.

- Application web unique : accueil, émission (compte de l'établissement) et vérification publique.
- Preuve jointe au PDF par mise à jour incrémentale, avec détection du contenu ajouté après la signature.
- Signatures RSA-PSS 3072 et ECDSA P-256, PKI X.509 (AC ECDSA P-384), registre de statut signé lié à un nonce.
- Portail de vérification autonome (`serve --role verification`), sans clé privée ni base de données.
- Sécurité de l'application : jeton CSRF, en-têtes HTTP (CSP, X-Frame-Options), blocage après 5 échecs de connexion.
- Outil d'attaque indépendant `outils/falsifier.py`, jeu d'essai de 18 scénarios et mesures RSA-PSS / ECDSA en ligne
  de commande.
- 54 tests automatisés, exécutés sous Linux et Windows par GitHub Actions.
