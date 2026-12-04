### Schéma de la topologie réseau

```text
                             [ INTERNET ]
                                   |
                         (Tunnel OpenVPN / PKI)
                                   |
                                   v
            +---------------------------------------------+
            | Hôte Physique Hetzner (Debian 12 / Proxmox) |
            |   - Accès SSH durci (clé, pas de root/mdp,   |
            |     Fail2ban)                               |
            +----------------------+----------------------+
                                   |
                        [ WAN / vmbr0 ] (10.0.0.0/24)
                        [ Accès pfSense / vmbr1 ] (IP 10.0.0.2)
                                   |
                                   v
            +---------------------------------------------+
            |          Pare-feu pfSense (Default Deny)    |
            |       + Suricata (IDS/IPS en coupure)        |
            +---+---------------+---------------+-----+---+
                |               |               |     |
    (DMZ)       |   (Applicatif)|  (Management) |     | (IoT)
   vmbr2        |    vmbr3      |     vmbr4     |     | vmbr5
 10.10.1.0/24   | 10.10.2.0/24  | 10.10.3.0/24  |     | 10.10.4.0/24
                |               |               |     | ou 10.10.5.0/24
                v               v               v     v
      +-----------------+ +-------------+ +-------------+ +--------------+
      |       DMZ       | | APPLICATIF  | | MANAGEMENT  | |     IoT      |
      |                 | |             | |             | |              |
      | - Keepalived    | | - ECO-APP   | | - ECO-SEC   | | - Mosquitto  |
      |   (VIP          | |   (Web/API, | |   (Wazuh    | |   (Broker    |
      |   10.10.1.100)  | |   port 3000)| |   SIEM/HIDS,| |   MQTT)      |
      | - HAProxy       | | - ECO-DB    | |   FIM, MITRE| | - Simulateur |
      |   (LB 80/443)   | |   (PostgreSQL| |   + Virus-  | |   capteurs   |
      | - Nginx +       | |   maître,   | |   Total)    | | - Script     |
      |   ModSecurity   | |   port 5432)| | - ECO-MON   | |   ingestion  |
      |   (WAF OWASP)   | | - ECO-DB-02 | |   (Prometheus| |   vers DB    |
      | - Squid (proxy  | |   (réplica / | |   Grafana,  | |              |
      |   sortant)      | |   Patroni)  | |   ELK Stack)| +------+-------+
      | - etcd          | | - Redis     | |             |        |
      +--------+--------+ +------+------+ +------+------+        |
               |                 |               |               |
               +-----------------+---------------+---------------+
                                 |
                   (Filtrage strict inter-zones
                    et supervision centralisée)
