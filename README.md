*This project has been created as part of the 42 curriculum by mvignes.*

# Net_Practice

## Table des matières

- [Description](#description)
- [Notions fondamentales](#notions-fondamentales)
  - [Adresse IP](#adresse-ip)
  - [Masque de sous-réseau](#masque-de-sous-réseau)
  - [Réseau & plage d'adresses](#réseau--plage-dadresses)
  - [Routage](#routage)
- [Niveaux & exercices](#niveaux--exercices)
  - [Level 1 — Deux hôtes, même réseau](#level-1--deux-hôtes-même-réseau)
  - [Level 2 — Masque strict entre deux machines](#level-2--masque-strict-entre-deux-machines)
  - [Level 3 — Switch et réseau partagé](#level-3--switch-et-réseau-partagé)
  - [Level 4 — Routeur simple](#level-4--routeur-simple)
  - [Level 5 — Routes par défaut](#level-5--routes-par-défaut)
  - [Level 6 — Internet et route par défaut](#level-6--internet-et-route-par-défaut)
  - [Level 7 — Sous-réseaux séparés via un routeur](#level-7--sous-réseaux-séparés-via-un-routeur)
  - [Level 8 — Plusieurs routeurs](#level-8--plusieurs-routeurs)
  - [Level 9 — Topologie complexe](#level-9--topologie-complexe)
  - [Level 10 — Configuration complète multi-réseau](#level-10--configuration-complète-multi-réseau)


---


## Description
### Présentation
- **NetPractice** est une introduction pratique aux concepts fondamentaux des réseaux informatiques moderne.
- Grâce à une série d’exercices pratiques, le projet se concentre sur la compréhension et l’application des bases de **Configuration TCP/IP** dans les réseaux à petite échelle.
- Le projet est divisé en 10 niveaux progressifs, chacun représentant un scénario de réseautage spécifique pour analyser et configurer.
- Tous les exercices sont réalisés dans un **environnement de réseau simulé** accessible via un site web sur notre navigateur.


## Objective
- L’objectif principal de ce projet est d’apprendre comment les appareils communiquent au sein d’un réseau en configurant correctement :
	- **Adresses IP**.
	- **Masques de sous-réseau et logique**.
	- **Passerelles par défaut**.
- Afin d’atteindre cet objectif, nous avons appris :
		- Comment les hôtes sont connectés via un **routeur**.
		- Comment **les sous-réseaux** sont structurés.
		- Comment un **adressage** approprié assure une communication réussie entre les différents segments du réseau.


---


## Notions fondamentales

### Adresse IP

Une adresse IPv4 est composée de **4 octets** (32 bits), notée sous la forme `A.B.C.D`.

```
Exemple : 192.168.1.42
```

Elle identifie de façon unique une interface sur un réseau. Deux machines sur le **même réseau physique** doivent avoir des adresses dans la **même plage**, définie par le masque.

> Une adresse IP invalide (ex: `104.93.23.338`) sera rejetée — un octet ne peut pas dépasser 255.


### Masque de sous-réseau

Le masque sépare la partie **réseau** (commune à tous les hôtes du réseau) de la partie **hôte** (propre à chaque machine).

| Masque		   | Notation CIDR | Nb d'hôtes utilisables |
|------------------|---------------|------------------------|
| 255.0.0.0		| /8			| 16 777 214			 |
| 255.255.0.0	  | /16		   | 65 534				 |
| 255.255.255.0	| /24		   | 254					|
| 255.255.255.128  | /25		   | 126					|
| 255.255.255.252  | /30		   | 2					  |

**Règle d'or :** deux machines peuvent communiquer directement **si et seulement si** elles sont dans le même sous-réseau (même partie réseau après application du masque).


### Réseau & plage d'adresses

Pour une adresse IP et un masque donnés, on calcule :

```
Adresse réseau  = IP AND Masque		 → première adresse (non assignable)
Broadcast	   = IP OR (NOT Masque)	→ dernière adresse (non assignable)
Plage hôtes	 = adresse réseau + 1  →  broadcast - 1
```

**Exemple avec `192.168.1.0/24` :**
- Réseau   : `192.168.1.0`
- Broadcast: `192.168.1.255`
- Hôtes	: `192.168.1.1` → `192.168.1.254`


### Routage

Quand une machine veut envoyer un paquet :
1. Elle vérifie si la destination est **dans son sous-réseau** → envoi direct.
2. Sinon, elle envoie le paquet à sa **passerelle par défaut** (routeur).

Une **table de routage** contient des entrées de la forme :

```
Destination	|   Passerelle (next hop)
0.0.0.0/0	  |   192.168.1.1	 ← route par défaut (catch-all)
10.0.0.0/24	|   192.168.1.254   ← route spécifique
```





---


## Niveaux & exercices

### Level 1 — Deux hôtes, même réseau

**Topologie :** deux paires de machines connectées directement (sans routeur).

**Ce qu'on apprend :**
- Les deux machines doivent avoir des adresses IP dans **le même sous-réseau**.
- Leurs masques doivent être **identiques**.
- Les adresses doivent être **différentes** (pas de doublon sur le même réseau).
- Une adresse comme `104.93.23.338` est **invalide** (338 > 255).

**Exemple de correction :**
```
Interface A1 : IP = 104.96.23.10 / Mask = 255.255.255.0
Interface B1 : IP = 104.96.23.12 / Mask = 255.255.255.0
→ Même sous-réseau 104.96.23.0/24
```

**Erreur classique :** mettre des IPs trop éloignées, ou un masque incohérent entre les deux machines.

### Level 2 — Masque strict entre deux machines

**Topologie :** deux machines reliées directement, masque imposé.

**Ce qu'on apprend :**
- Avec un masque `/30` (255.255.255.252), seulement **2 adresses hôtes** sont disponibles.
- Le masque détermine la taille du réseau ; il faut choisir des IPs dans la bonne plage.
- Les loopback (`127.x.x.x`) et broadcast sont réservés.

**Piège :** choisir des IPs qui semblent proches mais qui tombent dans des sous-réseaux différents à cause du masque.


### Level 3 — Switch et réseau partagé

**Topologie :** un switch relie 3 machines ou plus.

**Ce qu'on apprend :**
- Un switch ne fait **pas de routage** : toutes les machines branchées dessus sont dans le **même réseau**.
- Toutes les interfaces reliées au switch doivent avoir le **même masque** et des adresses dans la **même plage**.

**Règle :** `N` machines sur un switch = `N` adresses dans le même sous-réseau.

### Level 4 — Routeur simple

**Topologie :** un routeur relie deux réseaux distincts.

**Ce qu'on apprend :**
- Un routeur a **plusieurs interfaces**, chacune dans un réseau différent.
- Les machines de chaque côté du routeur ont besoin d'une **route** pour joindre l'autre réseau.
- La passerelle d'une machine = l'adresse de l'interface du routeur **dans son réseau**.

**Schéma :**
```
[Machine A] — réseau 192.168.1.0/24 — [Routeur] — réseau 10.0.0.0/24 — [Machine B]
				A : 192.168.1.2				R1 : 192.168.1.1
				GW : 192.168.1.1			R2 : 10.0.0.1
																B : 10.0.0.2
																GW : 10.0.0.1
```

### Level 5 — Routes par défaut

**Topologie :** hôtes avec table de routage à configurer.

**Ce qu'on apprend :**
- La **route par défaut** `0.0.0.0/0` sert de "filet de secours" : tout paquet sans route spécifique y passe.
- Elle pointe vers la passerelle du routeur.
- On peut avoir des routes spécifiques pour certains réseaux et une route par défaut pour le reste.


### Level 6 — Internet et route par défaut

**Topologie :** un réseau local relié à Internet via un routeur.

**Ce qu'on apprend :**
- Internet est représenté par `8.8.8.0/24` ou une IP publique.
- Il faut configurer une route par défaut sur les hôtes **et** sur le routeur pour atteindre Internet.
- Les plages **privées** (`10.x.x.x`, `172.16-31.x.x`, `192.168.x.x`) ne sont pas routables sur Internet.

### Level 7 — Sous-réseaux séparés via un routeur

**Topologie :** 3 réseaux distincts reliés par des routeurs.

**Ce qu'on apprend :**
- Deux réseaux différents **peuvent** utiliser les mêmes plages d'IP **s'ils ne sont jamais interconnectés**.
- Si deux réseaux sont reliés (directement ou via des routeurs), leurs plages doivent être **distinctes et non chevauchantes**.
- La planification des sous-réseaux (subnetting) devient critique.

**Exemple autorisé :**
```
Réseau A (isolé) : 192.168.0.0/24
Réseau B (isolé) : 192.168.0.0/24   ← même plage OK si jamais reliés entre eux
```

**Exemple interdit :**
```
Réseau A → Routeur → Réseau B
A : 10.0.0.0/24  et  B : 10.0.0.0/24   ← CONFLIT, le routeur ne sait pas où envoyer
```


### Level 8 — Plusieurs routeurs

**Topologie :** deux routeurs en série, plusieurs hôtes.

**Ce qu'on apprend :**
- Chaque lien entre routeurs est **un réseau à part entière** (souvent un `/30`).
- Les tables de routage des routeurs doivent être complètes : chaque routeur doit connaître le chemin vers tous les réseaux.
- Il faut penser au chemin dans **les deux sens** (aller ET retour).

**Checklist :**
- [ ] Chaque interface dans un sous-réseau distinct
- [ ] Routeur R1 sait comment atteindre les réseaux derrière R2
- [ ] Routeur R2 sait comment atteindre les réseaux derrière R1


### Level 9 — Topologie complexe

**Topologie :** mélange de switches, routeurs, hôtes multiples.

**Ce qu'on apprend :**
- Combiner toutes les notions précédentes.
- Identifier les sous-réseaux indépendants dans un schéma complexe.
- Une machine peut avoir plusieurs routes configurées.
- Les réseaux non reliés peuvent réutiliser les mêmes plages IP sans conflit.

**Méthode recommandée :**
1. Identifier tous les segments réseau (entre chaque paire switch/routeur).
2. Attribuer une plage IP unique à chaque segment connecté.
3. Configurer les routes de proche en proche.


### Level 10 — Configuration complète multi-réseau

**Topologie :** réseau complet avec Internet, plusieurs routeurs, hôtes.

**Ce qu'on apprend :**
- Intégration complète : IP, masques, routes, passerelles, Internet.
- Importance de la **cohérence globale** : une erreur dans un routeur intermédiaire casse toute la chaîne.
- Vérifier que les paquets peuvent faire le chemin **aller et retour**.






---

## Instructions

### Execution
```bash
./run.sh
```
### Commande utile dans la console
```bash
document.querySelectorAll('input:not(:disabled):not([type="button"])').forEach(_ => _.value="")
```


---

## Resources
## General notions
- [HTB ACADEMY: NETWORK FOUNDATIONS](https://academy.hackthebox.com/module/289/section/3235) Hack-The-Box Academy, module 'Introduction to Networks'
- [42-Juperez.notion.site](https://42-juperez.notion.site/NetPractice-15011e1bcbae80eebadbe339fdec0be7) [fr] Netpractice Notions and Vocabulary Definitions
- [Bloc CIDR:definition](https://www.sfeir.dev/bloc-cidr-definition/) [fr] What is this `/24` notation...
- [inetdoc.net](https://www.inetdoc.net/articles/index.html#net-sect) [fr] Guides/Articles/Exos on many notions such as Network Config., IPv4 addressage, subnet segmentation,...
- [Net Practice video peer](https://www.youtube.com/watch?v=HQUw0CfQWAM) project summary
## Material (Router & Switches)
- [Wiki: Router](https://fr.wikipedia.org/wiki/Routeur)
- [Wiki: Switch](https://fr.wikipedia.org/wiki/Commutateur_r%C3%A9seau)
## OSI model
- [Wiki: OSI model](https://fr.wikipedia.org/wiki/Mod%C3%A8le_OSI)
## TCP/IP addressing
- [Wiki: Internet Protocol suite](https://en.wikipedia.org/wiki/Internet_protocol_suite)
- [Wiki: Transmission Control Protocol](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)
- [Wiki: Internet Protocol](https://en.wikipedia.org/wiki/Internet_Protocol)
- [Microsoft.com: Understand TCP/IP addressing and subnetting basics](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/tcpip-addressing-and-subnetting)
## IPv4
- [Wiki: list of reserved IP addresses](https://en.wikipedia.org/wiki/List_of_reserved_IP_addresses)
## Subnet masks
- [Wiki: Subnet](https://fr.wikipedia.org/wiki/Sous-r%C3%A9seau)
- [Ytb: TCP/IP and Subnet Masking](https://www.youtube.com/watch?v=EkNq4TrHP_U) [~180min]
## Default gateways
- [Wiki: Default gateway](https://en.wikipedia.org/wiki/Default_gateway)

#### Artificial intelligence (Gemini) was used for the following tasks : Understanding of the subject and help with the translation into English of the README.

	Checking the README compliance with 42 project requirements.

	Assistance in structuring the documentation plan.

	Technical translation of the content.