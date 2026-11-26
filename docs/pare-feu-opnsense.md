# Segmentation réseau et filtrage avec OPNsense

Deuxième partie du lab NexaCorp : les postes de travail sont placés dans un réseau séparé des serveurs, et **tout le trafic passe par un pare-feu OPNsense** qui n'autorise que le strict nécessaire.

[← Retour au README](../README.md)

---

## Architecture

```mermaid
flowchart TB
    NET(("Internet"))
    FW["OPNsense 26.7<br/>WAN em0 : 10.0.2.15 (NAT)<br/>LAN em1 : 192.168.56.1<br/>OPT1 em2 : 192.168.20.1"]
    subgraph SRV["Réseau SERVEURS – 192.168.56.0/24"]
        DC["DC01<br/>192.168.56.10"]
    end
    subgraph PST["Réseau POSTES – 192.168.20.0/24"]
        PC["PC-RH01<br/>DHCP 192.168.20.100-200"]
    end
    NET --- FW
    FW --- SRV
    FW --- PST
```

| Interface | Rôle | Adresse | Réseau VirtualBox |
|---|---|---|---|
| WAN (em0) | Sortie Internet | 10.0.2.15 (DHCP) | NAT |
| LAN (em1) | Réseau des serveurs | 192.168.56.1/24 | Host-only |
| OPT1 (em2) | Réseau des postes | 192.168.20.1/24 | Réseau interne « POSTES » |

> En entreprise, ces réseaux seraient des **VLAN** transportés sur un lien **trunk 802.1Q**. Dans VirtualBox, chaque réseau est simulé par une carte réseau dédiée ; la logique de segmentation et de filtrage est identique.

Le poste n'a **plus de carte NAT** : il ne peut pas contourner le pare-feu.

![Interfaces OPNsense](../captures/10-opnsense-interfaces.png)

---

## Réalisation

### 1. Installation et adressage
- Image officielle `OPNsense-26.7-dvd-amd64.iso.bz2`, **empreinte SHA256 vérifiée** avant installation.
- Assignation des interfaces et adressage depuis la console.

### 2. Accès Internet de DC01 et redirecteur DNS
Avant le pare-feu, DC01 n'avait pas d'accès Internet : le DNS du domaine ne résolvait pas les noms externes, et les postes ne pouvaient pas naviguer.

```powershell
New-NetRoute -InterfaceAlias "Ethernet" -DestinationPrefix "0.0.0.0/0" -NextHop 192.168.56.1
Add-DnsServerForwarder -IPAddress 192.168.56.1
Resolve-DnsName google.com
```

![DC01 : Internet et DNS via le pare-feu](../captures/11-dc01-internet-dns.png)

### 3. Incident : le poste ne reçoit pas d'adresse
| Étape | Constat |
|---|---|
| `ipconfig` sur le poste | Adresse **169.254.x.x** → aucune réponse DHCP |
| Couches 1-2 | Poste et pare-feu sur le même réseau, câbles connectés |
| Configuration DHCP (Dnsmasq) | Plage OPT1 présente, mais **service limité à l'interface LAN** |
| Correction | Ajout de **OPT1** aux interfaces du service |
| Vérification | Poste en **192.168.20.142**, passerelle 192.168.20.1 |

| Cause | Résultat |
|---|---|
| ![Dnsmasq limité au LAN](../captures/12-dhcp-cause-lan-seul.png) | ![Adresse DHCP obtenue](../captures/13-poste-ip-dhcp.png) |

### 4. Règles de filtrage – refus par défaut
Sans règle sur OPT1, **tout est bloqué**. Seuls les flux nécessaires vers le contrôleur de domaine sont ouverts, à l'aide d'**alias** (un seul endroit à modifier si une adresse ou un port change).

**Alias**

| Nom | Type | Contenu |
|---|---|---|
| `DC01` | Host(s) | 192.168.56.10 |
| `PORTS_AD` | Port(s) | 53, 88, 123, 135, 389, 445, 464, 3268, 49152:65535 |

**Règles (interface OPT1, entrée)**

| # | Action | Protocole | Source | Destination | Port | Rôle |
|---|---|---|---|---|---|---|
| 1 | Pass | ICMP | OPT1 net | DC01 | – | Diagnostic (ping) |
| 2 | Pass | TCP/UDP | OPT1 net | DC01 | PORTS_AD | Services du domaine |
| – | Block | tout | tout | tout | – | Refus par défaut |

| Port | Service | Utilité à l'ouverture de session |
|---|---|---|
| 53 | DNS | Trouver le contrôleur de domaine |
| 123 | NTP | Synchroniser l'heure (Kerberos refuse un décalage > 5 min) |
| 88 / 464 | Kerberos | Authentification / changement de mot de passe |
| 389 / 3268 | LDAP / catalogue global | Lire le compte et les groupes |
| 445 | SMB | GPO (SYSVOL) et partages |
| 135 + 49152-65535 | RPC | Services Windows du domaine |

![Alias PORTS_AD](../captures/15-alias-ports-ad.png)

Le **TTL passe de 128 à 127** : preuve que le paquet traverse le pare-feu.

![Ping via le pare-feu](../captures/14-ping-via-pare-feu.png)

### 5. Incident : « domaine non disponible »
La connexion d'un utilisateur du domaine échouait alors que le ping fonctionnait.
Le **Live View** du pare-feu (filtre `src contains 192.168.20.142`) montrait les requêtes **bloquées par la règle « Default deny »** : la règle des services AD n'était pas en place.
Après création de la règle 2, l'utilisatrice `smartin` s'est connectée au domaine depuis le poste.

![Blocages dans le Live View](../captures/16-live-view-blocages.png)

### 6. Validation de bout en bout
Connectée sur PC-RH01 (réseau POSTES, derrière le pare-feu), l'utilisatrice `smartin` (groupe `GG_RH`) :

| Test | Attendu | Résultat |
|---|---|---|
| `\\DC01\RH` | Accès autorisé | ✅ Dossier ouvert |
| `\\DC01\Comptabilite` | Accès refusé | ✅ « Vous n'avez pas l'autorisation d'accéder » |

Le pare-feu laisse passer SMB (445) vers DC01, et ce sont les **droits NTFS par groupe** qui décident de l'accès : deux couches de contrôle complémentaires.

| Accès RH autorisé | Accès Comptabilité refusé |
|---|---|
| ![Accès RH](../captures/17-smartin-acces-rh-autorise.png) | ![Accès Comptabilité refusé](../captures/18-smartin-acces-comptabilite-refuse.png) |

---

## Compétences démontrées
- Installation et configuration d'un pare-feu **OPNsense**
- **Segmentation** réseau serveurs / postes, plan d'adressage
- **DHCP** (Dnsmasq) et **DNS** (redirecteur AD → pare-feu)
- Règles de filtrage en **refus par défaut**, **alias**, moindre privilège réseau
- **Diagnostic** méthodique (ipconfig, ping, TTL, journaux du pare-feu)
- Connaissance des **ports nécessaires à Active Directory**

## Prochaines étapes
- [ ] Accès Internet contrôlé pour les postes (HTTP/HTTPS uniquement, vers l'extérieur)
- [ ] Réseau d'attaque isolé (Kali) et vérification des règles avec Nmap
- [ ] VPN d'accès distant (WireGuard)
- [ ] Envoi des journaux du pare-feu vers un SIEM (Wazuh)
