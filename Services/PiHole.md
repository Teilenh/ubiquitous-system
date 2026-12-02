# Pi-hole — DNS et filtrage réseau

Pi-hole assure la résolution DNS et le filtrage des domaines pour les clients du réseau local configurés pour l'utiliser.

## Documentation associée

- [Vue d'ensemble](../README.md)
- [Réseau et adressage](../Network.md)
- [Stockage et disques](../Disk.md)

---

## Conteneur

| Paramètre | Valeur |
|---|---|
| Nom | `PiHole` |
| ID Proxmox | `111` |
| Type | LXC |
| Pool de ressources | `Services` |
| OS | Alpine Linux `3.24.3` |
| Adresse IP | `192.168.0.11` |
| Tags | `dns`, `filter_dns`, `os_alpine` |
| Volume système | `/dev/pve/vm-111-disk-0` |
| Thin-pool | `pve/data` |
| Taille virtuelle du volume | `8 Gio` |
| Gestionnaire de services | OpenRC |
| Service | `pihole-FTL` |
| Runlevel | `default` |

### Versions installées

| Composant | Version |
|---|---|
| Pi-hole Core | `v6.5` |
| Interface web | `v6.6.1` |
| FTL | `v6.8` |

---

## Organisation de l'installation

Pi-hole est installé directement dans le conteneur Alpine Linux.

Les composants Pi-hole sont installés hors du gestionnaire de paquets APK. Les dépendances système sont regroupées dans le métapaquet **`pihole-meta`**.

```text
Alpine Linux
│
├── APK
│   └── pihole-meta
│       └── Dépendances système
│
├── Pi-hole
│   ├── Core
│   ├── Interface web
│   └── FTL
│
└── OpenRC
    └── pihole-FTL
```

### Exécutables

| Commande | Emplacement |
|---|---|
| `pihole` | `/usr/local/bin/pihole` |
| `pihole-FTL` | `/usr/bin/pihole-FTL` |

### Dépendances système

Le métapaquet **`pihole-meta`**, version **`0.3`**, regroupe les dépendances suivantes :

```text
bash
bash-completion
bind-tools
binutils
coreutils
cronie
curl
dialog
gawk
git
grep
iproute2-minimal
iproute2-ss
jq
libcap
logrotate
lscpu
lshw
ncurses
procps-ng
psmisc
shadow
sudo
tzdata
unzip
```

Ce métapaquet ne contient aucun fichier et ne fournit pas les composants Pi-hole.

### Dépôts Alpine

Fichier : `/etc/apk/repositories`

```text
https://dl-cdn.alpinelinux.org/alpine/v3.24/main
https://dl-cdn.alpinelinux.org/alpine/v3.24/community
http://eu.edge.kernel.org/alpine/v3.24/main
http://eu.edge.kernel.org/alpine/v3.24/community
```

L'installation utilise la branche **v3.24**, sans dépôt `testing`.

---

## Réseau

### Adresse DNS

```text
192.168.0.11
```

L'adresse suit la convention de l'infrastructure :

```text
ID 111 → 192.168.0.11
```

### Chemin des requêtes

```text
Client
  │
  │ Requête DNS
  ▼
Pi-hole — 192.168.0.11
  │
  ├── Réponse depuis le cache
  ├── Résolution d'un nom local
  ├── Filtrage du domaine
  └── Transmission aux DNS amont
```

Les clients doivent utiliser Pi-hole comme résolveur DNS pour bénéficier de son filtrage.

Un autre résolveur configuré sur un client ou dans une application peut contourner Pi-hole. Un DNS public annoncé en parallèle n'est pas nécessairement utilisé uniquement en secours.

---

## Administration

### Accéder au conteneur

Depuis l'hôte Proxmox :

```bash
pct enter 111
```

### Consulter la configuration Proxmox

```bash
pct config 111
```

### Consulter les versions

Dans le conteneur :

```sh
pihole -v
```

### Vérifier le fonctionnement

```sh
pihole status
```

Cette commande indique l'écoute DNS et l'état du filtrage.

### Modifier le mot de passe web

```sh
pihole setpassword
```

Le mot de passe est saisi de manière interactive et doit être conservé hors du dépôt de documentation.

---

### Démarrage automatique

Le service est enregistré dans le runlevel **`default`**.

Pour consulter les services activés :

```sh
rc-update show
```

Pour inscrire le service au démarrage lors d'une reconstruction :

```sh
rc-update add pihole-FTL default
```

---

## Configuration du DNS et du filtrage

La configuration s'effectue depuis l'interface d'administration Pi-hole.

### DNS en amont

Les DNS en amont prennent en charge les requêtes que Pi-hole ne résout pas localement ou depuis son cache.
Le DNS configurée est celui de CLoudflare, 1.1.1.1

Éviter toute boucle de résolution :

```text
Pi-hole → Routeur → Pi-hole
```

### Mettre à jour les listes

```sh
pihole -g
```

Cette commande met à jour les données de filtrage, pas le logiciel Pi-hole.

---

## Journaux

### Suivre les requêtes DNS

```sh
pihole tail
```

Le journal des requêtes est également accessible depuis l'interface d'administration.

Il permet de vérifier :

- la réception des requêtes ;
- le client à l'origine de la demande ;
- le domaine interrogé ;
- la décision de filtrage ;
- le traitement de la réponse.

Lorsqu'un routeur relaie les requêtes DNS, son adresse peut apparaître à la place de celle du client.

---

## Maintenance

### Dépendances Alpine

Les dépendances sont gérées par APK. Leur mise à jour est distincte de celle des composants Pi-hole.

### Composants Pi-hole

Core, Web et FTL ne sont pas gérés par APK. Une mise à jour des paquets Alpine ne met pas à jour ces composants.

Ne pas superposer une installation des paquets Pi-hole Alpine à cette installation hors APK. Puisque les dépots Testing posséde des paquet PiHole, l'installation via ce paquet et le script se font concurence,

## Références

- [Documentation Pi-hole](https://docs.pi-hole.net/)
- [Commandes Pi-hole](https://docs.pi-hole.net/main/pihole-command/)
- [Configuration FTL](https://docs.pi-hole.net/ftldns/configfile/)
- [Serveur web FTL](https://docs.pi-hole.net/ftldns/webserver/)
