---
title: "VirtualBox - Installation"
description: "Installation de VirtualBox et activation de la virtualisation sur Windows et Linux"
show_toc: true
---

# VirtualBox - Installation

La virtualisation est une technologie qui permet de simuler les fonctionnalités matérielles pour installer un ou plusieurs systèmes d'exploitation sur une seule machine physique.
Ces machines virtuelles peuvent être utiles dans de nombreux cas de figure. Par exemple pour tester un programme ou un service, et même pour analyser le comportement d'un programme dans le cadre de la sécurité informatique.
Dans cette ressource, tu vas installer le logiciel Oracle VirtualBox sur Windows et/ou sur Linux, selon ton Système d'Exploitation.
Il te permettra de gérer des [machines virtuelles](https://fr.wikipedia.org/wiki/Machine_virtuelle) (ou **VM** pour _Virtual Machine_).

![Ecran Windows 11 avec une fenêtre VirtualBox ayant un Os Ubuntu](images/virtualbox-ecran-windows.jpg)

> #### 🎯 Objectifs
> - ✅ Vérifier l'activation de la virtualisation sur un ordinateur
> - ✅ Modifier les paramètres dans le BIOS
> - ✅ Installer VirtualBox
> - ✅ Savoir installer une extension pour VirtualBox

## Qu'est-ce que la virtualisation ?

La virtualisation permet de créer plusieurs machines virtuelles (VM) à partir d'une machine physique. Plusieurs types de logiciel, qu'on appelle **Hyperviseur**, offrent ce type de fonctionnalités.

Tu auras plus tard dans ta formation un cours spécifique et plus approfondi sur ce sujet.
Ce qui suit est un résumé du concept de virtualisation pour t'aider à aborder le sujet.
{:.alert-info}

On peut différencier 2 types d'**hyperviseurs**

* Les hyperviseurs de type 1
Couche physique, c'est à dire installé comme un OS. Exemple : ESXi, Proxmox...
* Les hyperviseurs de type 2
Couche application, c'est à dire un logiciel tournant sur un OS. Exemple: VirtualBox, VMWare WorkStation...

Le rôle de l'**hyperviseur** est d'attribuer les ressources aux machines virtuelles qu'il héberge en fonction des besoins.

> Note : il est donc primordial de prendre en compte les ressources nécessaire à l'hyperviseur avant d'attribuer des ressources à une machine virtuelle !

La somme des ressources attribuées à l'ensemble des VM tournant simultanément doit être inférieure au total des ressources disponibles sur la machine physique, sinon l'hyperviseur ne peut plus continuer de fonctionner correctement.
{:.alert-warning}

Exemple : Si un hyperviseur possède 4 CPU avec 8 Go de RAM et 250 Go d'espace disque, il n'est pas envisageable de créer une machine virtuelle avec 8 CPU, 12 Go de RAM et 300Go d'espace disque.

## Présentation de VirtualBox

VirtualBox est un logiciel libre de virtualisation, c'est un hyperviseur de type 2, développé par Oracle (une société américaine spécialisée dans les systèmes de bases de données et applicatifs). Le [site web officiel](https://www.virtualbox.org/) contient toutes les informations nécessaires ainsi qu'une documentation.

Dans les pages suivantes tu vas trouver les informations sur l'installation de VirtualBox pour Windows et Linux.
Utilise les pages dont tu as besoin et passe les autres.

## Est-ce que la virtualisation est activée ?

Pour faire de la virtualisation et gérer des machines virtuelles, ton ordinateur doit pouvoir le faire au niveau **matériel**.
En effet, même si la virtualisation est un moyen de gérer plusieurs ordinateurs virtuellement, donc logiciellement, il faut que ton ordinateur physique soit capable de le faire.

Si la virtualisation n'est pas activée sur ton ordinateur, tu peux avoir un message de ce type : "La virtualisation matérielle VT-x/AMD-V n'est pas disponible sur votre système. Certains invités (comme OS/2 ou QNX) nécessitent cette fonctionnalité pour pouvoir démarrer".

**VT-x** est la virtualisation sur les processeurs de la marque Intel.
**AMD-V** est celle des processeurs AMD.
{:.alert-info}

**Comment connaitre la marque de mon processeur ?**
Tu a peut-être un sticker ou un autocollant avec la marque du processeur sur ton écran ou ton clavier.
Sinon un logo apparaît peut-être au démarrage de ton ordinateur.

## Vérification de l'activation de la virtualisation

<details markdown="1">
<summary>Windows</summary>

DISCLAIMER
Les expérimentations pratiques ont été testées sur une version Windows 11 Pro, avec une mise-à-jour 23H2. La langue du système est le Français, et le clavier est un clavier Français AZERTY.
Elles peuvent être reproduites avec une autre configuration d'ordinateur (autre version de Windows, autre mises-à-jour, autre langue), mais des différences peuvent alors apparaître et tu devras peut-être modifier les actions à effectuer.
{:.alert-info}

**Avec un processeur Intel** :

- Télécharge l'utilitaire d'identification du processeur Intel, que tu trouve [ici](https://www.intel.fr/content/www/fr/fr/download/12136/intel-processor-identification-utility-windows-version.html)
- Installe le avec la configuration par défaut
- À la fin de l'installation, clique sur **Exécuter**
- Accepte les "Conditions Générales d'utilisation"
- Clique sur **Non** pour le recueil des données
- Après cela, l'utilitaire analyse ton ordinateur. Au bout de quelques minutes, le résultat va s'afficher :

![Fenêtre du résultat de l'identification du processeur Intel](images/intel-identification.png)

- Clique sur **Technologies du processeur** :

![Technologie du processeur Intel](images/intel-technologies.png)

Si tu as une marque ☑️ devant **Technologies du processeur** alors la virtualisation est activée 🎉 !
Si ce n'est pas le cas, tu vas devoir activer la virtualisation.

**Avec un processeur AMD** :
- Télécharge l'utilitaire de vérification AMD [ici](https://download.amd.com/techdownloads/AMD-VwithRVI_Hyper-V_CompatibilityUtility.zip)
- Décompresse le fichier **zip** que tu as téléchargé
- Exécute le fichier **amdvhyperv.exe**
- Si la virtualisation est supportée par ton processeur, tu as le message `This system is compatible with Hyper-V. This AMD64 system supports AMD Virtualization (AMD-V) Technology`

</details>

<details markdown="1">
<summary>Linux</summary>

Ouvre un terminal et exécute la commande suivante :

```bash
LC_ALL=C lscpu | grep Virtualization
```

Si la virtualisation est activée, tu verras une ligne du type :
```
Virtualization: VT-x
```
ou
```
Virtualization: AMD-V
```

Si la commande ne retourne rien, la virtualisation n'est probablement pas activée dans le BIOS.

</details>

## Activation de la virtualisation

N'effectue les actions ci-dessous que si la vérification précédente indique une virtualisation non-activée.
{:.alert-info}

Tout d'abord, il faut que tu ailles dans le **BIOS** de ton ordinateur.
Mais qu'est-ce donc que cela ???
Le BIOS, pour **Basic Input Output System** est une interface graphique qui te permet de configurer des réglages directement liés à ton matériel, sans passer par ton Système d'Exploitation.
Entre-autre réglage, on peut y configurer l'activation de la virtualisation, ce qui nous intéresse ici.

**Plus d'informations sur le BIOS**
Sur cette page WikipédiA tu as un complément d'information.
[https://fr.wikipedia.org/wiki/BIOS_(informatique)](https://fr.wikipedia.org/wiki/BIOS_(informatique))
{:.alert-info}

Pour y accéder, éteint ton ordinateur, puis démarre-le.

Attention, sur certains matériels, il faut **réellement** arrêter l'ordinateur, **PUIS** le démarrer.
En effet, un redémarrage simple peut ne pas donner accès au BIOS
{:.alert-warning}

Juste après le démarrage appuie plusieurs fois sur une des touches spéciales F1, F2, F3, etc. de ton clavier pour accéder au BIOS.
Tu as [ici](https://www.malekal.com/liste-touches-acces-bios-boot-menu-constructeur/#Par_marque_de_PC) les touches du clavier selon la marque et la référence de ton ordinateur.

DISCLAIMER
Attention : Un mauvais choix de configuration peut endommager ton ordinateur.
Avant de sauvegarder tes modifications, vérifie correctement qu'elles correspondent à ce que tu souhaites réellement.
Tu es le seul responsable des actions effectuées sur ton ordinateur.
{:.alert-warning}

Une fois dans le BIOS, cherche un menu dont le titre contient "**Virtualisation**" ou encore "**Virtualization**".
Active les éléments de virtualisation **VT**.
Sauvegarde ta configuration, redémarrer ton ordinateur, et vérifie que ta virtualisation est bien active sous Windows.

**Activer la virtualisation sur Windows**
[https://support.microsoft.com/fr-fr/windows/activer-la-virtualisation-sur-windows-c5578302-6e43-4b4b-a449-8cef2cecc9b8](https://support.microsoft.com/fr-fr/windows/activer-la-virtualisation-sur-windows-c5578302-6e43-4b4b-a449-8cef2cecc9b8)
{:.alert-info}

## Suppression d'Hyper-V (uniquement Windows)

N'effectue les actions ci-dessous que si tu as des erreurs de virtualisation à l'installation ou au lancement de VirtualBox.
{:.alert-info}

Le logiciel **Hyper-V** est également un hyperviseur (comme VirtualBox), et il est souvent pré-installé sur les ordinateurs Windows.
Il est fortement conseillé de le désinstaller pour éviter tout conflit avec VirtualBox.

Pour le désinstaller :
- Dans le menu démarrer, chercher **Panneau de configuration**
- Dans la fenêtre qui apparait, en haut à droite, modifie l'affichage pour le mettre par icône (petite ou grande)
- Clique sur **Programmes et fonctionnalités**
- Dans le panneau de gauche, clique sur **Activer ou désactiver des fonctionnalités Windows**
- Dans la fenêtre qui apparaît, décoche tout ce qui concerne le menu et les sous-menu **Hyper-V**
- Fais la même chose pour le menu **Plateforme de l'hyperviseur Windows**
- Clique sur **OK** et redémarre ton ordinateur

## Installation de VirtualBox

Maintenant que ton environnement système est prêt, tu peux installer VirtualBox à partir du lien ci-dessous.

**Sources d'installation pour VirtualBox**
La source officielle.
[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)
{:.alert-info}

<details markdown="1">
<summary>Windows</summary>

- Clique sur **Windows hosts** pour télécharger la version pour Windows
![Morceau du site de virtualbox dans la partie downloads qui montre l'icone pour les installations Windows](images/virtualbox-windows-download.png)

- Installe Virtualbox à partir du fichier `Virtualbox-7...exe` téléchargé. Garde les paramètres par défaut.

</details>

<details markdown="1">
<summary>Linux</summary>

Tu as 2 solutions pour installer VirtualBox :
- Utiliser un fichier téléchargé du site internet officiel et l'installer (comme sur Windows)
- Utiliser les paquets d'installation qui sont stockés sur les dépôts des distributions Linux

**Méthode 1 - Utilisation du site officiel**
- Sur le site internet, clique sur **Linux distributions**
![icone Linux distributions sur le site de VirtualBox](images/virtualbox-linux-distributions.png)
- Clique ensuite sur ta distribution (Ubuntu, etc.) pour télécharger le fichier d'installation
- Vas dans le dossier où le fichier est téléchargé, normalement **Téléchargements** et double-clic dessus
- Le logiciel de gestion des paquets doit démarrer pour l'installation. Suis ce qui est indiqué pour terminer l'installation

**Méthode 2 - Utilisation des paquets sur les dépots** :
- Ouvre un terminal
- Exécute la commande suivante :

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install virtualbox-7.1 -y
```

Et voilà, VirtualBox est installé !

</details>

## Installation du VirtualBox Extension Pack

Le **VirtualBox Extension Pack** ajoute des fonctionnalités supplémentaires à VirtualBox.
Son installation est facultative.

- À partir de la source officielle, sous "VirtualBox Extension Pack", clique sur **Accept and dowload**.

![Fenêtre pour le téléchargement de l'extension pack](images/extension-pack-download.png)

- Lance le logiciel
- Vas dans le menu **Fichier ↦ Outils ↦ Extension Pack Manager**
- Clique sur **Install** et sélectionne le fichier `Oracle_VirtualBox_Extension_Pack...` avant de cliquer sur **Ouvrir**
- Clique sur **Installation**

---

> #### 💪 Challenge
> Active, si nécessaire la virtualisation sur ton ordinateur et installe VirtualBox ainsi que l'Extension Pack.

<details markdown="1">
<summary>Windows</summary>

Pour vérifier si VirtualBox est bien installé :
- Vas dans l'Explorateur de fichiers dans **C:\Program Files**
- Si tu as un dossier **Oracle** avec à l'intérieur un autre dossier **VirtualBox** alors VirtualBox est bien installé !

Pour vérifier si l'Extension Pack est bien installé :
- Vas dans l'Explorateur de fichiers dans **C:\Program Files\Oracle\VirtualBox\ExtensionPacks**
- Si tu as un dossier **Oracle_VirtualBox_Extension_Pack** avec une date de modification récente alors il est bien installé !

</details>

<details markdown="1">
<summary>Linux</summary>

Si tu as installé VirtualBox avec la méthode 1 (fichier à télécharger depuis le site officiel) :

```bash
dpkg -l | grep virtualbox
```

Si tu as installé VirtualBox avec la méthode 2 (utilisation des paquets dans les dépôts) :

```bash
apt list --installed | grep virtualbox
```

Quel que soit la méthode, si VirtualBox est installé, le nom apparaît avec la version.

Pour savoir si l'Extension Pack est installé, exécute les commandes suivantes :

```bash
VBoxManage list extpacks
```

Tu dois avoir un affichage comme ceci :

```bash
Extension Packs: 1
Pack no. 0:   Oracle VirtualBox Extension Pack
Version:        7.1.6
Revision:       167084
Edition:        
Description:    Oracle Cloud Infrastructure integration, Host Webcam, VirtualBox RDP, PXE ROM, Disk Encryption, NVMe, full VM encryption.
VRDE Module:    VBoxVRDP
Crypto Module:  VBoxPuelCrypto
Usable:         true
Why unusable:   
```

</details>

> #### 🧐 Critères d'acceptation
> VirtualBox est installé ainsi que l'Extension Pack.
