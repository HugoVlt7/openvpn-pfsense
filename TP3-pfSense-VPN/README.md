<h1 align="center">TP - VPN SSL client-to-site avec pfSense et OpenVPN</h1>

<p align="center">
  Accès sécurisé d'un salarié nomade au LAN de l'entreprise à travers un tunnel OpenVPN.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/pfSense-2.9.2-blue" alt="pfSense 2.9.2">
  <img src="https://img.shields.io/badge/OpenVPN-SSL%2FTLS-orange" alt="OpenVPN">
  <img src="https://img.shields.io/badge/Proxmox-VE-E57000" alt="Proxmox VE">
  <img src="https://img.shields.io/badge/BTS-SIO%20SISR-green" alt="BTS SIO SISR">
</p>

<p align="center">
  <img src="images/00-schema-reseau.png" alt="Schéma réseau" width="750">
</p>

## 👨‍💻 Informations générales

| | |
|---|---|
| **Auteur** | Hugo VOLANT |
| **Formation** | BTS SIO 2 |
| **Module** | B2 SISR |
| **Matériel** | Proxmox VE, VM pfSense 2.9.2, VM Debian 13, VM Windows 11 |

## Sommaire

| Partie | Contenu |
|---|---|
| 0 | [Contextualisation](#contextualisation) et [schéma réseau](#schéma-réseau-et-mise-en-place) |
| 1 | [Installation de pfSense](#partie-1---installation-de-pfsense) |
| 2 | [Certificats et utilisateur](#partie-2---certificats-et-utilisateur) |
| 3 | [Serveur OpenVPN](#partie-3---serveur-openvpn) |
| 4 | [Règles de pare-feu](#partie-4---règles-de-pare-feu) |
| 5 | [Export et configuration du client](#partie-5---export-et-configuration-du-client) |
| 6 | [Validation et tests](#partie-6---validation-et-tests) |
| 7 | [Conclusion](#conclusion) |

## Contextualisation

Un salarié qui travaille à distance doit pouvoir accéder au réseau de l'entreprise depuis chez lui et de façon sécurisée. Pour ça nous allons mettre en place un VPN SSL client-to-site avec OpenVPN directement sur le pare-feu pfSense de l'entreprise.

On va installer pfSense puis créer une autorité de certification et un serveur OpenVPN. Ensuite on exporte la configuration pour le client et on vérifie que le PC nomade arrive bien à joindre le LAN de l'entreprise à travers le tunnel.

> [!NOTE]
> Dans ce TP Internet correspond au réseau de la salle en **192.168.20.0/24**. Le pfSense du lycée en 192.168.20.254 joue le rôle de la box du domicile.

### Principe

Le PC nomade ouvre un tunnel chiffré en SSL/TLS vers l'adresse WAN de pfSense. Une fois connecté il reçoit une adresse dans le réseau du tunnel en 10.10.10.0/24 et il peut joindre le LAN comme s'il était dans l'entreprise.

Le client doit s'authentifier de deux façons :

- avec un **certificat** signé par l'autorité de certification de pfSense
- avec un **identifiant et un mot de passe**

## Schéma réseau et mise en place

| Zone | Bridge | Réseau | Adresse pfSense |
|---|---|---|---|
| WAN (Internet) | vmbr0 | 192.168.20.0/24 | 192.168.20.32 en DHCP |
| LAN entreprise | vmbr40 | 192.168.1.0/24 | 192.168.1.1 |
| Tunnel VPN | - | 10.10.10.0/24 | 10.10.10.1 |

| Machine | Type | Bridge | Adresse IP | Rôle |
|---|---|---|---|---|
| pfSense-VPN | VM pfSense 2.9.2 | vmbr0 et vmbr40 | voir au-dessus | Pare-feu et serveur OpenVPN |
| debianNAS | VM Debian 13 | vmbr40 | 192.168.1.10 fixe | Serveur du LAN et poste d'admin |
| WIN11 | VM Windows 11 | vmbr0 | 192.168.20.97 en DHCP | PC nomade |

> [!NOTE]
> vmbr40 est un bridge interne qui n'est relié à aucune carte physique. Pour passer du WAN au LAN on est donc obligé de passer par pfSense.

> [!WARNING]
> Le réseau du domicile ne doit pas être le même que le LAN de l'entreprise. Sinon le PC croit que le LAN est chez lui et n'envoie pas les paquets dans le tunnel. Ici le PC nomade est en 192.168.20.x et le LAN en 192.168.1.x donc il n'y a pas de conflit.

## Partie 1 - Installation de pfSense

### 1.1 - Création de la VM

Dans Proxmox on crée d'abord le bridge **vmbr40** dans **Nœud > System > Network > Create > Linux Bridge**. On laisse les champs IPv4/CIDR, Gateway et Bridge ports vides puis on clique sur **Apply Configuration**.

La VM pfSense a deux cartes réseau VirtIO. **net0** est sur vmbr0 pour le WAN et **net1** est sur vmbr40 pour le LAN. On décoche l'option Firewall de Proxmox sur les deux cartes car c'est pfSense qui s'occupe du filtrage.

### 1.2 - Installation

On démarre sur l'ISO Netgate Installer. L'installeur détecte bien les deux cartes avec vtnet0 en WAN et vtnet1 en LAN.

<p align="center"><img src="images/01-assignation-interfaces.png" alt="Assignation des interfaces" width="600"></p>

Avec **Assign/Configure** on laisse le WAN en DHCP et on met le LAN en statique en **192.168.1.1/24**. On désactive aussi le serveur DHCP sur le LAN.

> [!IMPORTANT]
> La consigne interdit de distribuer des adresses avec notre pfSense pour ne pas perturber le réseau du lycée. pfSense reçoit seulement une adresse sur son WAN mais il n'en distribue aucune.

Ensuite on choisit **Install CE** en version 2.9.2 avec ZFS. À la fin de l'installation on retire l'ISO et on redémarre la VM.

<p align="center"><img src="images/02-console-pfsense.png" alt="Console pfSense après installation" width="650"></p>

Le WAN a récupéré l'adresse **192.168.20.32** grâce au DHCP du lycée et le LAN est bien en **192.168.1.1**. Le message d'erreur sur le kernel n'empêche pas pfSense de démarrer.

### 1.3 - Machine du LAN

On reprend la Debian 13 de l'ancien TP et on passe sa carte sur vmbr40. Comme il n'y a pas de DHCP dans le LAN elle se retrouve avec une adresse en **169.254.x.x**. C'est une adresse APIPA que la machine se donne toute seule quand personne ne lui répond.

On a d'abord essayé avec nmcli mais la carte ens18 était en **non-géré**. Elle était déclarée en DHCP dans le fichier **/etc/network/interfaces** donc NetworkManager ne la touchait pas.

On modifie donc directement ce fichier avec **sudo nano /etc/network/interfaces**. On remplace **inet dhcp** par **inet static** et on ajoute l'adresse **192.168.1.10/24** et la passerelle **192.168.1.1**. On met aussi pfSense comme DNS dans **/etc/resolv.conf** puis on redémarre le réseau avec **sudo systemctl restart networking**.

### 1.4 - Assistant de configuration

Depuis la Debian on va sur **https://192.168.1.1** et on se connecte avec le compte admin.

<p align="center"><img src="images/03-premier-login.png" alt="Connexion à pfSense" width="600"></p>

| Paramètre | Valeur |
|---|---|
| Hostname | pfSense-VPN |
| Domaine | entreprise.local |
| Fuseau horaire | Europe/Paris |
| WAN | DHCP |
| LAN | 192.168.1.1/24 |

Sur la page du WAN on décoche **Block RFC1918 Private Networks** et **Block bogon networks**.

<p align="center"><img src="images/04-wan-rfc1918-bogon.png" alt="RFC1918 et bogon décochés" width="750"></p>

> [!WARNING]
> Notre Internet est en 192.168.20.0/24 qui est une plage privée. Si on laisse la case cochée pfSense bloque tout ce qui vient du réseau de la salle et donc aussi la connexion VPN du client.

<p align="center"><img src="images/05-dashboard.png" alt="Tableau de bord" width="650"></p>

On vérifie aussi dans **Services > DHCP Server > LAN** que le serveur DHCP est bien désactivé.

<p align="center"><img src="images/06-dhcp-lan-desactive.png" alt="Serveur DHCP du LAN désactivé" width="600"></p>

## Partie 2 - Certificats et utilisateur

### 2.1 - Autorité de certification

Dans **System > Certificates > Authorities > Add** on crée l'autorité de certification.

| Paramètre | Valeur |
|---|---|
| Descriptive name | CA-OpenVPN-B2 |
| Method | Create an internal Certificate Authority |
| Key type | RSA 2048 |
| Digest | SHA256 |
| Lifetime | 3650 jours |
| Common Name | CA-openvpn |
| Pays / Ville / Organisation | FR / Cambrai / Saint Luc |

<p align="center"><img src="images/07-autorite-certification.png" alt="Autorité de certification" width="750"></p>

> [!NOTE]
> La CA c'est la signature de confiance du VPN. Le serveur et les clients acceptent seulement les certificats qu'elle a signés. Un certificat qui vient d'ailleurs sera refusé même avec le bon mot de passe.

### 2.2 - Certificat du serveur

Dans **System > Certificates > Certificates > Add/Sign** on crée le certificat du serveur VPN.

| Paramètre | Valeur |
|---|---|
| Method | Create an internal Certificate |
| Descriptive name | VPN-AccesDistant |
| Certificate authority | CA-OpenVPN-B2 |
| Key type / Digest | RSA 2048 / SHA256 |
| Certificate Type | Server Certificate |

<p align="center"><img src="images/08-certificat-serveur-type.png" alt="Type Server Certificate" width="700"></p>

> [!CAUTION]
> Il faut bien choisir **Server Certificate** et pas User Certificate. Le client vérifie que le certificat d'en face est bien celui d'un serveur sinon il refuse de se connecter.

### 2.3 - Utilisateur VPN

Dans **System > User Manager > Users > Add** on crée le compte de l'utilisateur nomade. On coche **Create a user certificate** pour lui générer son propre certificat signé par notre CA.

| Paramètre | Valeur |
|---|---|
| Username | client |
| Groupe | aucun |
| Certificate | Create a user certificate coché |
| Descriptive name | certificat-client |
| Certificate authority | CA-OpenVPN-B2 |
| Key type | RSA 2048 |

<p align="center"><img src="images/09-utilisateur-client.png" alt="Création de l'utilisateur client" width="650"></p>

> [!NOTE]
> Ici « client » c'est le nom du compte de l'utilisateur et pas le logiciel OpenVPN. On ne le met pas dans le groupe admins car il sert seulement pour le VPN. Comme chaque utilisateur a son propre certificat on peut révoquer seulement le sien si son PC est perdu ou volé.

## Partie 3 - Serveur OpenVPN

On crée le serveur dans **VPN > OpenVPN > Servers > Add**.

### 3.1 - General Information

| Paramètre | Valeur |
|---|---|
| Description | VPN clients |
| Server mode | Remote Access (SSL/TLS + User Auth) |
| Backend for authentication | Local Database |
| Device mode | tun |
| Protocol | UDP on IPv4 only |
| Interface | WAN |
| Local port | 1194 |

<p align="center"><img src="images/10-openvpn-general-information.png" alt="Bloc General Information" width="700"></p>

> [!TIP]
> Le mode **SSL/TLS + User Auth** c'est ce qui donne la double authentification. Le client doit avoir le certificat et aussi connaître l'identifiant et le mot de passe.

### 3.2 - Cryptographic Settings

| Paramètre | Valeur |
|---|---|
| TLS Configuration | Use a TLS Key générée automatiquement |
| TLS Key Usage Mode | TLS Authentication |
| Peer Certificate Authority | CA-OpenVPN-B2 |
| Server certificate | VPN-AccesDistant |
| DH Parameter Length | 2048 |
| Data Encryption Algorithms | AES-256-GCM, AES-128-GCM, CHACHA20-POLY1305 |
| Fallback Data Encryption Algorithm | AES-256-CBC |
| Auth digest algorithm | SHA256 |
| Strict User-CN Matching | Coché |

<p align="center"><img src="images/11-openvpn-cryptographic-settings.png" alt="Bloc Cryptographic Settings" width="750"></p>

> [!NOTE]
> La **clé TLS** signe chaque paquet. Si un paquet n'a pas cette signature pfSense l'ignore avant même de vérifier l'identifiant. Ça protège le serveur contre les scans et les attaques.

> [!NOTE]
> Le tuto IT-Connect utilise AES-256-CBC mais sur pfSense 2.9 le client et le serveur se mettent d'accord sur un algorithme GCM qui est plus récent. AES-256-CBC reste seulement en secours pour les vieux clients.

> [!TIP]
> **Strict User-CN Matching** oblige le nom d'utilisateur à correspondre au certificat. Un utilisateur ne peut donc pas se connecter avec le certificat de quelqu'un d'autre.

### 3.3 - Tunnel Settings

| Paramètre | Valeur |
|---|---|
| IPv4 Tunnel Network | 10.10.10.0/24 |
| Redirect IPv4 Gateway | Décoché |
| IPv4 Local network | 192.168.1.0/24 |
| Concurrent connections | 10 |
| Inter-client communication | Décoché |
| Topology | Subnet |

<p align="center"><img src="images/12-openvpn-tunnel-settings.png" alt="Bloc Tunnel Settings" width="750"></p>

> [!NOTE]
> Comme Redirect IPv4 Gateway est décoché on est en **split tunnel**. Seul le trafic vers le LAN 192.168.1.0/24 passe dans le VPN et Internet passe toujours par la box du domicile. Si on coche la case tout le trafic passe par l'entreprise et on est en **full tunnel**.

> [!NOTE]
> Dans le tuto la topologie est en net30 avec un /30 par client. Cette option est dépréciée dans les nouvelles versions d'OpenVPN donc on garde **Subnet** où chaque client a une seule adresse dans le /24.

### 3.4 - Advanced Configuration

Dans Custom options on ajoute **auth-nocache**.

> [!TIP]
> auth-nocache empêche le client de garder l'identifiant et le mot de passe en mémoire une fois connecté. Si le PC nomade est infecté le mot de passe ne peut pas être récupéré.

On enregistre et le serveur apparaît dans la liste avec ses paramètres.

<p align="center"><img src="images/13-openvpn-liste-serveurs.png" alt="Liste des serveurs OpenVPN" width="750"></p>

## Partie 4 - Règles de pare-feu

### 4.1 - Règle WAN

Dans **Firewall > Rules > WAN** on autorise les connexions vers le serveur VPN.

| Action | Protocole | Source | Destination | Port | Description |
|---|---|---|---|---|---|
| Pass | UDP | any | WAN address | 1194 (OpenVPN) | Autorisation OpenVPN |

<p align="center"><img src="images/14-regle-wan-openvpn.png" alt="Règle WAN" width="750"></p>

> [!IMPORTANT]
> Sans cette règle pfSense bloque les paquets du client et le tunnel ne peut jamais se monter.

### 4.2 - Règles OpenVPN

Une fois le serveur créé un onglet OpenVPN apparaît dans les règles. C'est lui qui décide ce que les clients VPN ont le droit de faire dans le LAN.

| Action | Protocole | Source | Destination | Port | Description |
|---|---|---|---|---|---|
| Pass | ICMP | 10.10.10.0/24 | LAN subnets | * | Ping depuis le VPN |
| Pass | TCP | 10.10.10.0/24 | 192.168.1.10 | 22 (SSH) | SSH vers Debian |

<p align="center"><img src="images/15-regles-openvpn.png" alt="Règles de l'onglet OpenVPN" width="750"></p>

> [!TIP]
> On autorise seulement ce dont on a besoin et pas un any vers any. C'est le principe du moindre privilège. Tout le reste est bloqué par défaut.

## Partie 5 - Export et configuration du client

### 5.1 - Export de la configuration

On installe le paquet **openvpn-client-export** dans **System > Package Manager > Available Packages**. Ensuite on va dans **VPN > OpenVPN > Client Export**.

| Paramètre | Valeur |
|---|---|
| Remote Access Server | VPN clients UDP4:1194 |
| Host Name Resolution | Interface IP Address |
| Additional configuration options | auth-nocache |

On clique sur **Save as default**. En bas de la page on retrouve l'utilisateur client avec son certificat et plusieurs façons de récupérer la configuration. On peut télécharger seulement le fichier .ovpn ou directement un installateur Windows qui contient déjà la configuration.

<p align="center"><img src="images/16-openvpn-client-export.png" alt="Page Client Export" width="750"></p>

Le fichier .ovpn contient la ligne **remote 192.168.20.32 1194 udp4**. C'est l'adresse WAN de pfSense que le client va contacter.

> [!CAUTION]
> Ce fichier contient le certificat et la clé privée de l'utilisateur. En entreprise il faut l'envoyer par un moyen sécurisé puis le supprimer.

> [!NOTE]
> La VM Windows est côté WAN et ne peut pas accéder à l'interface de pfSense. La Debian n'a pas Internet donc on ne peut pas s'envoyer le fichier non plus. On a donc mis la carte de la VM Windows sur vmbr40 le temps de télécharger le fichier puis on l'a remise sur vmbr0. Comme ça on n'ouvre pas l'interface d'administration sur le WAN.

### 5.2 - Avant le VPN

Le PC nomade est sur vmbr0 avec l'adresse 192.168.20.97 et la passerelle 192.168.20.254. Pour l'instant il n'arrive pas à joindre le LAN de l'entreprise.

<p align="center"><img src="images/17-ping-avant-vpn.png" alt="Ping vers le LAN en échec avant le VPN" width="600"></p>

### 5.3 - Connexion

On installe **OpenVPN Community** sur la VM Windows. On fait clic droit sur l'icône OpenVPN puis **Importer un fichier** et on choisit le .ovpn. Ensuite clic droit puis **Connecter** et on rentre l'identifiant client et son mot de passe.

<p align="center"><img src="images/18-openvpn-connecte.png" alt="OpenVPN connecté" width="450"></p>

## Partie 6 - Validation et tests

### 6.1 - Adresse du tunnel

<p align="center"><img src="images/19-ipconfig-apres-vpn.png" alt="ipconfig après la connexion" width="700"></p>

La carte TAP-Windows a l'adresse **10.10.10.2** avec un masque en 255.255.255.0. Il n'y a pas de passerelle par défaut sur cette carte donc on est bien en split tunnel.

> [!NOTE]
> On voit « DHCP activé : Oui » et « Serveur DHCP : 10.10.10.0 » mais ce n'est pas un vrai serveur DHCP. C'est le pilote TAP d'OpenVPN qui fait semblant à l'intérieur du PC pour appliquer l'adresse donnée par pfSense. La consigne est donc respectée.

### 6.2 - Table de routage

<p align="center"><img src="images/20-route-print-apres-vpn.png" alt="route print après la connexion" width="700"></p>

Avec **route print** on voit que le réseau 192.168.1.0/24 passe par 10.10.10.1 donc par le tunnel. La route par défaut passe toujours par 192.168.20.254 donc Internet ne passe pas dans le VPN.

### 6.3 - Ping et tracert

<p align="center"><img src="images/21-ping-tracert-apres-vpn.png" alt="Ping et tracert vers le LAN" width="700"></p>

pfSense répond avec un TTL de 64 et la Debian avec un TTL de 63. Le paquet vers la Debian a donc traversé un routeur qui est pfSense. Le tracert le confirme car il passe d'abord par 10.10.10.1 avant d'arriver sur 192.168.1.10.

### 6.4 - Côté pfSense

Dans **Status > OpenVPN** on voit que le serveur a bien 1 client connecté.

<p align="center"><img src="images/22-status-openvpn.png" alt="Status OpenVPN avec le client connecté" width="750"></p>

On retrouve l'utilisateur client avec sa vraie adresse 192.168.20.97 et son adresse dans le tunnel 10.10.10.2. La colonne Cipher affiche **AES-256-GCM** ce qui confirme que le client et le serveur se sont mis d'accord sur un algorithme GCM et pas sur AES-256-CBC.

### 6.5 - Bilan des tests

| Test | Résultat attendu | Résultat |
|---|---|---|
| ping 192.168.1.10 sans VPN | Échec | ✅ Conforme |
| Connexion OpenVPN | Adresse en 10.10.10.x | ✅ Conforme |
| route print | 192.168.1.0/24 via 10.10.10.1 | ✅ Conforme |
| Route par défaut | Via 192.168.20.254 | ✅ Conforme |
| ping 192.168.1.1 et 192.168.1.10 | Réponse | ✅ Conforme |
| tracert 192.168.1.10 | Passe par 10.10.10.1 | ✅ Conforme |
| Status > OpenVPN | Client connecté | ✅ Conforme |

## Conclusion

Le VPN fonctionne. Le PC nomade se connecte au pfSense de l'entreprise avec son certificat et son mot de passe. Il reçoit une adresse dans le tunnel et il peut joindre le LAN mais seulement pour les services qu'on a autorisés. Grâce au split tunnel seul le trafic pour l'entreprise passe dans le VPN.

Dans une vraie entreprise le WAN de pfSense aurait une IP publique fixe. On pourrait aussi relier l'authentification à l'Active Directory, ajouter une double authentification ou passer en full tunnel pour contrôler tout le trafic des salariés à distance.

---

<details>
<summary><b>Fichiers du dossier</b></summary>

| Fichier | Contenu |
|---|---|
| `README.md` | Ce compte rendu |
| `images/` | Captures d'écran du TP (00 à 22) |
| `schema-tp-vpn-openvpn.drawio` | Schéma réseau modifiable dans draw.io |

</details>
