# linux-doctor

[![CI](https://github.com/Adieali/linux-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/Adieali/linux-doctor/actions/workflows/ci.yml)

Des incidents de production Linux, à résoudre depuis ton terminal.

Chaque scénario démarre un vrai serveur Debian (systemd, nginx, cron) dans un conteneur et y reproduit un incident tiré de cas réels en entreprise : plusieurs symptômes, des fausses pistes, des contraintes de production. Tu reçois le ticket, tu diagnostiques, tu répares, puis un script vérifie le résultat. Il refuse aussi les réparations rapides qui créent un autre problème.

Le projet avance sous forme de défi : 30 incidents, publiés du 2 novembre au 1er décembre 2026. Chaque scénario explique aussi ce que la panne coûte à l'entreprise, ce qui peut mal tourner pendant l'intervention, et pourquoi la réparation proposée vaut mieux que les réflexes habituels.

## Démarrage

Prérequis : Docker et bash. Testé sous Linux et sous WSL 2 ; macOS avec Docker Desktop devrait fonctionner, sans garantie.

```bash
git clone https://github.com/Adieali/linux-doctor.git
cd linux-doctor
./doctor list
./doctor start 01    # prépare l'incident et ouvre un shell root sur le serveur
./doctor check 01    # vérifie ta réparation
./doctor stop 01     # supprime le serveur
```

`./doctor shell 01` rouvre un shell sur le serveur si tu l'as quitté avant d'avoir fini.

## Scénarios

| # | Incident | Notions |
|---|---|---|
| [01](scenarios/01-disque-plein-inexplique) | Le disque est plein, et rien ne l'explique | `df`, `du`, `lsof`, `findmnt`, unités systemd |
| [02](scenarios/02-chaque-rotation-remplit-le-disque) | Chaque rotation de logs remplit un peu plus le disque | `logrotate`, `ls -s`, `du`, `/proc`, unités systemd |
| [03](scenarios/03-cinq-secondes-pile) | Certaines requêtes prennent 5 secondes pile | `curl -w`, `strace`, `dig`, `tcpdump`, DHCP |
| [04](scenarios/04-plafonne-malgre-limits-conf) | limits.conf a été augmenté, l'appli plafonne toujours | `ulimit`, `/proc`, `ss`, unités systemd |
| [05](scenarios/05-la-base-tuee-chaque-nuit) | L'OOM killer tue la base chaque nuit | `free`, `dmesg`, `/sys/fs/cgroup`, `psql`, unités systemd |
| [06](scenarios/06-cannot-assign-aux-heures-de-pointe) | « Cannot assign requested address » aux heures de pointe | `ss`, `sysctl`, `curl`, nginx |
| [07](scenarios/07-les-gros-transferts-se-figent) | Les gros transferts se figent, les petits passent | `tcpdump`, `nft`, `ip route`, `curl` |
| [08](scenarios/08-le-disque-de-la-base-se-remplit) | Le disque de la base primaire se remplit | `df`, `psql`, `pg_lsclusters` |
| [09](scenarios/09-une-migration-fige-la-prod) | Une migration fige toute la prod | `pg_stat_activity`, `psql`, unités systemd |
| [10](scenarios/10-remaining-connection-slots-are-reserved) | « remaining connection slots are reserved » | `pg_stat_activity`, `psql`, `journalctl` |
| [11](scenarios/11-les-clients-ne-voient-pas-leurs-commandes) | Les clients ne voient pas leurs commandes | `pg_stat_replication`, `psql`, `curl`, `journalctl` |
| [12](scenarios/12-un-delete-sans-where) | Un DELETE sans WHERE, et les commandes continuent d'arriver | `psql`, `pg_createcluster`, `pg_ctlcluster`, journaux PostgreSQL |
| [13](scenarios/13-la-sauvegarde-ne-se-restaure-pas) | La sauvegarde existe mais ne se restaure pas | `tar`, `pg_ctl`, `psql`, `journalctl` |
| [14](scenarios/14-redis-refuse-les-ecritures) | Redis refuse les écritures | `redis-cli`, `journalctl`, `/sys/fs/cgroup`, unités systemd |
| [15](scenarios/15-les-partenaires-ne-passent-plus) | Le certificat est valide, les partenaires ne passent plus | `openssl s_client`, `openssl x509`, `curl -v`, nginx |
| [16](scenarios/16-repond-a-l-admin-pas-a-la-prod) | Le serveur répond au réseau d'admin, mais plus à la prod | `ip route`, `ip rule`, `tcpdump`, `sysctl`, ifupdown |
| [17](scenarios/17-une-commande-sur-trois-echoue) | Une commande sur trois échoue, et tous les serveurs sont verts | `curl`, `socat`, API runtime HAProxy, `journalctl` |
| [18](scenarios/18-deux-serveurs-ont-la-vip) | Deux serveurs ont la VIP en même temps | `ip addr`, `tcpdump`, `nft`, keepalived |
| [19](scenarios/19-la-premiere-commande-du-matin-echoue) | La première commande du matin échoue | `ss -o`, `tcpdump`, `sysctl`, `journalctl` |
| [20](scenarios/20-le-transporteur-repond-a-curl) | Le transporteur répond à curl, pas au service | `systemctl show`, `/proc/<pid>/environ`, `curl -v`, `journalctl` |
| [21](scenarios/21-le-nom-resout-vers-le-mauvais-serveur) | Le nom résout vers le mauvais serveur | `getent`, `dig`, `/etc/nsswitch.conf`, `/etc/resolv.conf` |
| [22](scenarios/22-le-serveur-ne-redemarre-plus) | Le serveur ne redémarre plus | `journalctl -b`, `findmnt`, unités systemd |
| [23](scenarios/23-le-service-tombe-seulement-au-boot) | Le service tombe seulement au boot | `journalctl -o short-precise`, `systemctl`, `ip addr`, keepalived |
| [24](scenarios/24-plus-patche-depuis-trois-mois) | Le serveur n'est plus patché depuis trois mois | `dpkg`, `apt`, unattended-upgrades |
| [25](scenarios/25-l-audit-ssh-sans-couper-le-transporteur) | L'audit SSH doit passer, sans couper le transporteur | `sshd -T`, `ssh -v`, `journalctl` |
| [26](scenarios/26-plus-personne-ne-peut-se-connecter) | Plus personne ne peut se connecter | `pam_access`, `faillock`, `journalctl`, `sshd -T` |
| [27](scenarios/27-les-erreurs-de-la-nuit-ont-disparu) | Les erreurs de la nuit ont disparu | `journalctl`, `journald.conf`, `systemctl show` |
| [28](scenarios/28-l-export-arrive-corrompu) | L'export de nuit arrive corrompu chez le partenaire | `systemctl list-timers`, cron, unités systemd |
| [29](scenarios/29-le-serveur-parle-a-une-adresse-inconnue) | Le serveur parle à une adresse inconnue | `ps`, `ss`, `/proc`, `journalctl`, `nft` |
| [30](scenarios/30-tout-est-tombe-en-meme-temps) | Tout est tombé en même temps | `df`, `du`, `lsof`, journaux PostgreSQL |

Le README de chaque scénario contient le ticket, l'impact business, les enjeux de l'intervention, des indices, la démarche commentée, la comparaison avec les autres réparations possibles et ce qu'il faut mettre en place en prod pour que l'incident ne revienne pas. Ne lis pas `break.sh` avant d'avoir joué : c'est lui qui crée la panne.

La suite du défi est dans [linux-checkup](https://github.com/Adieali/linux-checkup) : une plateforme Debian montée avec Ansible, où la section « En prod » de chaque scénario devient un réglage vérifié, une alerte Prometheus testée quand la panne peut s'annoncer, et un runbook par alerte.

## Bon à savoir

Le conteneur tourne avec `--privileged` : systemd en a besoin sous Docker, et les scénarios montent des systèmes de fichiers. C'est un labo, lance-le sur ton poste et pas sur un serveur partagé.

Les solutions publiées sont vérifiées. À chaque push, la CI rejoue chaque scénario avec `tests/scenarios.sh` : la panne s'installe, le check doit la refuser, puis les commandes de la démarche commentée sont exécutées telles qu'elles sont écrites, et le check doit les accepter.

Licence MIT.
