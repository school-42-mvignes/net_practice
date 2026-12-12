*This project has been created as part of the 42 curriculum by mvignes.*

# NetPractice

Dix exercices de configuration réseau à résoudre dans un simulateur web (projet de l'école 42) : adresses IP, masques de sous-réseau, passerelles et tables de routage.
Ce dépôt contient mes dix configurations exportées, mes notes sur les notions utilisées et, pour chaque niveau, les valeurs que j'ai saisies avec le calcul qui les justifie.

> English version: [README.en.md](README.en.md)

## Sommaire

- [Description](#description)
- [Instructions](#instructions)
- [Notions fondamentales](#notions-fondamentales)
- [Ma méthode](#ma-méthode)
- [Mes réponses niveau par niveau](#mes-réponses-niveau-par-niveau)
- [Limites de ce dépôt](#limites-de-ce-dépôt)
- [Structure du projet](#structure-du-projet)
- [Ressources](#ressources)
- [Auteur](#auteur)

## Description

NetPractice est une introduction pratique aux réseaux. Il n'y a pas de code à écrire : chaque niveau affiche un schéma (machines, switchs, routeurs, Internet) dont certains champs sont vides ou faux, et il faut les remplir pour que toutes les machines puissent communiquer.

Ce qu'il faut savoir configurer :

- les **adresses IP** ;
- les **masques de sous-réseau** ;
- les **passerelles** et les **tables de routage**.

Les niveaux sont progressifs : deux machines reliées directement, puis un switch, un routeur, Internet, et enfin plusieurs routeurs avec des sous-réseaux à découper soi-même.

## Instructions

Le simulateur est fourni par 42 sur la page du projet, il n'est pas dans ce dépôt.

1. Télécharger l'archive jointe à la page du projet et l'extraire.
2. Dans le dossier, lancer `run.sh` : il démarre un serveur web et ouvre la page dans le navigateur.
3. Choisir un mode :
   - **entraînement** : en donnant son login, on obtient toujours la même configuration personnelle ;
   - **évaluation** : une configuration aléatoire, comme pendant la soutenance.
4. Une fois un niveau réussi, on exporte sa configuration : ce sont ces dix fichiers `levelN.json` qui sont rendus.

Une commande utile dans la console du navigateur, pour vider tous les champs modifiables d'un niveau et recommencer :

```js
document.querySelectorAll('input:not(:disabled):not([type="button"])').forEach(_ => _.value="")
```

## Notions fondamentales

### Adresse IP

Une adresse IPv4 fait **4 octets** (32 bits), notés `A.B.C.D`, par exemple `192.168.1.42`. Elle identifie une interface sur un réseau. Chaque octet va de 0 à 255 : une adresse comme `104.93.23.338` est invalide.

### Masque de sous-réseau

Le masque sépare la partie **réseau** de l'adresse (commune à toutes les machines du réseau) de la partie **hôte** (propre à chaque machine).

| Masque | Notation CIDR | Hôtes utilisables |
|---|---|---|
| 255.0.0.0 | /8 | 16 777 214 |
| 255.255.0.0 | /16 | 65 534 |
| 255.255.192.0 | /18 | 16 382 |
| 255.255.255.0 | /24 | 254 |
| 255.255.255.128 | /25 | 126 |
| 255.255.255.192 | /26 | 62 |
| 255.255.255.224 | /27 | 30 |
| 255.255.255.240 | /28 | 14 |
| 255.255.255.252 | /30 | 2 |

**Règle de base :** deux machines communiquent directement si et seulement si elles sont dans le même sous-réseau, c'est-à-dire si elles ont la même partie réseau une fois le masque appliqué.

### Réseau et plage d'adresses

```
Adresse réseau = IP ET masque              première adresse, non attribuable
Broadcast      = IP OU (NON masque)        dernière adresse, non attribuable
Hôtes          = de réseau + 1 à broadcast - 1
```

Exemple avec `192.168.1.0/24` : réseau `192.168.1.0`, broadcast `192.168.1.255`, hôtes de `192.168.1.1` à `192.168.1.254`.

### Routage

Quand une machine envoie un paquet :

1. si la destination est dans son sous-réseau, elle l'envoie directement ;
2. sinon, elle l'envoie à sa **passerelle**, l'interface du routeur qui se trouve dans son propre réseau.

Une table de routage associe une destination à une passerelle :

```
Destination      Passerelle
10.0.0.0/24      192.168.1.254     route spécifique
0.0.0.0/0        192.168.1.1       route par défaut : tout le reste
```

Deux points qui reviennent dans tous les niveaux avec routeur :

- un paquet doit pouvoir faire **l'aller et le retour** : il faut une route dans les deux sens ;
- les plages **privées** (`10.x.x.x`, `172.16.x.x` à `172.31.x.x`, `192.168.x.x`) ne sont pas routées sur Internet.

## Ma méthode

1. Repérer les **segments** du schéma : tout ce qui est relié sans passer par un routeur (un câble direct ou un switch) forme un seul réseau.
2. Pour chaque segment, partir de ce qui est imposé (une IP ou un masque grisé) et calculer la plage : adresse réseau, broadcast, hôtes disponibles.
3. Donner à chaque interface du segment le même masque et une adresse libre de la plage, différente des autres et différente du réseau et du broadcast.
4. Vérifier que deux segments reliés par des routeurs ne se chevauchent pas.
5. Remplir les routes de proche en proche, puis vérifier le chemin du retour.

## Mes réponses niveau par niveau

Les tableaux reprennent les valeurs de mes fichiers `levelN.json`. L'export ne contient que les champs que j'ai saisis : les valeurs imposées par l'exercice n'y figurent pas, je les indique seulement quand elles se déduisent sans ambiguïté des miennes. Le découpage en segments est reconstitué à partir des noms d'interfaces et de ces valeurs, pas d'une capture du schéma.

### Level 1 : deux machines reliées directement

Deux paires de machines (A et B, C et D), chacune sur son propre câble. Il suffit de mettre chaque machine dans le réseau de sa voisine, avec une adresse différente.

| Interface | Ma valeur |
|---|---|
| A1 | IP `104.96.23.1` |
| D1 | IP `211.191.119.7` |

### Level 2 : le masque décide de la plage

| Interface | Ma valeur | Calcul |
|---|---|---|
| B1 | masque `255.255.255.224` (/27) | même masque que A |
| A1 | IP `192.168.130.221` | réseau `192.168.130.192/27`, hôtes de `.193` à `.222` |
| C1 | IP `192.168.130.221` | |
| D1 | IP `192.168.130.222` | |

A–B et C–D sont deux câbles séparés qui ne se rejoignent jamais : la même adresse `.221` peut servir des deux côtés. Pour C et D, le masque était imposé ; d'après mes notes c'était un /30, et `.221` et `.222` sont justement les deux seules adresses de `192.168.130.220/30`. Avec un masque aussi serré, deux adresses qui se suivent peuvent très bien tomber dans deux réseaux différents.

### Level 3 : un switch

Un switch ne route rien : les trois machines branchées dessus sont dans le même réseau et doivent avoir le même masque.

| Interface | Ma valeur | Calcul |
|---|---|---|
| A1 | masque `255.255.255.128` (/25) | |
| B1 | IP `104.198.251.12`, masque `255.255.255.128` | réseau `104.198.251.0/25`, hôtes de `.1` à `.126` |
| C1 | IP `104.198.251.11` | |

### Level 4 : un routeur

Un routeur a plusieurs interfaces, chacune dans un réseau différent. Ici l'interface R1 partage le switch avec A et B.

| Interface | Ma valeur | Calcul |
|---|---|---|
| A1 | masque `255.255.255.192` (/26) | |
| B1 | IP `103.200.112.133`, masque `255.255.255.192` | réseau `103.200.112.128/26`, hôtes de `.129` à `.190` |
| R1 | IP `103.200.112.134`, masque `255.255.255.192` | même réseau |

### Level 5 : la passerelle

Deux machines de part et d'autre d'un routeur. Chacune doit être dans le réseau de l'interface du routeur qui lui fait face, et l'utiliser comme passerelle.

| Élément | Ma valeur | Calcul |
|---|---|---|
| A1 | IP `62.179.155.12`, masque `255.255.255.128` | réseau `62.179.155.0/25`, hôtes de `.1` à `.126` |
| route de A | `0.0.0.0/0` via `62.179.155.126` | la passerelle est le dernier hôte du /25 |
| B1 | IP `152.96.103.25`, masque `255.255.192.0` | réseau `152.96.64.0/18`, hôtes de `152.96.64.1` à `152.96.127.254` |
| route de B | via `152.96.103.254` | bien dans le /18 |

### Level 6 : Internet

Premier niveau avec Internet. Il faut la route de l'aller (la machine vers son routeur, le routeur vers Internet) et celle du retour (Internet vers le réseau local).

| Élément | Ma valeur | Calcul |
|---|---|---|
| A1 | masque `255.255.255.128` (/25) | |
| R1 | IP `57.83.54.224` | réseau `57.83.54.128/25` |
| route de A | `0.0.0.0/0` via `57.83.54.224` | la passerelle est R1 |
| route du routeur | `0.0.0.0/0` | tout ce qui n'est pas local part vers Internet |
| route d'Internet | `57.83.54.128/25` | le retour : exactement le réseau de A |

### Level 7 : découper soi-même

Deux routeurs en ligne entre A et C : trois segments, donc trois réseaux qui ne doivent pas se chevaucher. J'ai pris trois /30, la plus petite taille qui contient deux machines.

| Segment | Réseau | Interfaces |
|---|---|---|
| A – R1 | `118.198.14.0/30` | A1 `118.198.14.2`, passerelle de A `118.198.14.1` |
| R1 – R2 | `118.198.14.252/30` | R21 `118.198.14.253`, l'autre bout en `.254` |
| R2 – C | `118.198.16.0/30` | R22 `118.198.16.1`, C1 `118.198.16.2` |

Routes : A et C ont une route par défaut vers leur routeur ; R1 envoie tout vers `118.198.14.253` (R2) et R2 tout vers `118.198.14.254` (R1).

### Level 8 : deux routeurs et Internet

Trois réseaux locaux en /28 (14 hôtes chacun), rangés dans le même bloc pour pouvoir les résumer en une seule route.

| Segment | Réseau | Interfaces |
|---|---|---|
| R2 – D | `138.27.182.0/28` | R23 `138.27.182.1`, D1 `138.27.182.2` |
| R2 – C | `138.27.182.16/28` | R22 `138.27.182.18`, C1 `138.27.182.17` |
| R1 – R2 | `138.27.182.48/28` | R13 `138.27.182.62`, R21 `138.27.182.61` |

Routes : C et D ont une route par défaut vers R2 (`.18` et `.1`) ; R2 a une route par défaut vers R1 ; R1 atteint tout le bloc `138.27.182.0/26` (de `.0` à `.63`, donc les trois /28) en passant par `138.27.182.61` ; Internet renvoie vers `163.69.250.12`.

### Level 9 : switch, deux routeurs et Internet

| Segment | Réseau | Interfaces |
|---|---|---|
| A, B, R1 (switch) | `91.107.15.0/25` | A1 `91.107.15.16`, B1 `91.107.15.12`, R11 `91.107.15.1` |
| R2 – C | `91.107.15.128/25` | R22 `91.107.15.178`, C1 `91.107.15.176` |
| R2 – D | `91.107.64.0/18` | R23 `91.107.125.78`, D1 `91.107.125.7` |
| R1 – R2 | `163.172.25.0/30` | R13 `163.172.25.1`, R21 `163.172.25.2` |

Routes : A et B passent par `91.107.15.1`, C par `91.107.15.178`, D a une route par défaut ; R1 envoie `91.107.0.0/16` vers R2 (`163.172.25.2`) et R2 renvoie vers R1 (`163.172.25.1`) ; Internet a la route de retour `91.107.0.0/16`, qui couvre tous mes réseaux locaux.

### Level 10 : tout ensemble

Quatre machines, un switch, deux routeurs et Internet. Tout tient dans `166.27.1.0/24`, découpé en morceaux de tailles différentes.

| Segment | Réseau | Interfaces |
|---|---|---|
| H1, H2, R1 (switch) | `166.27.1.0/25` | H21 `166.27.1.25`, H11 en /25 |
| R2 – H4 | `166.27.1.128/26` | R23 `166.27.1.129` |
| R2 – H3 | `166.27.1.192/30` | R22 `166.27.1.193`, H31 `166.27.1.194` |
| R1 – R2 | un /30 | masque de R13 `255.255.255.252` |

Routes : H3 passe par `166.27.1.193` ; Internet a une seule route de retour, `166.27.1.0/24`, qui résume les quatre sous-réseaux.

## Limites de ce dépôt

- **Pas de capture d'écran.** Le simulateur n'est pas dans le dépôt, donc les schémas des niveaux ne sont pas reproduits ici.
- **Configuration personnelle.** En mode entraînement, les valeurs imposées dépendent du login : mes fichiers ne sont pas les réponses de quelqu'un d'autre, et ils ne servent à rien en évaluation, où la configuration est tirée au hasard. Ce qui se réutilise, c'est la méthode.
- **Exports partiels.** Un `levelN.json` ne contient que les champs saisis. Sans le simulateur, on ne peut pas vérifier un niveau complet à partir du fichier seul ; j'ai seulement recalculé que chaque adresse saisie est bien dans le sous-réseau annoncé.

## Structure du projet

```
net_practice/
├── README.md          ce fichier
├── README.en.md       la version anglaise rendue à 42
├── level1.json        mes dix configurations exportées
├── ...
└── level10.json
```

## Ressources

Notions générales :

- [HTB Academy : Network Foundations](https://academy.hackthebox.com/module/289/section/3235)
- [Notions et vocabulaire de NetPractice (42-juperez)](https://42-juperez.notion.site/NetPractice-15011e1bcbae80eebadbe339fdec0be7)
- [Bloc CIDR : définition](https://www.sfeir.dev/bloc-cidr-definition/)
- [inetdoc.net](https://www.inetdoc.net/articles/index.html#net-sect) : articles et exercices sur l'adressage IPv4 et le découpage en sous-réseaux
- [Net Practice, résumé vidéo](https://www.youtube.com/watch?v=HQUw0CfQWAM)

Matériel et modèles :

- [Routeur](https://fr.wikipedia.org/wiki/Routeur), [switch](https://fr.wikipedia.org/wiki/Commutateur_r%C3%A9seau), [modèle OSI](https://fr.wikipedia.org/wiki/Mod%C3%A8le_OSI)
- [Suite des protocoles Internet](https://en.wikipedia.org/wiki/Internet_protocol_suite), [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol), [IP](https://en.wikipedia.org/wiki/Internet_Protocol)

Adressage :

- [Microsoft : TCP/IP addressing and subnetting basics](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/tcpip-addressing-and-subnetting)
- [Adresses IP réservées](https://en.wikipedia.org/wiki/List_of_reserved_IP_addresses)
- [Sous-réseau](https://fr.wikipedia.org/wiki/Sous-r%C3%A9seau), [TCP/IP and Subnet Masking (vidéo, environ 3 h)](https://www.youtube.com/watch?v=EkNq4TrHP_U)
- [Passerelle par défaut](https://en.wikipedia.org/wiki/Default_gateway)

Usage de l'IA : pour la version rendue à 42, l'intelligence artificielle (Gemini) a été utilisée pour la compréhension du sujet, la vérification de la conformité du README aux exigences de 42 et la traduction en anglais.

## Auteur

Matthieu Vignes (`mvignes`), étudiant à l'École 42 Paris.
