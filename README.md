# Proxmox Homelab

Documentation de mon infrastructure **Proxmox VE**, des services actuellement hébergés et des évolutions prévues.

## Documentation

- [Stockage et disques](./Disk.md)

---

## Services hébergés

| ID | Service | Pool | Type | OS | Notes |
|---|---|---|---|---|---|
| **109** | **Nginx + Cloudflared** | Services | LXC | Alpine Linux | Reverse proxy et tunnel Cloudflare dans le même CT |
| **110** | **SearXNG** | Services | LXC | Alpine Linux | Moteur de recherche / metasearch |
| **111** | **Pi-hole** | Services | LXC | Alpine Linux | DNS / filtrage réseau |
| **112** | **lampp-labo** | Services | LXC | Alpine Linux | Environnement web de laboratoire |
| **121** | **BotHudson** | BeamNG-france | LXC | Alpine Linux | Bot Discord |
| **130** | **DEMO** | Services | VM | Variable | VM de laboratoire |
| **131** | **Qube** | Services | VM | Variable | VM de laboratoire |
| **140** | **tm-server** | Gaming | LXC | Debian | Serveur de jeu |
| **150** | **BngFR-web** | BeamNG-france | LXC | Alpine Linux | Site web BeamNG-france |
| **151** | **BeamMP-earth** | Gaming | LXC | Alpine Linux | Serveur BeamMP |

### Répartition actuelle

```text
Proxmox VE — pve
│
├── Pool : Services
│   ├── 109 — cloudflared-nginx
│   │   ├── LXC / Alpine Linux
│   │   ├── Nginx + Cloudflared
│   │   └── Volume : pve/data — 6 Gio
│   │
│   ├── 110 — Searxng
│   │   ├── LXC / Alpine Linux
│   │   └── Volume : pve/data — 6 Gio
│   │
│   ├── 111 — PiHole
│   │   ├── LXC / Alpine Linux
│   │   └── Volume : pve/data — 8 Gio
│   │
│   ├── 112 — lampp-labo
│   │   ├── LXC / Alpine Linux
│   │   └── Volume : pve/data — 20 Gio
│   │
│   ├── 130 — DEMO
│   │   ├── VM de laboratoire
│   │   ├── Volumes : Fast-nvme — 40 + 60 Gio
│   │   └── Volume auxiliaire : pve/data — 4 Mio
│   │
│   └── 131 — Qube
│       ├── VM de laboratoire
│       └── Volume : Fast-nvme — 64 Gio
│
├── Pool : BeamNG-france
│   ├── 121 — BotHudson
│   │   ├── LXC / Alpine Linux
│   │   └── Volume : pve/data — 6 Gio
│   │
│   └── 150 — BngFR-web
│       ├── LXC / Alpine Linux
│       └── Volume : pve/data — 4 Gio
│
└── Pool : Gaming
    ├── 140 — tm-server
    │   ├── LXC / Debian
    │   └── Volumes : Fast-nvme — 5 + 19,19 Gio
    │
    └── 151 — BeamMP-earth
        ├── LXC / Alpine Linux
        └── Volume : Fast-nvme — 25 Gio
```

Les volumes indiqués correspondent à la configuration LVM actuelle :

- **`pve/data`** : thin-pool du VG `pve`, sur le SSD Samsung.
- **`Fast-nvme`** : VG en LVM classique, sur le NVMe Patriot P310.
- Les tailles indiquées sont celles des volumes, pas l'espace utilisé dans les systèmes invités.

---

## Prévu

Services, changements ou améliorations dont le déploiement est prévu.

Les services manquants seront redéployés sans reprise de données de l'ancienne installation.

- [ ] Keycloak
- [ ] Crafty Controller
- [ ] Windows VM avec GPU passthrough
- [ ] Gitea
- [ ] VM Gitea Runner
- [ ] Nextcloud
- [ ] Grafana

### Répartition prévue

| ID | Service | Pool | Type | OS | Tags prévus | Notes |
|---|---|---|---|---|---|---|
| **113** | **Keycloak** | Services | LXC | Alpine Linux | `1_OIDC`, `OS_Alpine` | Authentification / gestion des identités |
| **114** | **Gitea** | Services | LXC | À confirmer — Alpine envisagé | `Git` | Hébergement de dépôts Git |
| **115** | **Runner-git** | Services | VM | À définir | `Git`, `Runner` | Exécution des jobs Gitea Actions dans des conteneurs à l'intérieur de la VM |
| **116** | **Nextcloud** | Services | LXC | Alpine Linux | Rôle à définir, `OS_Alpine` | Application et base de données sur SSD, données utilisateurs sur HDD |
| **117** | **Grafana** | Services | LXC | À définir | `Monitoring` | Tableaux de bord / visualisation des métriques |
| **135** | **WindowsVM** | Gaming | VM | Windows | `Gaming_Station` | GPU passthrough |
| **141** | **Crafty Controller** | Gaming | LXC | À confirmer — Debian ou Alpine | `Gaming_Serveur` | Gestion de serveurs Minecraft |

### Affectations de stockage prévues

Les affectations déjà documentées sont conservées :

- **Keycloak** : `apps`, selon l'affectation du README initial.
- **Crafty Controller et WindowsVM** : `fast`.
- **Gitea, application Nextcloud et base de données** : `apps-db`, selon le plan de stockage.
- **Gitea Runner** : `fast`, selon le plan de stockage.
- **Données utilisateurs Nextcloud** : volume `nextcloud_data` du futur VG `vg_bulk`.
- **Grafana** : à définir.

Ces noms décrivent les affectations prévues et ne correspondent pas tous à des stockages déjà configurés. La nomenclature `apps` / `apps-db` et l'affectation cible de Keycloak restent à harmoniser avec [`Disk.md`](./Disk.md) lors de la réorganisation.

---

## À réfléchir

Idées ou services potentiels qui nécessitent encore réflexion, tests ou validation.

- [ ] À définir

---

## Notes d'architecture

### Organisation

- Les services sont principalement isolés dans des **conteneurs LXC**.
- **Alpine Linux** est privilégié pour les services légers.
- **Nginx** et **Cloudflared** partagent le même conteneur LXC.
- Les workloads nécessitant une virtualisation complète sont exécutés dans des **VM**, notamment la future VM Windows avec **GPU passthrough**.
- Les VM de laboratoire peuvent changer de système selon les expérimentations.

Les VM et conteneurs sont regroupés dans trois **pools de ressources**, distincts des pools de stockage :

- **Services** : infrastructure, applications et laboratoires.
- **BeamNG-france** : services liés à la communauté BeamNG-france.
- **Gaming** : serveurs de jeux et machines dédiées au jeu.

### Étiquettes

Les tags précisent le rôle, l'OS et l'usage de chaque VM ou conteneur, en complément de son pool.

Leur ordre d'affichage est organisé pour faciliter la lecture des pastilles de couleur :

- **En premier** : le rôle principal, par exemple `1_web`, `1_reverse_proxy` ou `gaming_serveur`.
- **Ensuite** : les rôles ou précisions complémentaires.
- **En fin de liste** : le système d'exploitation.
- **Éventuellement en dernier** : `prod`, pour identifier un service de production.

Le préfixe `1_` permet de contrôler le classement des tags. Il ne définit pas une priorité de démarrage.

### Adressage et identifiants

Les adresses de l'infrastructure utilisent le réseau **192.168.0.x**.

Pour les VM et conteneurs, l'identifiant correspond au dernier octet de l'adresse IP précédé du préfixe visuel `1` :

```text
ID = 100 + dernier octet de l'IP

109 → 192.168.0.9
113 → 192.168.0.13
140 → 192.168.0.40
151 → 192.168.0.51
```

- L'hôte **pve** utilise **192.168.0.5**. Le repère « 105 » suit cette convention, mais ne constitue pas un VMID.
- Aucune adresse inférieure à **192.168.0.5** n'est attribuée aux machines de cette infrastructure.
- Les VM et conteneurs utilisent des adresses à dernier octet inférieur à **100**, en dehors de la plage DHCP automatique située au-dessus de **.100**.
- Cette correspondance est une convention d'administration : Proxmox n'attribue pas automatiquement l'IP à partir du VMID.

### Stockage

- Le stockage actuel n'a pas encore été entièrement réorganisé selon l'architecture cible.
- Les affectations actuelles et les affectations prévues sont distinguées dans ce document.
- Les informations relatives aux disques et au plan de stockage sont documentées dans [`Disk.md`](./Disk.md).
