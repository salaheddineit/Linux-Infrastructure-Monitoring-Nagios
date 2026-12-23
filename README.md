# Linux Infrastructure Monitoring – Nagios Core

Installation et configuration de **Nagios Core** sous **Fedora 44** pour superviser des machines et services réseau, détecter les pannes et suivre leur rétablissement depuis une interface Web.

## Environnement

| Composant | Description |
|---|---|
| OS | Fedora 44 |
| Hyperviseur | VMware Workstation |
| Supervision | Nagios Core 4.5.14 + Nagios Plugins |
| Serveur Web | Apache HTTP Server |
| Réseau | VMnet2 (Host-only) – 192.168.10.0/24 |

| Machine | Rôle | Adresse IP |
|---|---|---|
| SRV1 | Serveur Nagios | 192.168.10.10 |
| CLIENT1 | Machine supervisée | 192.168.10.30 |
| SRV2 | Machine supplémentaire (facultative) | 192.168.10.20 |

## 1. Installation

```bash
sudo dnf install -y nagios nagios-httpd nagios-plugins-all httpd httpd-tools
```

![Installation de Nagios](screenshots/01-nagios-installation.png)

## 2. Configuration initiale

```bash
# Vérifier la configuration
sudo nagios -v /etc/nagios/nagios.cfg

# Créer le compte Web
sudo htpasswd -c /etc/nagios/passwd nagiosadmin

# Autoriser HTTP dans le pare-feu
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

# Activer et démarrer les services
sudo systemctl enable --now nagios httpd
```

![Validation de la configuration](screenshots/02-nagios-configuration-validation.png)
![Service Nagios](screenshots/03-nagios-service.png)
![Service Apache](screenshots/03-httpd-service.png)

Interface Web : `http://192.168.10.10/nagios/`

![Interface Web Nagios](screenshots/04-nagios-web-interface.png)

## 3. Supervision des hôtes et services

Les hôtes sont définis dans `/etc/nagios/objects/client1.cfg` et `srv1.cfg`, déclarés dans `nagios.cfg`, avec deux commandes personnalisées :

- `lab_ping` : disponibilité réseau (`check_ping`)
- `lab_tcp` : accessibilité d'un port TCP (`check_tcp`)

| Hôte | Services |
|---|---|
| CLIENT1 | PING, SSH (TCP 22) |
| SRV1 | HTTP (TCP 80) |
| localhost | Vérifications locales par défaut (charge, disque, swap, processus, etc.) |

Après chaque modification :

```bash
sudo nagios -v /etc/nagios/nagios.cfg
sudo systemctl restart nagios
```

![Configuration des hôtes et services](screenshots/06-nagios-hosts-services-configuration.png)
![Hôtes et services supervisés](screenshots/05-nagios-hosts-and-services.png)

## 4. Tests des plugins

```bash
cd /usr/lib64/nagios/plugins
./check_ping -H 192.168.10.30 -w 100.0,20% -c 500.0,60% -p 5
./check_tcp -H 192.168.10.30 -p 22
./check_tcp -H 192.168.10.10 -p 80
```

![Tests des plugins](screenshots/07-nagios-plugin-tests.png)

## 5. Simulation de pannes

### SSH (CLIENT1)

```bash
sudo systemctl stop sshd    # le service passe à CRITICAL
sudo systemctl start sshd   # le service revient à OK
```

![Panne SSH](screenshots/08-nagios-ssh-failure-detection.png)
![Rétablissement SSH](screenshots/09-nagios-ssh-recovery.png)

### HTTP (SRV1)

L'indisponibilité du port 80 est détectée et enregistrée comme CRITICAL dans les journaux.

![Panne HTTP](screenshots/11-nagios-http-critical.png)

## 6. Journaux

```bash
sudo journalctl -u nagios -n 30 --no-pager
sudo tail -f /var/log/nagios/nagios.log
```

![Journaux Nagios](screenshots/10-nagios-logs.png)

## États Nagios

| État | Signification |
|---|---|
| OK | Fonctionnement normal |
| WARNING | Seuil d'avertissement atteint |
| CRITICAL | Service indisponible ou seuil critique atteint |
| UNKNOWN | État indéterminé |

Un état **SOFT** est en cours de confirmation, un état **HARD** est confirmé.

## Compétences développées

- Installation et configuration de Nagios Core sous Fedora
- Administration des services avec `systemctl`
- Configuration d'Apache et de `firewalld`
- Définition d'hôtes, de services et de commandes
- Supervision ICMP et TCP
- Analyse des journaux et dépannage

## Auteur

**Salaheddine** – Infrastructure Digitale, OFPPT
