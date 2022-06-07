# Comment installer git sur Windows/MacOS/Linux

Ce guide donne les étapes pour installer git sur chacun des trois principaux
systèmes d'exploitation pour bureau. Ce guide explique ensuite comment changer
la configuration globale de git. À la fin de ce guide, git sera installé et
configuré.

Prérequis pour MacOS et Linux: être capable d'ouvrir un terminal et d'y entrer
des commandes.

## Installation

### Linux

Vous pouvez installer git directement via le packet manager de votre
distribution. Ouvrez un terminal avec les permissions admins (ou passez par
sudo) et exécuter la commande correspondant à votre distribution:

Pour Debian/Ubuntu

	# sudo apt update && sudo apt install git

Pour RHEL/Centos

	# yum install git

Pour Fedora

	# dnf install git

Pour ArchLinux

	# pacman -S git

Pour les autres distributions, référez vous au site officiel:
<https://git-scm.com/download/linux>.

Vous pouvez vérifier que le logiciel est correctement installé au moyen de la
commande `git --version`, cette commande lance git pour afficher la version du
logiciel et quitter. En cas de succès, la version de git est affiché à l'écran,
la version précise importe peu, assurez vous juste d'avoir au moins git v2. En
cas d'échec, un message d'erreur type `git: command not found` devrait
s'afficher, si tel est le cas vérifiez que vous avez correctement installé git.

	$ git --version
	git version 2.25.1

### MacOS

Vous pouvez installer git directement via homebrew, un packet manager non
officiel très prisé des développeurs. Vous trouverez les étapes pour installer
homebrew sur votre système à l'URL suivant:  <https://brew.sh/>.

Installez git via homebrew, ouvrez un terminal et entrez la commande:

	$ brew install git

Vous pouvez vérifier que le logiciel est correctement installé au moyen de la
commande `git --version`, cette commande lance git pour afficher la version du
logiciel et quitter. En cas de succès, la version de git est affiché à l'écran,
la version précise importe peu, assurez vous juste d'avoir au moins git v2. En
cas d'échec, un message d'erreur type `git: command not found` devrait
s'afficher, si tel est le cas vérifiez que vous avez correctement installé git.

	$ git --version
	git version 2.30.1

### Windows

Vous pouvez installer git au moyen de l'installateur pour windows qui est
disponible sur le site officiel: <https://git-scm.com/download/win>.

![Git pour Windows 64 bits](resources/installation/windows_download.png)

TODO

## Configuration

Ouvrez un terminal (ou le Git Bash sur Windows) 
