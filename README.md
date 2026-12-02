<h1 align="center">TP B2 - VPN SSL client-to-site avec pfSense et OpenVPN</h1>

<p align="center">
  Compte rendu de TP réalisé sur Proxmox VE : accès sécurisé d'un salarié nomade au LAN de l'entreprise avec OpenVPN.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/pfSense-2.9.2-blue" alt="pfSense 2.9.2">
  <img src="https://img.shields.io/badge/OpenVPN-SSL%2FTLS-orange" alt="OpenVPN">
  <img src="https://img.shields.io/badge/Proxmox-VE-E57000" alt="Proxmox VE">
  <img src="https://img.shields.io/badge/BTS-SIO%20SISR-green" alt="BTS SIO SISR">
</p>

<p align="center">
  <img src="TP3-pfSense-VPN/images/00-schema-reseau.png" alt="Schéma réseau" width="750">
</p>

## Sommaire

| Partie | Contenu | Compte rendu |
|---|---|---|
| 1 | Installation de pfSense sur Proxmox (WAN, LAN, DHCP désactivé) | [Ouvrir](TP3-pfSense-VPN/README.md#partie-1---installation-de-pfsense) |
| 2 | Autorité de certification, certificat serveur et utilisateur | [Ouvrir](TP3-pfSense-VPN/README.md#partie-2---certificats-et-utilisateur) |
| 3 | Configuration du serveur OpenVPN | [Ouvrir](TP3-pfSense-VPN/README.md#partie-3---serveur-openvpn) |
| 4 | Règles de pare-feu WAN et OpenVPN | [Ouvrir](TP3-pfSense-VPN/README.md#partie-4---règles-de-pare-feu) |
| 5 | Export de la configuration et connexion du client | [Ouvrir](TP3-pfSense-VPN/README.md#partie-5---export-et-configuration-du-client) |
| 6 | Tests : ipconfig, route print, ping, tracert, Status OpenVPN | [Ouvrir](TP3-pfSense-VPN/README.md#partie-6---validation-et-tests) |

👉 **[Lire le compte rendu complet](TP3-pfSense-VPN/README.md)**

## Plan d'adressage

| Zone | Réseau | Adresse pfSense |
|---|---|---|
| WAN (réseau de la salle) | 192.168.20.0/24 | 192.168.20.32 |
| LAN entreprise | 192.168.1.0/24 | 192.168.1.1 |
| Tunnel VPN | 10.10.10.0/24 | 10.10.10.1 |

## Technologies utilisées

| Rôle | Outil |
|---|---|
| Virtualisation | Proxmox VE |
| Pare-feu / serveur VPN | pfSense CE 2.9.2 |
| VPN | OpenVPN (SSL/TLS, UDP 1194) |
| Client nomade | Windows 11 + OpenVPN GUI |
| Serveur du LAN | Debian 13 |
