# 🌐 Cisco Enterprise Network Labs

> Collection de trois laboratoires réseau réalisés avec **Cisco Packet Tracer**, simulant des infrastructures allant d'un réseau local d'entreprise à un environnement multi-sites et à un mini-opérateur télécom.
>
> Ce projet met en pratique le routage dynamique, la segmentation réseau, la sécurité des équipements, les services d'infrastructure et l'interconnexion entre systèmes autonomes.

\<p align="center">   ![Cisco]\([https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge\&logo=cisco\&logoColor=white))   ![Packet Tracer]\([https://img.shields.io/badge/Packet%20Tracer-00979D?style=for-the-badge&logo=cisco&logoColor=white](https://img.shields.io/badge/Packet%20Tracer-00979D?style=for-the-badge\&logo=cisco\&logoColor=white))   ![Networking]\([https://img.shields.io/badge/Network-CCNA-blue?style=for-the-badge](https://img.shields.io/badge/Network-CCNA-blue?style=for-the-badge)) \</p>

---

## 📌 Présentation du projet

**Cisco Enterprise Network Labs** regroupe trois projets pratiques de conception, configuration et dépannage réseau.

L'objectif est de construire progressivement des infrastructures réseau représentatives de situations professionnelles :

- Un réseau local d'entreprise segmenté en VLAN.
- Une infrastructure sécurisée reliant plusieurs sites géographiques.
- Un mini-opérateur télécom simulant l'interconnexion de deux fournisseurs d'accès à Internet.

Les laboratoires permettent de travailler sur les protocoles de routage, les mécanismes de sécurité et les services réseau essentiels.

## 🚀 Projets inclus

### 1. Lab CCNA 1 — Réseau local segmenté

\<badge color="success">LAN & VLAN\</badge>

**Objectif :** concevoir un réseau local d'entreprise sécurisé, organisé en plusieurs VLAN afin de séparer les différents départements.

**Architecture technique :**

- 1 routeur Cisco 1841.
- 2 switches Cisco 2960.
- VLAN 10, VLAN 20 et VLAN 30.
- Routage inter-VLAN avec Router-on-a-Stick.
- Encapsulation IEEE 802.1Q.
- DHCP configuré sur le routeur.
- Routage dynamique OSPF Area 0.

**Sécurité :**

- Activation de SSH version 2.
- Configuration des mots de passe.
- Chiffrement des mots de passe dans la configuration.
- Séparation logique des départements avec les VLAN.

**Compétences mises en pratique :**

- Création et affectation des VLAN.
- Configuration des ports Access et Trunk.
- Configuration des sous-interfaces du routeur.
- Attribution automatique des adresses IP.
- Vérification de la connectivité inter-VLAN.

### 2. Lab CCNA 2 — Réseau multi-sites sécurisé

\<badge color="success">WAN & Network Security\</badge>

**Objectif :** interconnecter deux sites géographiques, Sfax et Tunis, à travers une infrastructure WAN en assurant la communication et le contrôle des accès.

**Architecture technique :**

- 2 routeurs Cisco 2911.
- 2 switches Cisco 2960.
- Deux réseaux locaux représentant les sites de Sfax et Tunis.
- Interconnexion WAN entre les routeurs.
- Routage dynamique OSPF.
- NAT Overload (PAT).
- ACL étendues pour contrôler les flux réseau.

**Mécanismes de sécurité :**

- Filtrage du trafic avec des ACL.
- Autorisation SSH depuis une adresse IP spécifique.
- Port Security avec Sticky MAC.
- Sécurisation de l'administration des équipements.
- Gestion des plages DHCP et des adresses exclues.

**Défi technique :**

Résolution d'un problème de configuration lié aux pools DHCP, notamment le conflit avec le pool `serverPool`, afin de garantir une attribution correcte des adresses IP.

**Compétences mises en pratique :**

- Routage inter-sites avec OSPF.
- Configuration du NAT/PAT.
- Filtrage des flux avec des ACL étendues.
- Sécurisation des ports de commutation.
- Administration distante sécurisée.
- Diagnostic des problèmes DHCP et WAN.

### 3. Mini Opérateur Télécom — Interconnexion BGP

\<badge color="success">BGP & ISP Simulation\</badge>

**Objectif :** simuler un environnement opérateur télécom composé de deux fournisseurs d'accès Internet concurrents, représentés par Orange et Ooredoo, interconnectés à travers le protocole BGP.

**Architecture technique :**

- 8 routeurs Cisco 2911.
- 2 switches Cisco 2960.
- Deux systèmes autonomes :
  - AS 65001 : Orange.
  - AS 65002 : Ooredoo.
- Routage inter-domaine avec eBGP.
- Cœur de réseau redondant avec OSPF.
- Serveurs DNS et DHCP dédiés.

**Protocoles et services :**

- BGP pour l'échange de routes entre les deux AS.
- OSPF pour le routage interne et la redondance.
- DHCP pour l'attribution automatique des adresses.
- DNS pour la résolution des noms.
- Routage entre les différents segments réseau.

**Dépannage avancé :**

- Vérification des voisins BGP.
- Analyse de l'état des sessions.
- Vérification de l'annonce et de la réception des préfixes.
- Résolution du conflit du pool DHCP `serverPool`.
- Vérification de la convergence après une interruption de lien.

**Compétences mises en pratique :**

- Configuration de BGP et des numéros d'AS.
- Établissement de sessions eBGP.
- Échange de routes entre opérateurs.
- Routage interne avec OSPF.
- Conception d'une architecture réseau redondante.
- Diagnostic des problèmes de routage.

---

## 🏗️ Architecture et topologies

| Laboratoire          | Routeurs | Switches | Protocoles principaux | Services  |
| -------------------- | -------: | -------: | --------------------- | --------- |
| CCNA 1 — LAN         | 1 × 1841 | 2 × 2960 | VLAN, 802.1Q, OSPF    | DHCP, DNS |
| CCNA 2 — Multi-sites | 2 × 2911 | 2 × 2960 | OSPF, NAT, ACL        | SSH, DHCP |
| Mini Opérateur       | 8 × 2911 | 2 × 2960 | BGP, OSPF             | DHCP, DNS |

### Vue d'ensemble

```text
LAB 1 — LAN SEGMENTÉ
PCs ── Switches ── Routeur
       VLAN 10
       VLAN 20
       VLAN 30
          │
    Router-on-a-Stick


LAB 2 — RÉSEAU MULTI-SITES
       SITE SFAX
          │
      Routeur R1
          │
       WAN / OSPF
          │
      Routeur R2
          │
       SITE TUNIS

    NAT / ACL / SSH
    Port Security


LAB 3 — MINI OPÉRATEUR TÉLÉCOM

    AS 65001 — ORANGE
       Cœur OSPF
           │
        eBGP
           │
    AS 65002 — OOREDOO
       Cœur OSPF

    DNS / DHCP / Redondance
```

## 💻 Commandes Cisco essentielles

### 1. Routage OSPF

```cisco
router ospf 1
network 192.168.10.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
```

Vérification :

```cisco
show ip ospf neighbor
show ip route ospf
show ip protocols
```

### 2. Routage BGP

Exemple de configuration pour l'AS 65001 :

```cisco
router bgp 65001
neighbor 10.0.0.2 remote-as 65002
network 192.168.10.0 mask 255.255.255.0
```

Vérification :

```cisco
show ip bgp summary
show ip bgp
show ip route bgp
```

### 3. Configuration VLAN et Trunk

```cisco
vlan 10
name ADMINISTRATION

vlan 20
name INFORMATIQUE

vlan 30
name DIRECTION
```

Configuration d'un port Trunk :

```cisco
interface fa0/1
switchport mode trunk
```

Vérification :

```cisco
show vlan brief
show interfaces trunk
```

### 4. Sécurité Port Security

```cisco
interface fa0/2
switchport mode access
switchport port-security
switchport port-security mac-address sticky
```

Vérification :

```cisco
show port-security
show port-security interface fa0/2
```

### 5. Configuration ACL

Exemple de filtrage SSH autorisant une adresse IP spécifique :

```cisco
access-list 100 permit tcp host 192.168.10.10 any eq 22
access-list 100 deny tcp any any eq 22
access-list 100 permit ip any any
```

Vérification :

```cisco
show access-lists
show ip interface
```

*L'ACL doit être appliquée sur l'interface et dans le sens adaptés à la topologie.*

### 6. NAT Overload (PAT)

```cisco
access-list 1 permit 192.168.10.0 0.0.0.255

interface g0/0
ip nat inside

interface g0/1
ip nat outside

ip nat inside source list 1 interface g0/1 overload
```

Vérification :

```cisco
show ip nat translations
show ip nat statistics
```

### 7. Services DHCP

```cisco
ip dhcp excluded-address 192.168.10.1 192.168.10.10

ip dhcp pool LAN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8
```

Vérification :

```cisco
show ip dhcp binding
show ip dhcp pool
```

---

## 🧪 Tests de validation

Les scénarios suivants permettent de vérifier le fonctionnement des trois infrastructures.

| Laboratoire | Test                              | Résultat observé                                  |
| ----------- | --------------------------------- | ------------------------------------------------- |
| CCNA 1      | Ping entre PC de VLAN différents  | Connectivité inter-VLAN réussie                   |
| CCNA 1      | Vérification des VLAN et Trunk    | Segmentation réseau opérationnelle                |
| CCNA 1      | Connexion SSH                     | Accès administratif sécurisé                      |
| CCNA 2      | Communication entre Sfax et Tunis | Connectivité inter-sites réussie                  |
| CCNA 2      | Vérification NAT/PAT              | Traduction des adresses fonctionnelle             |
| CCNA 2      | Test des ACL SSH                  | Accès autorisé uniquement depuis l'IP prévue      |
| CCNA 2      | Test DHCP                         | Attribution correcte après correction du pool     |
| Télécom     | Vérification des voisins BGP      | Session BGP établie                               |
| Télécom     | Vérification des routes           | Préfixes attendus reçus et annoncés               |
| Télécom     | Coupure d'un lien                 | Convergence OSPF observée en moins de 30 secondes |

**Remarque :** les résultats présentés correspondent aux tests déclarés pour ces laboratoires. Les fichiers de simulation et les captures d'écran permettent de les documenter et de les vérifier.

## 🔧 Dépannage et vérification

Commandes utiles pour diagnostiquer les problèmes réseau :

| Problème         | Commandes                  |
| ---------------- | -------------------------- |
| Voisinage OSPF   | `show ip ospf neighbor`    |
| Session BGP      | `show ip bgp summary`      |
| Table de routage | `show ip route`            |
| VLAN             | `show vlan brief`          |
| Trunk            | `show interfaces trunk`    |
| ACL              | `show access-lists`        |
| NAT              | `show ip nat translations` |
| DHCP             | `show ip dhcp binding`     |
| Interfaces       | `show ip interface brief`  |
| Configuration    | `show running-config`      |

## 📂 Structure du dépôt

```text
cisco-enterprise-network-labs/
│
├── README.md
│
├── CCNA1_VLANs_OSPF.pkt
│   └── Topologie du réseau local segmenté
│
├── CCNA2_WAN_ACLs_NAT.pkt
│   └── Topologie du réseau multi-sites
│
├── Mini_Operator_BGP_Redundancy.pkt
│   └── Topologie du mini-opérateur télécom
│
├── configs/
│   ├── R1_SFAX.cfg
│   ├── R4_ORANGE_BGP.cfg
│   └── ...
│
├── docs/
│   ├── CCNA1_Report.pdf
│   ├── CCNA2_Report.pdf
│   └── Telecom_Report.pdf
│
└── screenshots/
    ├── ccna1_topology.png
    ├── ccna1_vlan.png
    ├── ccna2_topology.png
    ├── ccna2_ospf.png
    ├── telecom_topology.png
    └── telecom_bgp.png
```

*Cette structure est indicative : adapte les noms aux fichiers réellement présents dans ton dépôt.*

## 📥 Utilisation

1. Installer Cisco Packet Tracer.
2. Cloner le dépôt GitHub :

```bash
git clone https://github.com/emna401/cisco-enterprise-network-labs.git
```

3. Accéder au dossier :

```bash
cd cisco-enterprise-network-labs
```

4. Ouvrir le fichier `.pkt` correspondant au laboratoire souhaité.
5. Examiner les équipements et les connexions.
6. Consulter les configurations dans `configs/`.
7. Exécuter les commandes de vérification.
8. Reproduire les scénarios de test.

## 📚 Compétences développées

- Conception et segmentation des réseaux LAN.
- Configuration des VLAN et du protocole 802.1Q.
- Routage inter-VLAN.
- Routage dynamique OSPF.
- Routage inter-domaine BGP.
- Interconnexion des réseaux multi-sites.
- Configuration NAT/PAT.
- Filtrage réseau avec ACL standards et étendues.
- Sécurisation des ports avec Port Security.
- Administration distante avec SSH.
- Configuration DHCP et DNS.
- Redondance et convergence réseau.
- Dépannage et analyse des incidents réseau.
- Documentation technique des infrastructures.

## ⚠️ Environnement et limites

Ces laboratoires sont des simulations pédagogiques réalisées avec Cisco Packet Tracer. Les fonctionnalités disponibles et les commandes prises en charge dépendent des modèles d'équipements et de la version du simulateur.

Les topologies ne représentent pas une infrastructure de production réelle et les configurations doivent être adaptées avant toute utilisation sur des équipements physiques.

## 👩‍💻 Auteur

**Emna Daoud**

Étudiante en Master Professionnel Audit et Sécurité Informatique, intéressée par l'administration réseau, la sécurité des infrastructures et la cybersécurité.

- **GitHub :** [github.com/emna401](https://github.com/emna401)
- **LinkedIn :** [linkedin.com/in/daoud-emna](https://www.linkedin.com/in/daoud-emna)
- **Portfolio :** [emna-portfolio.netlify.app](https://emna-portfolio.netlify.app)

---

\<p align="center">
&#x20; \<strong>🌐 Designing, Configuring and Securing Enterprise Network Infrastructures\</strong>
\</p>
