<p align="center">
  <img src="docs/assets/merlin-eye-96.png" width="72" height="72" alt="Logo Merlin Omnivision">
</p>

<h1 align="center">Merlin Cockpit</h1>

<p align="center">
  Cockpit de supervision en temps réel des infrastructures XCP-ng pilotées par Xen Orchestra.<br>
  <a href="README.md">English</a> · <b>Français</b>
</p>

![Vue d’ensemble de Merlin Cockpit : l’orbe au centre, les chiffres clés à gauche, l’activité en direct à droite (démonstration, données fictives)](docs/assets/cockpit-overview-fr.jpg)

Merlin Cockpit affiche l’état d’une instance Xen Orchestra sur un seul écran : pools, hôtes, machines virtuelles, stockage, réseau, sauvegardes, alertes, mises à jour et journal d’audit, mis à jour en temps réel. Il y ajoute **Merlin Advice**, un moteur de conseil qui note l’infrastructure, effectue les calculs de capacité et propose des recommandations classées par priorité.

- **Lecture seule.** Le cockpit ne modifie rien, ni dans Xen Orchestra ni dans vos pools XCP-ng.
- **Exécuté chez vous.** Un petit service Node.js, le collecteur, lit Xen Orchestra, garde l’historique dans un fichier SQLite local et sert le cockpit. Rien à installer avec npm.
- **Docker ou Node.js, HTTPS compris.** Lancez le collecteur avec Docker Compose ou directement avec Node.js 22. Il sert le cockpit aux postes de votre réseau, en HTTPS avec le certificat de votre organisation, derrière un identifiant et un mot de passe.
- **Une page, deux langues.** Français et anglais US, sans recharger ; thèmes sombre et clair ; plein écran et rotation automatique des onglets pour les écrans muraux.
- **Démonstration incluse.** Ouvrez `index.html` seul pour découvrir le cockpit avec des données fictives.
- **Bouton Anonymiser.** Pour une démonstration ou une capture d’écran envoyée au support, les noms (pools, hôtes, VM, SR, réseaux, jobs, utilisateurs), les adresses IP et MAC et l’adresse de XO sont remplacés par des pseudonymes cohérents comme `vm-001` ou `192.0.2.1`, jusque dans les textes libres. Un badge *anonymisé* le signale. Seul l’affichage change : le collecteur et son API gardent les données réelles.

## Sommaire

- [Les vues](#les-vues)
- [Merlin Advice](#merlin-advice)
- [Fonctionnement](#fonctionnement)
- [Prérequis](#prérequis)
- [Démarrage](#démarrage)
- [Réglages](#réglages)
- [API HTTP](#api-http)
- [Sécurité et confidentialité](#sécurité-et-confidentialité)
- [Limites](#limites)
- [Organisation du projet et développement](#organisation-du-projet-et-développement)
- [Site web](#site-web)
- [Licence](#licence)

## Les vues

Chaque vue suit la même disposition : cartes d’indicateurs à gauche, vue principale au centre, liste ou détail de l’élément sélectionné à droite.

| Vue | Contenu |
| --- | --- |
| Vue d’ensemble | Chiffres clés, l’orbe qui représente Xen Orchestra entouré des composants supervisés, capacité par pool et fil d’activité en direct. Chaque événement envoie un faisceau de l’orbe vers le composant concerné et vers son onglet. |
| Pools et hôtes | Hôtes par pool avec charge CPU et mémoire, version, maître, HA et redémarrages en attente ; courbe CPU et mémoire sur 24 heures par hôte. |
| Machines virtuelles | Tableau avec recherche, adresse IP et réseau ; détail avec configuration, cartes réseau (réseau, VLAN, adresses IP et MAC), sauvegarde, instantanés, et graphes d’**Activité** CPU, mémoire, réseau et disque sur 6 heures, 24 heures ou 7 jours. |
| Stockage | Dépôts (SR) en barres d’occupation avec le seuil d’alerte, récapitulatif par type, occupation sur 30 jours et plus gros disques par SR. |
| Réseau | Trafic entrant et sortant des hôtes sur 24 heures, réseaux avec VLAN, MTU et VM connectées, interfaces physiques et agrégats. |
| Sauvegardes | Chronologie des 24 dernières heures et des 2 prochaines, jobs, exécutions, erreurs, couverture des VM et RPO, dépôts de sauvegarde. |
| Alertes | 13 règles Merlin, alarmes et messages XCP-ng compris, par gravité, avec l’action conseillée, la chronologie et l’acquittement. |
| Mises à jour | Correctifs XCP-ng manquants par pool et par hôte, redémarrages en attente, plan de mise à jour progressive confronté aux sauvegardes de la nuit. |
| Journal d’audit | 30 jours d’actions du plugin d’audit de Xen Orchestra, ou du journal des tâches de XO quand le plugin n’a aucun enregistrement ; actions sensibles et échecs ; mots de passe et jetons masqués. |
| Merlin Advice | Score de santé, calculs prioritaires, recommandations et catalogue des indicateurs. |
| Documentation | Guide d’utilisation intégré, dans les deux langues. |

Quand un événement concerne un onglet, un faisceau suivi d’une traînée d’étoiles part de l’orbe vers cet onglet ; sur les autres vues, l’onglet s’illumine, et un point de la couleur du changement le plus grave y reste jusqu’à ce qu’on l’ouvre. Couleurs : bleu pour une opération courante, orange pour un avertissement, rouge pour un incident critique, vert pour une résolution.

| Merlin Advice                                                                                            | Réseau                                                                                               | Alertes                                                                             |
| -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| ![Merlin Advice : score de santé, calcul N−1 et recommandations](docs/assets/cockpit-merlin-advice-fr.jpg) | ![Réseau : trafic par réseau sur 24 heures et interfaces physiques](docs/assets/cockpit-network-fr.jpg) | ![Alertes : alertes actives, détail et historique](docs/assets/cockpit-alerts-fr.jpg) |

*Captures de la démonstration, avec des données fictives.*

## Merlin Advice

- **Score de santé.** 25 contrôles pondérés dans huit domaines : disponibilité, sauvegarde, stockage, sécurité, performances, réseau, VM et optimisation. Un contrôle pèse 10 (critique), 5 (majeur) ou 2 (mineur) ; chaque domaine a sa pondération dans le score global (disponibilité et sauvegarde 20 %, stockage et sécurité 15 %, performances et réseau 10 %, VM et optimisation 5 %). Les anomalies critiques sont nommées sur la carte du score, quel que soit le score.
- **Historique du score.** Le collecteur recalcule le score à chaque mesure et l’enregistre ; la carte du score trace sa courbe sur 30 jours.
- **Calculs prioritaires.** Capacité N−1 par pool, consolidation CPU, redimensionnement d’après le CPU mesuré, saturation prévue des SR, couverture des sauvegardes, ancienneté des instantanés, et projection de capacité à 3, 6, 12 et 24 mois.
- **Recommandations.** Chaque contrôle en échec qui appelle une action devient une recommandation : le constat, le calcul détaillé, l’action conseillée et un lien vers l’onglet concerné.
- **Catalogue.** 271 indicateurs avec leur formule, leur type et leur valeur. Une valeur est calculée, marquée *historique insuffisant* (elle se remplit avec le temps), ou marquée *non disponible* quand l’API de Xen Orchestra ne fournit pas la donnée ou qu’il s’agit d’un seuil ou d’une règle.

## Fonctionnement

```mermaid
flowchart LR
  XO["Xen Orchestra<br/>API REST /rest/v0"] -- "inventaire, événements,<br/>statistiques, sauvegardes, audit" --> C["Collecteur<br/>Node.js"]
  C <--> DB[("SQLite<br/>historique")]
  C -- "page et mises à jour en direct" --> B["Navigateur<br/>Merlin Cockpit"]
```

Le collecteur s’authentifie avec le jeton d’un compte Xen Orchestra en lecture seule. À part l’abonnement au flux d’événements de XO, il n’envoie que des requêtes de lecture.

| Données | Source dans Xen Orchestra | Rafraîchissement |
| --- | --- | --- |
| Inventaire : pools, hôtes, VM, SR, VDI, réseaux, cartes réseau | API REST `/rest/v0` | lecture complète toutes les 15 min, tenue à jour par les événements |
| Événements (topologie, activité) | Flux d’événements de l’API REST `/rest/v0/events` | temps réel |
| CPU, mémoire, réseau, disques | Statistiques des hôtes et des VM | toutes les 5 min (moyennes sur 5 min pour les VM) |
| Sauvegardes | Jobs, journaux d’exécution, restaurations, dépôts de sauvegarde | chaque minute |
| Alertes | Alarmes et messages XCP-ng, règles Merlin | chaque minute |
| Journal d’audit | Plugin d’audit, à défaut le journal des tâches | chaque minute |
| Mises à jour | Correctifs XCP-ng manquants par hôte | toutes les 30 min |

Les mesures sont enregistrées dans SQLite : 35 jours de mesures détaillées (7 jours pour le détail par VM), et les moyennes journalières au-delà. Le collecteur sert la page du cockpit avec l’état courant déjà intégré, puis pousse les changements au navigateur (Server-Sent Events).

## Prérequis

- **Node.js 22.13 ou plus récent**, ou **Docker**. Le collecteur utilise le module intégré `node:sqlite` et n’a aucune dépendance npm ; l’image Docker contient Node.js.
- **Xen Orchestra avec son API REST** (`/rest/v0`) et le jeton d’un compte en lecture seule. `npm run check` indique ce que votre instance expose.
- **Un navigateur récent.**
- **Python 3**, uniquement pour régénérer la page après une modification de ses sources.

## Démarrage

### Essayer sans Xen Orchestra

Ouvrez `index.html` dans un navigateur : le cockpit fonctionne avec des données fictives.

Ou lancez le collecteur sur un Xen Orchestra simulé, où des VM démarrent et migrent, des instantanés sont pris, des SR se remplissent et des liens réseau tombent :

```bash
cd collector && npm run demo
```

Le cockpit de démonstration est servi sur http://127.0.0.1:8780/.

### Brancher votre Xen Orchestra

1. Dans Xen Orchestra, créez un compte en lecture seule et son jeton :

   ```bash
   xo-cli create-token <adresse-xo> <compte>
   ```

2. Copiez `collector/.env.example` en `collector/.env`, puis renseignez `XO_URL` et `XO_TOKEN`. Ce fichier contient le jeton : ne le partagez jamais et ne le publiez pas (il figure dans `collector/.gitignore`).
3. Si Xen Orchestra utilise un certificat auto-signé ou une autorité de certification interne, indiquez son fichier PEM dans `XO_CA_FILE`. `XO_TLS_INSECURE=1` désactive la vérification du certificat ; réservez-le aux instances de test.
4. Vérifiez la connexion. Le diagnostic contrôle le jeton, les collections, les statistiques et le flux d’événements, sans jamais afficher le jeton :

   ```bash
   cd collector && npm run check
   ```

5. Démarrez le collecteur, puis ouvrez http://127.0.0.1:8780/ sur le serveur, ou http://&lt;adresse-du-serveur&gt;:8780/ depuis un autre poste :

   ```bash
   cd collector && npm start
   ```

Les graphes se remplissent au fil des mesures : les premiers points après deux mesures, la vue 6 heures de l’activité des VM après 6 heures, les tendances et percentiles après 3 à 30 jours.

### Avec Docker

L’image contient le collecteur et la page du cockpit. Les réglages viennent de `collector/.env`, qui n’entre jamais dans l’image.

1. Préparez `collector/.env` comme aux étapes 1 à 3 ci-dessus.
2. Construisez l’image, vérifiez la connexion, puis démarrez le cockpit :

   ```bash
   docker compose build
   ```

   ```bash
   docker compose run --rm merlin-cockpit node src/check.js
   ```

   ```bash
   docker compose up -d
   ```

3. Ouvrez http://&lt;adresse-du-serveur&gt;:8780/ depuis un poste, ou http://127.0.0.1:8780/ sur le serveur lui-même.

- `compose.yaml` fixe `HOST`, `PORT`, `DB_FILE` et `PAGE_FILE` dans le conteneur. Le cockpit est publié sur le port 8780 de toutes les interfaces du serveur, pour être consulté depuis les postes du réseau : protégez l’accès avec `UI_USER` et `UI_PASSWORD` dans `collector/.env`, et servez-le en HTTPS (voir plus bas). Pour le limiter au serveur lui-même, remplacez la ligne `ports` par `127.0.0.1:8780:8780`.
- L’historique est gardé dans le volume `merlin-data`.
- Pour l’autorité de certification interne de Xen Orchestra, placez son fichier PEM dans `collector/certs/`, décommentez le volume `certs` dans `compose.yaml` et indiquez `XO_CA_FILE=certs/<fichier>.pem` dans `collector/.env`.
- Docker signale le conteneur en bonne santé quand le collecteur est prêt et connecté à Xen Orchestra.
- Démonstration sans Xen Orchestra : `docker compose --profile demo up merlin-demo`.
- Sous macOS, quand le dépôt se trouve sur un disque externe formaté en exFAT ou FAT, `docker compose build` échoue sur les fichiers `._*` que macOS y crée. Construisez alors l’image avec `sh scripts/docker-build.sh`, puis lancez `docker compose up -d`.

### Servir le cockpit en HTTPS

Indiquez le certificat et la clé privée du cockpit (fichiers PEM, chemins relatifs à `collector/`) dans `collector/.env` :

```
UI_TLS_CERT=certs/cockpit.crt
UI_TLS_KEY=certs/cockpit.key
```

- Utilisez un certificat émis par l’autorité de certification de l’organisation, qui couvre le nom ou l’adresse que les postes saisissent pour joindre le cockpit : les navigateurs l’acceptent alors sans avertissement.
- Quand les fichiers changent (renouvellement), le collecteur les recharge dans la minute, sans redémarrer. Si les nouveaux fichiers sont invalides, il continue de servir le certificat en cours et l’indique dans son journal.
- TLS 1.3 est exigé par défaut. `UI_TLS_MIN_VERSION=1.2` accepte TLS 1.2 pour un ancien navigateur ou un écran mural qui ne connaît pas 1.3.
- Avec Docker, placez les deux fichiers dans `collector/certs/` et décommentez le volume `certs` dans `compose.yaml` ; la clé doit être lisible par l’utilisateur du conteneur (uid 1000).
- Pour un essai, un certificat auto-signé (les navigateurs afficheront un avertissement) :

  ```bash
  openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 365 -subj "/CN=cockpit.exemple.lan" -addext "subjectAltName=DNS:cockpit.exemple.lan,IP:192.0.2.10" -keyout collector/certs/cockpit.key -out collector/certs/cockpit.crt
  ```

## Réglages

Les réglages sont lus dans `collector/.env` ; les variables d’environnement l’emportent sur le fichier, et `MC_ENV_FILE` désigne un autre fichier. `collector/.env.example` documente chaque réglage.

| Réglage | Par défaut | Rôle |
| --- | --- | --- |
| `XO_URL` | | Adresse de Xen Orchestra, par exemple `https://xo.exemple.lan` |
| `XO_TOKEN` | | Jeton d’un compte en lecture seule |
| `XO_USER`, `XO_PASSWORD` | | À la place d’un jeton |
| `XO_LABEL` | adresse de XO | Nom affiché en haut du cockpit et sous l’orbe |
| `XO_CA_FILE` | | Certificat PEM à approuver pour Xen Orchestra |
| `XO_TLS_INSECURE` | désactivé | Désactive la vérification du certificat (instances de test seulement) |
| `HOST` | `0.0.0.0` | Adresse d’écoute : toutes les interfaces, pour que les postes du réseau consultent le cockpit ; `127.0.0.1` le limite à la machine locale |
| `PORT` | `8780` | Port d’écoute |
| `UI_USER`, `UI_PASSWORD` | | Protège le cockpit par un identifiant et un mot de passe |
| `UI_TLS_CERT`, `UI_TLS_KEY` | | Certificat et clé privée (PEM) pour servir le cockpit en HTTPS |
| `UI_TLS_MIN_VERSION` | `1.3` | Version minimale de TLS ; `1.2` pour un ancien navigateur ou écran mural |
| `SAMPLE_SECONDS` | `300` | Intervalle entre deux mesures |
| `REFRESH_SECONDS` | `900` | Relecture complète de l’inventaire |
| `BACKUP_SECONDS` | `60` | Sauvegardes, alertes et journal d’audit |
| `UPDATES_SECONDS` | `1800` | Correctifs manquants |
| `BACKUP_RPO_HOURS` | `26` | Une VM est hors RPO après ce délai sans sauvegarde réussie |
| `HISTORY_DAYS` | `35` | Conservation des mesures détaillées |
| `VM_HISTORY_DAYS` | `7` | Conservation des mesures détaillées par VM |
| `ACTIVITY_DAYS` | `90` | Conservation du fil d’activité et des alertes résolues |
| `SR_WARN_PCT`, `SR_CRIT_PCT` | `80`, `90` | Seuils d’occupation des SR |
| `SNAPSHOT_OLD_DAYS` | `30` | Âge d’un instantané ancien |
| `VM_STATS` | `1` | Statistiques par VM ; `0` désactive les graphes d’activité des VM et le redimensionnement |
| `DB_FILE` | `data/merlin.db` | Base d’historique, relative à `collector/` |
| `PAGE_FILE` | `../index.html` | Page servie par le collecteur |

## API HTTP

| Requête | Réponse |
| --- | --- |
| `GET /` | La page du cockpit avec l’état courant |
| `GET /api/state` | État complet, en JSON |
| `GET /api/stream` | Server-Sent Events : activité, mesures, état de la connexion |
| `GET /api/health` | `200` quand le collecteur est prêt et connecté à XO, `503` sinon |
| `GET /api/vms/{id}/series?h=6` | Graphes d’activité d’une VM sur 6, 24 ou 168 heures |
| `POST /api/alerts/ack` | Acquitte une alerte dans le collecteur (exige l’en-tête `x-merlin`) |

## Sécurité et confidentialité

- **Lecture seule.** Rien n’est modifié dans Xen Orchestra ni dans les pools. L’acquittement d’une alerte et le choix de l’heure du plan de mise à jour restent internes au cockpit.
- **Le jeton reste sur le serveur.** Il est rangé dans `collector/.env`, n’est jamais transmis au navigateur ni écrit dans les journaux.
- **Secrets masqués.** Les mots de passe et jetons présents dans les journaux d’audit et de tâches sont masqués avant d’arriver dans la page. Les adresses des dépôts de sauvegarde, qui peuvent contenir des identifiants, ne sont jamais lues.
- **Ouvert à votre réseau : protégez-le.** Le cockpit écoute sur toutes les interfaces, port 8780, pour être consulté depuis les postes de l’équipe. Définissez `UI_USER` et `UI_PASSWORD`, et servez le cockpit en HTTPS, directement avec `UI_TLS_CERT` et `UI_TLS_KEY` ou derrière un proxy HTTPS : en HTTP simple, le mot de passe et les données circuleraient en clair sur le réseau. Le collecteur le signale au démarrage quand le cockpit est ouvert au réseau sans mot de passe ou sans HTTPS. `HOST=127.0.0.1` limite le cockpit à la machine locale.
- **Affichage anonymisé.** Le bouton *Anonymiser* masque à l’écran noms, adresses et utilisateurs, pour les démonstrations et les captures destinées au support. Il ne change que l’affichage : le code source de la page et l’API du collecteur contiennent toujours les données réelles ; partagez des captures, pas la page.
- **Vos données restent chez vous.** L’historique est un fichier SQLite dans `collector/data/`. Le collecteur ne parle qu’à votre Xen Orchestra. La page charge les polices Inter et JetBrains Mono depuis Google Fonts ; sans accès à Internet, elle utilise les polices du système.

## Limites

- Les indicateurs fondés sur l’historique demandent du temps : 3 jours pour les tendances, 7 pour les percentiles, 30 pour les VM arrêtées durablement.
- Certains indicateurs du catalogue restent non disponibles parce que l’API de Xen Orchestra ne fournit pas la donnée (volume des instantanés, compression, erreurs réseau, chiffrement…).
- La mémoire utilisée dans une VM n’est mesurée que si ses outils invité sont installés.
- La chaîne d’intégrité du journal d’audit demande le plugin d’audit de Xen Orchestra, avec l’enregistrement activé.
- Le thème, la langue et la rotation sont mémorisés par navigateur, pas par compte.

## Organisation du projet et développement

Cette partie s’adresse aux mainteneurs : modifier le logiciel nécessite l’accord écrit de Selceon (voir [Licence](#licence)).

| Chemin | Rôle |
| --- | --- |
| `index.html` | Page bilingue générée : celle qu’on ouvre, publie et sert. Ne pas la modifier à la main. |
| `src/cockpit-fr.html` | Source de la page (français). |
| `src/doc-en.html` | Onglet Documentation en anglais. |
| `scripts/i18n_en.py` | Traductions anglaises de l’interface. |
| `scripts/build_bundle.py` | Régénère `index.html` à partir de `src/`. |
| `collector/` | Le collecteur : client Xen Orchestra, historique, calculs, serveur web. |
| `collector/test/` | Tests unitaires et d’intégration, avec un Xen Orchestra simulé. |
| `Dockerfile`, `compose.yaml` | Image Docker et services Compose (cockpit et démonstration). |
| `scripts/docker-build.sh` | Construit l’image Docker sans les fichiers `._*` de macOS. |
| `docs/` | Site web de présentation. |

Après une modification dans `src/` ou `scripts/i18n_en.py`, régénérez la page. Le script liste les textes encore en français dans la version anglaise :

```bash
python3 scripts/build_bundle.py
```

Lancez les tests (ceux du HTTPS créent des certificats temporaires avec `openssl`) :

```bash
cd collector && npm test
```

## Site web

`docs/` contient un site de présentation statique, en français (`docs/index.html`) et en anglais (`docs/en/index.html`). Pour le publier avec GitHub Pages : *Settings → Pages → Deploy from a branch*, branche `main`, dossier `/docs`.

## Licence

Merlin Cockpit est distribué sous la [licence d’utilisation de Merlin Cockpit](LICENSE). Son installation et son utilisation sont gratuites, à titre personnel ou professionnel, y compris en entreprise, pour superviser les infrastructures que vous exploitez vous-même.

L’accord écrit de Selceon est nécessaire pour modifier ou redistribuer le logiciel, le proposer comme service hébergé, ou l’utiliser pour le compte de tiers, par exemple en tant qu’infogérant pour vos clients.

## Marques

Merlin Cockpit est un produit Selceon. XCP-ng, Xen Orchestra et Vates sont des marques de Vates. Selceon n’est pas affilié à Vates.
