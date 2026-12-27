<div align="right">
  <a href="./README.md"><img src="https://img.shields.io/badge/Lang-🇬🇧_English-lightgrey?style=for-the-badge" alt="English"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/Lang-🇫🇷_Français-blue?style=for-the-badge" alt="Français"></a>
</div>

# Mohamed

Élève-ingénieur en informatique à Sup Galilée (Université Sorbonne Paris Nord) et ancien stagiaire R&D au LIPN (CNRS UMR 7030).

Je travaille sur les systèmes critiques, le DevOps, le Cloud et le DevSecOps : microservices GPU/LLM durcis, pare-feu Linux/nftables, observabilité Prometheus, C/C++ simulé (Wokwi) et développement web fullstack. À la recherche d'un stage d'été de 2 mois en informatique (juillet - août 2027) et d'une alternance ingénieur à partir de septembre 2027.

## Stack Technique

- **Systèmes & Infrastructure** : Linux, Docker, Docker Compose, Nginx, nftables, Prometheus, Trivy, GitHub Actions
- **Langages** : Python, Go, TypeScript, C, C++, PHP, Java, SQL
- **Backend & Données** : FastAPI, Next.js 16, Node.js, PostgreSQL, MySQL, Prisma

## Projets Épinglés

- **[pg-backup-guard](https://github.com/Git-MohamedB/pg-backup-guard)** (`Go`, `PostgreSQL`, `AES-256-GCM`, `Docker`, `Prometheus`, `Trivy`)
  CLI Go autonome (zéro dépendance externe) automatisant les sauvegardes PostgreSQL chiffrées en streaming (`pg_dump` -> `gzip` -> `AES-256-GCM` par blocs de 64 KiB avec AAD et manifestes `SHA-256` atomiques protégés contre le path traversal), les tests complets de restauration dans un conteneur Docker PostgreSQL éphémère, la rétention `KeepLast`/`MaxAge`, `/metrics` Prometheus avec cache TTL, conteneur non-root (`UID 10001`) et SBOM CycloneDX signé Cosign.

- **[secure-gpu-upscaler](https://github.com/Git-MohamedB/secure-gpu-upscaler)** (`Python`, `FastAPI`, `PyTorch`, `Docker`, `Trivy`)
  Microservice d'inférence GPU durci autour de Real-ESRGAN (x4plus anime 6B) conçu pour traiter des uploads non fiables : lecture streamée bornée à 10 Mo, validation par magic bytes et Pillow hors event loop contre les decompression bombs (> 2048x2048), vérification SHA-256 des poids, tuilage VRAM FP16 en 512x512, sémaphore d'admission borné, `/metrics` Prometheus, conteneur non-root (`UID 10001`), tests API CI CPU et SBOM CycloneDX signé Cosign.

- **[mnemosyne](https://github.com/Git-MohamedB/mnemosyne)** (`PHP MVC`, `MySQL`, `JavaScript`, `Trivy`)
  Plateforme d'analyse de cohortes développée sur un an pour l'IUT de Villetaneuse (architecture MVC et développement principal) : importe et normalise des exports ScoDoc anonymisés sur 6 départements, trace les flux d'étudiants en diagrammes de Sankey et génère des exports PDF/JSON sécurisés (PDO préparé, jetons CSRF, Argon2id/bcrypt, contrôle Zip Slip et scan Trivy en CI).

- **[Sentinel](https://github.com/Git-MohamedB/Sentinel)** (`Go`, `Python`, `Docker`, `Nginx`, `nftables`, `Prometheus`, `Ollama`)
  Honeypot HTTP et IDS local durci sous Docker Compose : conteneur Nginx unprivileged en lecture seule (IPv4/IPv6 et suivi de rotation de logs), watcher Python avec file bornée, regex, logs JSON, compaction TTL des bannissements et analyse locale `llama3:8b` via Ollama (sans auto-bannissement sur verdict ambigu), et sidecar Go `firewall-agent` appliquant les bannissements `nftables` avec TTL et métriques Prometheus `/metrics`.

- **[Secure-IoT-Vault](https://github.com/Git-MohamedB/Secure-IoT-Vault)** (`C++`, `Wokwi`, `Simulation ESP32`)
  Preuve de concept de contrôle d'accès conçue et exécutée en simulation sous Wokwi (ESP32 virtuel, clavier matriciel 4x4, écran LCD I2C 16x2, servomoteur SG90) : empreinte FNV-1a sans PIN en clair ni fuite sur port série, verrouillage anti-bruteforce non bloquant de 10 s sûr au débordement `millis()` après 3 erreurs et traces d'audit série.

- **[planifive](https://github.com/Git-MohamedB/planifive)** (`Next.js 16`, `TypeScript`, `Prisma`, `PostgreSQL`)
  Application fullstack d'organisation de matchs de futsal : votes sur créneaux, équipes équilibrées, OAuth2 Discord fail-closed sur vérification de guilde, contrôles RBAC admin/auth, worker Discord signé HMAC, mode démo isolé sans BDD et CI TypeScript + Trivy. ([Démo en ligne](https://planifive.vercel.app/))

## Contributions Open Source

- **[compose-spec/compose-go#1002](https://github.com/compose-spec/compose-go/pull/1002)** (`Go`, mergée) : correction de la substitution de templates afin de collecter et remonter toutes les variables d'environnement manquantes au sein d'une même valeur.

## Autres Dépôts Publics

- **[BOTC](https://github.com/Git-MohamedB/BOTC)** (`TypeScript`, `Discord.js`, `Prisma`) : Bot Discord d'aide au Conteur pour gérer l'ordre des nuits, les votes et le Grimoire sur Blood on the Clocktower.
- **[Jeu-Echecs-Java](https://github.com/Git-MohamedB/Jeu-Echecs-Java)** (`Java`) : Jeu d'échecs console en POO avec règles complètes, captures, historique et pendule.

## Contact

- 🔗 [LinkedIn](https://www.linkedin.com/in/mohamedlink10n/)
