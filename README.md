# CertiProof : vérification de diplômes et d'attestations par signatures numériques

**Une application web, écrite en Python, qui permet à un établissement de signer ses diplômes et attestations, et à n'importe quel destinataire de les vérifier en quelques secondes : la preuve (empreinte SHA-256, signature RSA-PSS ou ECDSA, certificat X.509) est jointe au PDF, et le statut est confirmé par un registre dont les réponses sont signées et liées à un nonce.**

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Cryptographie](https://img.shields.io/badge/crypto-RSA--PSS%20%7C%20ECDSA%20%7C%20SHA--256-527B29)
![Tests](https://img.shields.io/badge/tests-54%20pytest-brightgreen)
![Domaine](https://img.shields.io/badge/domaine-PKI%20%2F%20signature%20num%C3%A9rique-red)

> 🇬🇧 *English summary at the [end of this page](#english-summary).*

Un diplôme circule presque toujours en PDF, et un PDF se modifie en quelques minutes sans laisser de trace visible. CertiProof répond séparément aux trois questions que se pose le destinataire : **qui l'a émis** (signature et chaîne de certificats), **a-t-il été modifié** (empreinte SHA-256 et structure du fichier) et **est-il encore valide** (registre de révocation). Le titulaire ne reçoit qu'**un seul fichier**, lisible dans n'importe quel lecteur PDF, et le verdict est toujours l'un de trois : **ACCEPTÉ**, **REFUSÉ** ou **NON CONFIRMÉ**.

| Attestation authentique | Attestation modifiée |
|---|---|
| ![Verdict ACCEPTÉ](docs/captures/verification-acceptee.png) | ![Verdict REFUSÉ](docs/captures/verification-refusee.png) |

---

## Travail réalisé

- **Format de preuve signé** : enregistrement canonique (`certiproof-proof/2`) avec séparation de domaine, signé en **RSA-PSS 3072** ou **ECDSA P-256**, accompagné du certificat de l'établissement.
- **Preuve jointe au PDF** : ajout par mise à jour incrémentale, sans toucher aux octets signés, et détection stricte de tout contenu ajouté après la signature, une attaque que la seule comparaison d'empreintes ne voit pas.
- **PKI X.509** : autorité de certification ECDSA P-384, certificats d'établissement contraints (`CA=false`, `digitalSignature`), magasin de confiance du vérificateur, variante construite avec la CLI OpenSSL.
- **Registre de révocation** : réponses signées et liées à un nonce, sur le principe d'OCSP, qui résistent à la falsification et au rejeu.
- **Application** : émission et révocation réservées au compte de l'établissement, vérification publique, portail de vérification autonome sans clé privée ni base de données.
- **Évaluation** : outil d'attaque indépendant, jeu d'essai de 18 scénarios (tous conformes), comparaison RSA-PSS / ECDSA, 54 tests et intégration continue GitHub Actions (Linux et Windows).

## Ce que fait CertiProof

| Composant | Module | Points clés |
|---|---|---|
| **Signatures** | `certiproof/signing.py` | RSA-PSS 3072 (MGF1-SHA-256, sel de 32 octets) et ECDSA P-256 / SHA-256 via `cryptography` (OpenSSL), refus des clés RSA de moins de 3072 bits et des courbes non standard, algorithme vérifié contre la clé du certificat |
| **PKI** | `certiproof/pki.py` | AC ECDSA P-384 signant en SHA-384, certificats d'établissement de 825 jours, identifiant de l'établissement dans `serialNumber`, validation de la chaîne, des extensions et de la période |
| **Preuve** | `certiproof/proof.py` | JSON canonique (clés triées, sans espaces, UTF-8), préfixe `CertiProof/record/v1\0` distinct de celui du registre, contrôle de structure strict |
| **Intégration au PDF** | `certiproof/embedding.py` | pièce jointe `certiproof-proof.json` par mise à jour incrémentale **déterministe**, reconstruite par le vérificateur pour exiger une égalité exacte |
| **Registre** | `certiproof/registry.py`, `issuer.py` | SQLite, statuts `valid` / `revoked` / `unknown`, réponses signées avec le nonce du vérificateur, âge limité à 5 minutes |
| **Vérificateur** | `certiproof/verifier.py` | cinq contrôles ordonnés, comparaison d'empreintes en temps constant, registre interrogé seulement après validation du certificat et de la signature, verdict qui retient la cause la plus grave |
| **Application** | `certiproof/web.py` | Flask, rôle complet ou portail de vérification seul, CSRF, CSP sans script en ligne, blocage après 5 échecs de connexion, API JSON |
| **Attaques** | `outils/falsifier.py` | outil extérieur à l'application qui falsifie un PDF signé sans clé ni accès au registre |

## Architecture

```mermaid
flowchart LR
    AC["Autorité de certification<br/>ECDSA P-384"]
    subgraph ET [Établissement]
        EM["Émission<br/>clé privée RSA-PSS / ECDSA"]
        RG[("Registre SQLite<br/>statuts · révocations")]
        API["API publique<br/>réponses signées"]
    end
    TI((Titulaire))
    subgraph VE [Vérificateur public]
        TS["Magasin de confiance<br/>certificat de l'AC"]
        CK["5 contrôles<br/>preuve · émetteur · signature<br/>intégrité · registre"]
    end
    AC -->|certificat X.509| EM
    AC -. certificat installé à l'avance .-> TS
    EM --> RG --> API
    EM -->|un seul PDF signé| TI -->|transmet| CK
    TS --> CK
    CK -->|doc_id + nonce| API
    API -->|valid / revoked / unknown, signé| CK
```

Le vérificateur ne fait confiance qu'au certificat de l'AC, installé à l'avance. Tout le reste se vérifie à partir du PDF reçu et de la réponse signée du registre.

### Un seul fichier : la preuve jointe au PDF

```
[ PDF d'origine : pdf_size octets couverts par l'empreinte signée ][ mise à jour incrémentale : certiproof-proof.json ]
```

Le format PDF permet d'ajouter, après la signature, une mise à jour qui remplace le contenu affiché sans toucher aux octets d'origine : l'empreinte reste valide mais le lecteur affiche le faux. Le vérificateur reconstruit donc la mise à jour attendue et exige que le fichier soit **exactement** « octets signés + preuve », sur le principe du `ByteRange` des signatures PAdES, en plus strict.

```json
{
  "format": "certiproof-proof/2",
  "record": {
    "doc_id": "UFS-2026-3F9A1C7B",
    "issuer_id": "UFS",
    "hash_alg": "SHA-256",
    "pdf_sha256": "4a5587…7270",
    "pdf_size": 2175,
    "issued_at": "2026-11-05T04:30:00Z",
    "registry_url": "http://127.0.0.1:5001/api/registry"
  },
  "signature": { "alg": "ECDSA-SHA256", "value": "<base64>" },
  "certificate": "-----BEGIN CERTIFICATE----- …"
}
```

Le nom du titulaire et sa mention ne sont pas dans la preuve : ils sont dans le PDF, protégés par l'empreinte.

### Verdicts

| Priorité | Situation | Verdict | Code |
|---|---|---|---|
| 1 | Aucune preuve jointe | REFUSÉ | `PREUVE_ABSENTE` |
| 2 | Certificat non reconnu | REFUSÉ | `EMETTEUR_INCONNU` |
| 3 | Signature invalide | REFUSÉ | `SIGNATURE_INCORRECTE` |
| 4 | Empreinte différente | REFUSÉ | `FICHIER_DIFFERENT` |
| 5 | Contenu ajouté après la preuve | REFUSÉ | `CONTENU_AJOUTE_APRES_SIGNATURE` |
| 6 | Attestation révoquée | REFUSÉ | `DOCUMENT_REVOQUE` |
| 7 | Attestation absente du registre | REFUSÉ | `DOCUMENT_INCONNU_DU_REGISTRE` |
| 8 | Registre injoignable | NON CONFIRMÉ | `REGISTRE_INACCESSIBLE` |
| 9 | Réponse du registre non authentique | NON CONFIRMÉ | `REPONSE_REGISTRE_INVALIDE` |
| – | Tous les contrôles réussis | ACCEPTÉ | `OK` |

**NON CONFIRMÉ** n'est pas un refus : l'origine et l'intégrité sont prouvées, seule la révocation n'a pas pu être vérifiée. Une panne ne devient jamais une acceptation.

## Évaluation de sécurité

L'attaquant connaît le format et le code, peut créer sa propre AC et intercepter, bloquer ou rejouer les échanges avec le registre. Il ne possède ni la clé de l'établissement ni celle de l'AC reconnue. Le jeu d'essai (`python -m certiproof scenarios`) crée une PKI jetable, émet des attestations en RSA-PSS et en ECDSA, fabrique les faux et compare chaque verdict au verdict attendu.

| # | Scénario | Verdict observé |
|---|---|---|
| S1a–c | PDF original (RSA-PSS, ECDSA, preuve séparée) | ACCEPTÉ |
| S2a–d | Nom, note ou date modifiés, un seul bit changé | REFUSÉ · `FICHIER_DIFFERENT` |
| S2e | Note remplacée par une mise à jour ajoutée après la signature | REFUSÉ · `CONTENU_AJOUTE_APRES_SIGNATURE` |
| S3a | Signature altérée | REFUSÉ · `SIGNATURE_INCORRECTE` |
| S3b | Preuve d'un autre document | REFUSÉ · `FICHIER_DIFFERENT` |
| S3c | Empreinte de la preuve remplacée par celle du faux | REFUSÉ · `SIGNATURE_INCORRECTE` |
| S4 | Faux établissement, même nom, AC non reconnue | REFUSÉ · `EMETTEUR_INCONNU` |
| S5 | Attestation révoquée | REFUSÉ · `DOCUMENT_REVOQUE` |
| S6a / S6b | Registre inaccessible, puis de retour | NON CONFIRMÉ, puis ACCEPTÉ |
| S7 | PDF sans preuve | REFUSÉ · `PREUVE_ABSENTE` |
| S8a / S8b | Réponse du registre forgée / rejouée | NON CONFIRMÉ · `REPONSE_REGISTRE_INVALIDE` |

**18 scénarios sur 18 conformes**, aussi avec une PKI créée par la CLI OpenSSL (`--openssl`). Chaque contrôle arrête au moins une attaque que les autres laissent passer :

- le **hachage seul** ne suffit pas : en S3c, l'empreinte est remise à jour et seule la signature détecte le faux ;
- la **signature seule** ne suffit pas : en S4, le faux établissement signe correctement avec sa propre clé et seule la chaîne de confiance le démasque ;
- l'**empreinte des octets signés** ne suffit pas : en S2e, seul le contrôle de structure voit la mise à jour ajoutée ;
- un attaquant peut **bloquer** le registre mais ni falsifier ni rejouer sa réponse : une révocation ne devient jamais ACCEPTÉ.

L'outil `outils/falsifier.py` refait les attaques sur une attestation réellement émise par l'application :

```bash
python -m outils.falsifier texte        diplome.pdf "Passable" "Excellent" -o faux1.pdf  # → FICHIER_DIFFERENT
python -m outils.falsifier rapide       diplome.pdf "Passable" "Excellent" -o faux2.pdf  # → CONTENU_AJOUTE_APRES_SIGNATURE
python -m outils.falsifier texte-preuve diplome.pdf "Passable" "Excellent" -o faux3.pdf  # → SIGNATURE_INCORRECTE
python -m outils.falsifier bit          diplome.pdf -o faux4.pdf                          # → FICHIER_DIFFERENT
python -m outils.falsifier sans-preuve  diplome.pdf -o faux5.pdf                          # → PREUVE_ABSENTE
```

## Comparaison RSA-PSS / ECDSA

Mesures de `python -m certiproof bench` : 300 signatures et vérifications d'un enregistrement réel, médiane ± écart-type (Linux x86_64, Python 3.13, OpenSSL 4.0.3). Les deux algorithmes offrent environ 128 bits de sécurité (NIST SP 800-57).

| | RSA-PSS 3072 | ECDSA P-256 | Écart |
|---|---|---|---|
| Signature | 1,984 ± 0,219 ms | 0,028 ± 0,006 ms | ECDSA × 71 |
| Vérification | 0,050 ± 0,008 ms | 0,074 ± 0,010 ms | RSA × 1,5 |
| Génération de clé | 270,92 ms | 0,02 ms | ECDSA |
| Signature (octets) | 384 | 69 à 72 | − 82 % |
| Preuve complète (octets) | 2 129 | 1 253 | − 41 % |

RSA vérifie plus vite grâce à l'exposant public 65537 ; ECDSA signe beaucoup plus vite et produit une preuve nettement plus compacte. Ces temps restent négligeables devant l'appel au registre (5 à 10 ms). **ECDSA P-256 est l'algorithme par défaut**, RSA-PSS 3072 reste disponible, et le vérificateur accepte les deux. Le hachage SHA-256 tourne à environ 400 Mo/s.

## Sécurité dès la conception

- **Séparation des rôles** : seul le compte de l'établissement émet et révoque ; le vérificateur n'a que le certificat de l'AC et l'API publique du registre, en lecture seule.
- **Pas de requête vers une adresse non fiable** : le registre n'est interrogé qu'après validation du certificat et de la signature.
- **Séparation de domaine** : un préfixe différent pour les enregistrements et pour les réponses du registre, pour qu'une signature ne serve jamais dans l'autre contexte.
- **Anti-rejeu** : chaque réponse du registre porte le nonce du vérificateur et expire après 5 minutes.
- **Clés privées** au format PKCS#8, droits 0600, dans `data/`, exclu du dépôt.
- **Application web** : mots de passe hachés (PBKDF2), cookie `HttpOnly` / `SameSite=Lax`, jeton CSRF, blocage après 5 échecs, `Content-Security-Policy` sans script en ligne, `X-Frame-Options: DENY`, fichiers limités à 10 Mo, pages d'erreur sans détail technique.
- **Aucune primitive réimplémentée** : toute la cryptographie passe par `cryptography` (OpenSSL).

## Démarrage rapide

Python 3.10 ou plus (Windows : cocher « Add Python to PATH » ; Debian, Ubuntu, Kali : `sudo apt install python3 python3-venv`).

```bash
git clone https://github.com/daren-houedanou/CertiProof.git
cd CertiProof
./lancer.sh                        # Windows : double-cliquer sur lancer.bat
```

Le script crée l'environnement Python, installe les dépendances et ouvre l'application sur <http://127.0.0.1:5001>. Au premier lancement, un assistant crée l'autorité de certification, les clés et certificats de l'établissement, le magasin de confiance et le registre.

Installation manuelle équivalente :

```bash
python -m venv .venv
source .venv/bin/activate          # Windows : .venv\Scripts\activate
pip install -r requirements.txt
python -m certiproof
```

### Portail de vérification séparé

```bash
python -m certiproof                               # établissement : émission + registre, port 5001
python -m certiproof serve --role verification    # portail public seul, port 5002
```

Le portail n'a ni clé privée ni base de données. Arrêter le serveur de l'établissement produit une vraie panne du registre : le portail répond **NON CONFIRMÉ**.

### Ligne de commande et API

```bash
python -m certiproof init --password "..."         # installation sans assistant (--openssl : PKI via la CLI OpenSSL)
python -m certiproof issue --type diplome --holder "Alice Tremblay" \
    --program "Baccalauréat en informatique" --grade "Excellent" --date 2026-06-15 --alg ecdsa
python -m certiproof verify data/issued/UFS-2026-XXXX.pdf
python -m certiproof revoke UFS-2026-XXXX --reason "Erreur de saisie"
python -m certiproof scenarios                     # jeu d'essai → results/scenarios.md
python -m certiproof bench                         # mesures → results/bench.md, .csv, .json

curl -F pdf=@diplome.pdf http://127.0.0.1:5001/api/verify          # verdict complet en JSON
curl "http://127.0.0.1:5001/api/registry/UFS-2026-XXXX?nonce=abc"   # réponse de statut signée
```

## Tests

```
tests/
├── test_crypto.py       signatures, PKI, format de la preuve, refus des clés faibles
├── test_embedding.py    preuve jointe au PDF, contenu ajouté après la signature
├── test_falsifier.py    chaque falsification donne le verdict attendu
├── test_scenarios.py    jeu d'essai complet
└── test_web.py          parcours de l'application, CSRF, droits, en-têtes, blocage de connexion
```

```bash
python -m pytest                   # 54 tests
```

## Structure

```
CertiProof/
├── certiproof/          l'application (signing, pki, proof, embedding, registry, issuer, verifier, web, cli)
│   ├── templates/       pages HTML
│   └── static/          feuille de style, logo, script d'interface
├── outils/              outil d'attaque indépendant
├── scripts/             création de la PKI avec la CLI OpenSSL
├── tests/               tests pytest
├── results/             résultats de référence du jeu d'essai et des mesures
├── docs/                rapport technique et captures d'écran
├── lancer.sh            lancement en un clic (Linux, macOS)
└── lancer.bat           lancement en un clic (Windows)
```

## Limites et pistes

- La clé privée de l'établissement est stockée dans un fichier protégé : en production, elle serait dans un **HSM** ou au moins chiffrée.
- Seule la révocation des **attestations** est implémentée. Une clé d'établissement compromise demanderait la révocation de son certificat (CRL ou OCSP) et un **horodatage de confiance** (RFC 3161) pour distinguer les attestations signées avant la compromission.
- Un diplôme doit rester vérifiable des décennies, au-delà de la validité du certificat : il faudrait conserver les certificats expirés et vérifier à la date d'émission (PAdES-LTA).
- Le registre est servi en HTTP par le serveur de développement de Flask : un déploiement réel passerait par HTTPS et un serveur WSGI.
- Tout réenregistrement du PDF invalide l'empreinte : le fichier doit être transmis tel quel.
- Shor casserait RSA comme ECDSA : le format identifie déjà l'algorithme, ce qui permettrait une signature hybride **ECDSA + ML-DSA** (FIPS 204).

## Documentation

- [Rapport technique](docs/rapport/CertiProof_Rapport_final.pdf) : notions cryptographiques, conception, implémentation, évaluation de sécurité, comparaison RSA-PSS / ECDSA, limites et menace quantique.
- [`results/`](results/) : résultats de référence du jeu d'essai et des mesures.

## Crédits

- Signatures, certificats et hachage : [`cryptography`](https://cryptography.io) (OpenSSL).
- Génération des PDF : [ReportLab](https://www.reportlab.com) ; lecture : [pypdfium2](https://github.com/pypdfium2-team/pypdfium2).
- Toutes les données (établissement « Université Fictive du Saguenay », titulaires, autorité de certification) sont fictives et générées localement.

---

## English summary

CertiProof is a Python web application for issuing and verifying signed diplomas and certificates. The issuing institution signs a canonical record containing the document's SHA-256 digest with **RSA-PSS 3072** or **ECDSA P-256**, and embeds the proof (record, signature and X.509 certificate issued by a trusted ECDSA P-384 CA) into the PDF itself through an incremental update, so the holder only ever receives one ordinary PDF. The verifier checks the proof structure, the certificate chain, the signature and the file integrity, and rejects any content appended after signing (an attack that digest comparison alone misses). It then queries the institution's revocation registry, whose answers are signed and bound to a verifier-chosen nonce, OCSP-style, so they can be neither forged nor replayed. The outcome is ACCEPTED, REJECTED (with the most severe cause) or NOT CONFIRMED when the registry cannot be reached.

All 18 attack and failure scenarios (tampered text, single flipped bit, swapped digest, rogue CA, appended update, revoked document, registry outage, forged and replayed registry answers) produce the expected verdict, and an independent forging tool reproduces the attacks on real issued documents. At equivalent 128-bit security, ECDSA signs about 70 times faster and yields a 41 % smaller proof, while RSA-PSS verifies about 1.5 times faster. The project ships with 54 pytest tests and continuous integration on Linux and Windows.
