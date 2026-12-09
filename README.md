# ladwein-vps

Le socle du VPS personnel, par Ansible : le compte d'administration, le pare-feu, Docker et un Caddy commun qui tient
les ports 80 et 443. Ce dépôt ne connaît aucun projet : chacun se branche sur le socle par le contrat ci-dessous, depuis
son propre dépôt.

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventories/vps playbooks/site.yml --ask-vault-pass --check --diff   # voir
ansible-playbook -i inventories/vps playbooks/site.yml --ask-vault-pass                  # appliquer
```

Les secrets vont dans `inventories/vps/group_vars/vps/vault.yml`, chiffré par ansible-vault ; le mot de passe du coffre
reste hors du dépôt. Aujourd'hui, il ne contient que `vault_netbird_setup_key`, la clé d'installation NetBird, lue
seulement au premier enregistrement de la machine.

Tout se lance depuis WSL (ou Linux), jamais depuis un dossier Windows : Ansible ignore un `ansible.cfg` placé dans un
dossier accessible en écriture à tous, ce que sont les disques Windows vus de WSL.

## Ce qui tourne dessus

![Les points d'entrée du VPS, le Caddy commun, et les conteneurs de valkn-infra, de projo et de traqueur.dev](docs/carte.svg)

Cette carte est un état des lieux, mis à jour à la main quand un projet arrive ou part : le code de ce dépôt, lui, ne
connaît toujours aucun projet.

| Dossier | Rôle |
|---|---|
| `inventories/vps/` | tout ce qui est propre à l'hôte : adresse, clés SSH, versions |
| `roles/base` | compte `deploy`, SSH par clé seulement, ufw, mises à jour de sécurité |
| `roles/docker` | Docker Engine et le plugin compose, depuis le dépôt de Docker |
| `roles/edge` | Caddy en Docker Compose, le réseau partagé `edge` et le dossier des sites |
| `roles/netbird` | l'agent NetBird : l'accès d'administration et les liaisons privées vers d'autres machines |
| `roles/fail2ban` | fail2ban : le SSH de l'hôte, et les prisons que les projets y déposent |
| `docs/` | la carte de ce qui tourne sur le VPS |

## Le contrat avec les projets

Un projet qui veut être servi sur Internet :

1. dépose un fichier `<site>.caddy` dans `/srv/edge/sites/`, qui ne décrit que ses propres domaines ;
2. branche ses conteneurs sur le réseau Docker externe `edge`, avec des noms préfixés par le projet pour éviter les
   collisions (`nora`, `projo-site`…) ;
3. recharge Caddy après tout changement de son fichier :
   `docker exec edge-caddy caddy reload --config /etc/caddy/Caddyfile`.

Un projet qui veut bannir les adresses qui forcent ses mots de passe dépose aussi son filtre dans
`/etc/fail2ban/filter.d/<projet>-*.conf` et sa prison dans `/etc/fail2ban/jail.d/<projet>.conf`, puis lance
`fail2ban-client reload`. Ses filtres lisent les journaux que son site Caddy écrit dans `/srv/edge/data/`. Comme Caddy
tourne dans Docker, la prison bannit dans la chaîne `DOCKER-USER` (`banaction = iptables-allports`,
`chain = DOCKER-USER`) : la chaîne `INPUT` ne voit pas ce trafic.

Un service d'administration peut aussi n'écouter que sur l'adresse NetBird du VPS : le pare-feu laisse entrer tout ce qui
arrive par l'interface NetBird `wt0`, et rien d'autre ne l'atteint.

Les requêtes arrivent aux projets depuis le sous-réseau `172.31.0.0/24` : c'est lui qu'un service doit croire pour
l'en-tête `X-Forwarded-For`. Pour retirer un projet, on supprime son fichier, on recharge Caddy et on arrête ses
conteneurs ; le socle ne bouge pas.

## Mise en place sur un VPS qui a déjà un Caddy

Les deux Caddy ne peuvent pas tenir les ports 80 et 443 en même temps. Dans l'ordre :

1. Lancer ce dépôt avec `edge_start: false` : les fichiers et le réseau `edge` existent, Caddy ne démarre pas.
2. Brancher le projet existant sur le contrat et arrêter son propre Caddy.
3. Passer `edge_start: true` et relancer ce dépôt. Caddy redemande les certificats au premier démarrage.
