# EcoTrack — Système Intelligent de Gestion des Déchets Urbains

[![Statut du projet](https://img.shields.io/badge/Statut-Projet%20Fil%20Rouge%20%2F%20RNCP%20Niveau%207-blue)](#)
[![Formation](https://img.shields.io/badge/INGETIS-Mast%C3%A8re%201%20Cybers%C3%A9curit%C3%A9%20%26%20R%C3%A9seaux-0A66C2)](#)
[![Licence](https://img.shields.io/badge/Stack-100%25%20Open--Source-green)](#)
[![Conformité](https://img.shields.io/badge/Conformit%C3%A9-ANSSI%20%7C%20RGPD%20%7C%20NIS2%20%7C%20OWASP-critical)](#)

**EcoTrack** est une plateforme intelligente et sécurisée de supervision et de gestion des déchets urbains, conçue et déployée dans le cadre d'un projet fil rouge académique à visée professionnelle (**INGETIS — EASRSI RNCP38823, Mastère 1 Cybersécurité et Réseaux**, promotion 2025–2026).

En combinant l'Internet des Objets (**IoT**), une architecture réseau segmentée en couches, un moteur de supervision multi-dimensions (**SOC / métrologie / logs**) et une approche **Security by Design** / **Zero Trust**, EcoTrack vise à moderniser la collecte des déchets urbains (réduction estimée de **20 % à 30 %** des coûts d'exploitation directs dès les premières phases, et **25 % à 40 %** sur trois ans, pour une capacité dimensionnée jusqu'à **180 millions de mesures annuelles** et une agglomération de **500 000 habitants**).

---

## Table des matières

- [Contexte et problématique](#contexte-et-problématique)
- [Architecture technique et segmentation](#architecture-technique-et-segmentation)
- [Stack technologique](#stack-technologique)
- [Flux critiques (modélisation BPMN & data flows)](#flux-critiques-modélisation-bpmn--data-flows)
- [Cybersécurité, modélisation STRIDE et conformité](#cybersécurité-modélisation-stride-et-conformité)
- [Haute disponibilité, résilience et PCA/PRA](#haute-disponibilité-résilience-et-pcapra)
- [Scripts et automatisation](#scripts-et-automatisation)
- [Limites identifiées et perspectives d'évolution](#limites-identifiées-et-perspectives-dévolution)
- [Auteurs et cadre académique](#auteurs-et-cadre-académique)

---

## Contexte et problématique

Les tournées traditionnelles de ramassage des déchets urbains reposent souvent sur des plannings fixes manquant de visibilité temps réel, entraînant des passages inutiles sur des conteneurs peu remplis, des débordements ponctuels, des surcoûts financiers (carburant, maintenance, heures supplémentaires), un impact environnemental évitable et une exposition accrue aux cybermenaces lorsque des objets connectés sont intégrés sans gouvernance.

**EcoTrack** répond à ces enjeux à travers quatre axes structurants :
* **Connectivité IoT** : collecte de mesures terrain (niveau de remplissage, température, poids, humidité, batterie, quantité) via un broker MQTT et cartographie en quasi-temps réel (latence d'ingestion visée < 2 secondes).
* **Sécurité native (Zero Trust & Défense en profondeur)** : cloisonnement réseau strict, chiffrement des flux, durcissement système (OS Hardening), supervision centralisée et conformité aux référentiels en vigueur.
* **Optimisation logistique** : planification dynamique des tournées (notamment via une approche de type TSP sous contraintes géospatiales) ciblant les conteneurs atteignant un seuil critique.
* **Pilotage par la donnée et numérique responsable** : tableaux de bord décisionnels, mutualisation sur hyperviseur (Proxmox VE sur serveur dédié Hetzner) et recours exclusif à des briques open-source pour maîtriser l'empreinte matérielle et les coûts de licence.

---

## Architecture technique et segmentation

L'infrastructure est déployée sur un serveur physique dédié hébergé chez **Hetzner** sous **Debian 12** avec l'hyperviseur **Proxmox VE**, structurée en zones réseau étanches via des ponts virtuels (`vmbr0` à `vmbr5`) et orchestrée par le pare-feu **pfSense** selon une politique **Default Deny**.

| Zone / Segment | Pont / Réseau (selon schémas & specs) | Rôle & composants clés | Politique / Contrôle |
| :--- | :--- | :--- | :--- |
| **WAN** | `vmbr0` (`10.0.0.0/24`, passerelle `10.0.0.2`) | Accès Internet / opérateur, filtrage périmétrique **pfSense**, **Suricata** (IDS/IPS), terminaison **OpenVPN** (hôte/passerelle) | Entrée unique filtrée ; aucun accès d'administration direct exposé |
| **DMZ** | `vmbr2` (`10.10.1.0/24`, VIP Keepalived `10.10.1.100`) | **HAProxy** (répartition de charge), **Nginx + ModSecurity** (WAF / OWASP CRS), **Squid** (forward proxy sortant), cluster **etcd** | Rupture protocolaire, haute disponibilité et filtrage applicatif/sortant |
| **APPLICATIF** | `vmbr3` (`10.10.2.0/24`) | Application web / API (**ECO-APP**), cluster **PostgreSQL** (**ECO-DB** / **ECO-DB-02** avec Patroni), cache **Redis** | Isolé d'Internet ; flux restreints depuis DMZ/IoT et vers Proxy/Management |
| **MANAGEMENT** | `vmbr4` (`10.10.3.0/24`) | **Wazuh** SIEM/HIDS (**ECO-SEC**), **Prometheus** & **Grafana** (**ECO-MON**), **ELK Stack** (**Elasticsearch**, **Kibana**, **Filebeat**) | Zone la plus restreinte ; accès via tunnel OpenVPN + authentification par clé |
| **IoT** | `vmbr5` (`10.10.4.0/24` / `10.10.5.0/24`) | Broker **Mosquitto** (MQTT), simulateurs de capteurs et scripts d'ingestion vers PostgreSQL | Réseau isolé ; accès limité au broker et à l'ingestion contrôlée |

---

## Stack technologique

* **Virtualisation & OS** : Serveur dédié Hetzner, Debian 12, Proxmox VE.
* **Périmètre, Réseau & Accès** : pfSense (ACL, NAT, filtrage inter-zones), Suricata (IDS/IPS mode inline), OpenVPN (PKI EasyRSA, certificats clients nominatifs, CRL), Fail2ban.
* **Load Balancing, Proxy & WAF** : HAProxy, Keepalived (VIP), Nginx, ModSecurity (OWASP Core Rule Set), Squid.
* **Données & Cache** : PostgreSQL (avec Patroni / réplication), Redis.
* **Messagerie IoT** : Eclipse Mosquitto (MQTT).
* **Supervision, Logs & SOC** : Wazuh (SIEM / HIDS / FIM / MITRE ATT&CK + intégration Threat Intelligence VirusTotal), Node Exporter + Prometheus + Grafana, ELK Stack (Elasticsearch, Kibana, Filebeat).

---

## Flux critiques (modélisation BPMN & data flows)

Trois processus majeurs ont été modélisés en **BPMN 2.0** :

1. **Remontée IoT vers Applicatif** : génération des mesures (`capteur_simulation.py`), publication sur le broker **Mosquitto MQTT**, consommation continue par un script d'abonnement/ingestion (`mqtt_vers_db.py`), insertion dans **PostgreSQL** et restitution sur l'interface web **EcoTrack**.
2. **Remontée Applicatif vers Management (Monitoring)** : exposition des métriques système via **Node Exporter**, collecte périodique (*scraping*) par **Prometheus** vers sa base temporelle (TSDB), puis visualisation et alerting via **Grafana**.
3. **Remontée Événements vers Wazuh (SIEM)** : collecte locale des journaux système, authentification, intégrité des fichiers (**FIM**) et alertes **Suricata** par les agents **Wazuh**, transmission vers le serveur central **Wazuh**, corrélation (**MITRE ATT&CK**), enrichissement **VirusTotal** et indexation/visualisation dans **Elasticsearch / Kibana**.

---

## Cybersécurité, modélisation STRIDE et conformité

### Modélisation des menaces (STRIDE)
L'analyse STRIDE couvre l'ensemble des frontières de confiance (WAN, OpenVPN/SSH, DMZ, Applicatif, Management, IoT) face à trois profils d'attaquants (externe opportuniste, externe avancé, interne ou compromission d'accès), avec une attention particulière portée sur :
* **Spoofing (SSH / OpenVPN)** : port SSH personnalisé, authentification par clé cryptographique (interdiction de l'authentification par mot de passe et du login `root` direct), **Fail2ban** (bannissement après 3 échecs) et certificats **OpenVPN** individuels et révocables.
* **Tampering (Données IoT / MQTT)** : isolation réseau dédiée, règles strictes **pfSense** et authentification sur le broker **Mosquitto**.
* **Repudiation (Actions d'administration)** : centralisation et corrélation des journaux dans **Wazuh / Elasticsearch** et supervision **Grafana**.
* **Information Disclosure / Injection & OWASP Top 10** : reverse proxy **Nginx** + WAF **ModSecurity** (OWASP CRS), requêtes préparées/paramétrées, chiffrement des flux (**TLS 1.3** sur les périmètres configurés), hachage des mots de passe (**bcrypt**) et jetons **JWT**.
* **Denial of Service (DMZ / VIP)** : signatures DoS/DDoS **Suricata**, *rate-limiting* / limites de connexions **HAProxy** et bascule de VIP via **Keepalived**.
* **Elevation of Privilege (Patroni / etcd)** : isolation des flux inter-zones via **pfSense**, écoute restreinte et sécurisation des échanges du cluster de consensus.

### Référentiels et conformité
La démarche s'appuie sur le **RGPD** (*Privacy by Design*, minimisation, chiffrement, traçabilité, droit à l'effacement), la directive **NIS2**, le **Guide d'hygiène informatique de l'ANSSI**, le **NIST CSF**, l'**OWASP Top 10**, des principes inspirés d'**ISO/IEC 27001** et de **PCI-DSS**.

---

## Haute disponibilité, résilience et PCA/PRA

* **Disponibilité et redondance** : objectif cible de disponibilité de **99,5 %** (< 44 h d'indisponibilité/an), avec **RTO < 4 heures** et **RPO < 1 heure**, appuyé sur la haute disponibilité en DMZ (**HAProxy** + **Keepalived**) et la réplication de **PostgreSQL**.
* **Sauvegardes** : stratégie de sauvegarde automatisée de type **3-2-1** (3 copies, 2 supports différents, 1 copie hors-ligne) décrite dans le cadre du plan de continuité/reprise.

---

## Scripts et automatisation

Le dépôt de code regroupe notamment les briques d'automatisation et de simulation :
* **Simulateur IoT (MQTT Publisher)** : génération de valeurs de télémétrie environnementale et publication vers le broker **Mosquitto**.
* **Ingestion MQTT vers PostgreSQL (MQTT Subscriber)** : abonnement continu aux topics MQTT et insertion en base **PostgreSQL**.
* **Audit de sécurité SSH et génération de rapport** : vérification automatisée des règles de durcissement (interdiction de l'accès direct `root`, authentification par clé, état de **Fail2ban**) et production d'un rapport Markdown de conformité.

> Dépôt de code : `https://github.com/kouame-wilfried/Ecotrack-Cyber-Mastere1-Ingetis-Paris.git`

---

## Limites identifiées et perspectives d'évolution

Le dossier met en évidence plusieurs axes d'amélioration pour un passage en production industrielle et une trajectoire vers **ISO/IEC 27001:2022** :
* **Certificats & PKI** : remplacer les certificats auto-signés de laboratoire par une autorité reconnue / automatisée (ex. Let's Encrypt / ACME) et faire évoluer la révocation vers **OCSP** si nécessaire.
* **Chiffrement interne & IoT** : renforcer le chiffrement de bout en bout des flux internes inter-VM et étendre l'authentification des capteurs MQTT vers **mTLS**.
* **Sauvegardes & MFA** : industrialiser et tester régulièrement les sauvegardes automatisées externalisées de la base, et ajouter un second facteur d'authentification (**MFA** TOTP / FIDO2) sur les accès d'administration et du VPN.
* **Gouvernance & tests** : formaliser une **PSSI** complète, automatiser la gestion des vulnérabilités (CVE) et réaliser des audits / tests d'intrusion (*pentests*) externes réguliers.

---

## Auteurs et cadre académique

* **Candidat** : **KOUAME WILFRIED** — Spécialité Cybersécurité et Réseaux (Mastère 1, promotion 2025–2026)
* **Équipe projet** : travail réalisé en équipe de cinq ingénieurs (**Abdallah**, **Boubacar**, **Wilfried**, **Terry** et **Salih**)
* **Établissement** : **INGETIS** (École d'ingénierie informatique, 62 bis rue Gay-Lussac, 75005 Paris) — Certification **EASRSI (RNCP38823)**, Niveau 7
* **Usage** : document académique / projet fil rouge (Blocs 1 & 2 — soutenances de juin 2026)
