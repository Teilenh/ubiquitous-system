
# PVE — Réseau et organisation

## Objectif

Ce document décrit l'adressage réseau de l'infrastructure **Proxmox VE**, la convention des identifiants et l'organisation des VM et conteneurs.

Il complète :

- [La vue d'ensemble de l'infrastructure](./README.md)
- [La documentation du stockage](./Disk.md)
- [La documentation de Pi-hole](./Services/PiHOle.md)

---

## Réseau local

Les machines de l'infrastructure utilisent des adresses **192.168.0.x**.

| Paramètre | Valeur |
|---|---|
| Adresse du nœud Proxmox `pve` | `192.168.0.5` |
| Préfixe réseau / masque | /24 - 255.255.255.0 |
| Passerelle | 192.168.0.1 |
| Serveur DHCP | 192.168.0.1 |
| Plage DHCP automatique | 192.168.0.100-250 |
| DNS local Pi-hole | `192.168.0.11` |
| Interface Bridge Proxmox  | vmbr0 - nic0 |

Aucune adresse inférieure à **192.168.0.5** n'est attribuée aux Vm/CT sur Proxmox.
Les Ip Statique sont configurer dans Proxmox directement, pas de réservation DHCP ( c'est en dehors de la plage de toute maniére )
---

## Convention des identifiants

Les identifiants des VM et conteneurs sont liés au dernier octet de leur adresse IP :

```text
ID = 100 + dernier octet de l'adresse IP
```

Exemples :

```text
109 → 192.168.0.9
111 → 192.168.0.11
135 → 192.168.0.35
151 → 192.168.0.51
```

Le préfixe `1` est un choix de présentation pour conserver des identifiants à trois chiffres.

Cette correspondance est une convention d'administration. Proxmox ne configure pas automatiquement l'adresse IP à partir de l'identifiant.

### Cas du nœud Proxmox

L'hôte **pve** utilise :

```text
192.168.0.5
```

---

## Plan d'adressage actuel

Les adresses des invités ci-dessous suivent la convention ID/IP de l'infrastructure.

| ID | Machine | Adresse IP | Type | Pool de ressources |
|---|---|---|---|---|
| — | pve | `192.168.0.5` | Hôte Proxmox | — |
| 109 | cloudflared-nginx | `192.168.0.9` | LXC | Services |
| 110 | Searxng | `192.168.0.10` | LXC | Services |
| 111 | PiHole | `192.168.0.11` | LXC | Services |
| 112 | lampp-labo | `192.168.0.12` | LXC | Services |
| 121 | BotHudson | `192.168.0.21` | LXC | BeamNG-france |
| 130 | DEMO | `192.168.0.30` | VM | Services |
| 131 | Qube | `192.168.0.31` | VM | Services |
| 140 | tm-server | `192.168.0.40` | LXC | Gaming |
| 150 | BngFR-web | `192.168.0.50` | LXC | BeamNG-france |
| 151 | BeamMP-earth | `192.168.0.51` | LXC | Gaming |

---

## Adresses prévues

Ces adresses sont destinées aux services à déployer.

| ID | Service | Adresse prévue | Type | Pool de ressources |
|---|---|---|---|---|
| 113 | Keycloak | `192.168.0.13` | LXC | Services |
| 114 | Gitea | `192.168.0.14` | LXC | Services |
| 115 | Runner-git | `192.168.0.15` | VM | Services |
| 116 | Nextcloud | `192.168.0.16` | LXC | Services |
| 117 | Grafana | `192.168.0.17` | LXC | Services |
| 135 | WindowsVM | `192.168.0.35` | VM | Gaming |
| 141 | Crafty Controller | `192.168.0.41` | LXC | Gaming |

---

## DNS local

Le service DNS et de filtrage est hébergé par **Pi-hole**, dans le CT **111** :

```text
Pi-hole
└── 192.168.0.11
```

### Fonctionnement attendu

```text
Client du réseau local
        │
        │ Requête DNS
        ▼
Pi-hole — 192.168.0.11
        │
        ├── Réponse locale ou filtrage
        │
        └── Résolution via les DNS de cloudflare 1.1.1.1 configurés en amont 
```

- éventuels enregistrements DNS locaux ;

Un DNS public annoncé en parallèle de Pi-hole peut être utilisé directement par les clients : il ne constitue pas nécessairement un simple secours et peut contourner le filtrage.

La configuration détaillée est décrite dans [Services/PiHOle.md](./Services/PiHOle.md).

---

## Reverse proxy et tunnel

**Nginx** et **Cloudflared** partagent le CT **109** :

```text
CT 109 — cloudflared-nginx
└── 192.168.0.9
    ├── Nginx
    └── Cloudflared
```

- **Nginx** assure le rôle de reverse proxy.
- **Cloudflared** assure la connexion au tunnel Cloudflare.

au début, et encore un peu maintenant, Cloudflared redirigeait sur localhost, et Nginx savait ou redirigé en fonction du port utilisé, 
je suis en train de modifier cela, pour que CLoudflared redirige vers le bon service directement, 
j'ai actuellement une configuration "hybrid" ou certaine route vont direct sur le bon service, sur l'ip du conteneur, et certaine route "ask" Nginx 
