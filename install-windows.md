# Installation et configuration de git sur Windows

Ce tutoriel vous accompagne dans l'installation et la configuration de git sur
Windows. Au terme de ce tutoriel, vous serez en mesure d'utiliser git au sain
du *Git Bash* sur votre machine ainsi que de synchroniser votre travail sur
github.

Assurez-vous d'avoir déjà suivi le tutoriel quant à la création et à la
configuration de votre compte github. Assurez vous entre autre d'avoir
correctement configuré vos adresses emails, autant votre adresse personnelle
que celle liée à votre compte ephec.

## Introduction

L'installation de git sur Windows ressemble à l'installation de n'importe quel
autre logiciel. Vous pouvez vous rendre sur le site officiel de git et
télécharger un *wizard* qui vous accompagnera tout au long de l'installation de
git sur votre machine, 19 étapes au total.

Prenez gare car git est avant toute chose un programme conçu pour tourner sur
les systèmes POSIX (Linux, MacOS). L'installateur vous accompagnera dans
l'installation de [MSYS2](https://www.msys2.org/): une couche de compatibilité
entre les programmes conçus pour POSIX et Windows. Vous serez aussi invité à
installer le *Git bash*, un terminal prévu pour lancer des programmes en
utilisant cette couche de compatibilité.

L'installation et la configuration étant longue et compliquée, prévoyez une
vingtaine de minutes pour comprendre chaque étape de l'installation.

## Installation

Allez sur le site officiel de git: <https://git-scm.com>, sur la page prévu
aux téléchargements pour windows et téléchargez la plus récente version 64-bit.

![git-scm-download](resources/install-windows/git-scm-download.png)

---

La **1e étape** est simplement l'affichage de la licence de Git. Il s'agit de
la licence GNU GPL v2, la même sous laquelle Linux est distribué. En bref,
vous avez le droit de l'utiliser aussi à des fins privés ou commerciales. Vous
avez le droit d'accéder au code source et à le modifier mais si vous décidez
de distribuer ces modifications, vous devrez le faire sous licence GNU GPL v2,
c'est à dire vous devrez rendre vos contributions open-source à votre tour.

![licence](resources/install-windows/setup-01-licence.png)

---

La **2e étape** vous demande le dossier où vous voulez installer git. git ne
demande pas beaucoup d'espace disque et est rapide à charger. Vous pouvez l'installer n'importe où où vous avez au moins 300MO d'espace disque
disponible.

![install-dir](resources/install-windows/setup-02-install-dir.png)

---

La **3e étape** vous demande quels sont les *composants additionnels* que vous
voulez installer en plus de git.

![extra-components](resources/install-windows/setup-03-extra-components.png)

* Additional icons on the desktop

  Cochez la case si vous voulez que des raccourcis soient ajoutés à votre
  bureau pour *Git Bash* et *Git GUI*.

  *Nous n'avons pas de recommandation*

* Windows Explorer integration, Git Bash Here, Git GUI Here

  Cochez respectivement les deux cases *Git Bash Here* et *Git GUI Here* si
  vous voulez que des raccourcis soient ajoutés à votre menu *clic droit*
  lorsque vous êtes dans un dossier. L'avantage étant de pouvoir directement
  ouvrir un terminal git dans votre espace de travail au lieu de devoir taper
  plusieurs commandes `cd` pour vous déplacer dans ce dossier.

  *Nous recommandons de cocher cette option*

* Git LFS (Large File Support)

  Git est prévu pour fonctionner au mieux avec des petits fichiers textes,
  certains projets utilisent beaucoup d'autres formats de fichiers comme des
  document words, des images, les PSD, ... Si vous pensez utiliser Git pour des
  projets qui utiliseront beaucoup ces fichiers, il peut être judicieux de
  cocher cette option.

  *Nous recommandons de ne pas cocher cette option comme le support pour LFS
  n'est pas activé par défaut sur Linux/MacOS*

* Associate .git* configuration files with the default text editor

  Git vient avec plusieurs fichiers de configuration comme par exemple le
  fichier `.gitignore`. En cochant cette option, ces fichiers seront ouvert
  avec votre éditeur de texte directement.

  *Nous recommandons de cocher cette option*

* Associate .sh files to be run with Bash

  Git vient avec plusieurs scripts qui peuvent être utilisés de manière
  indépendantes à git. Vous pouvez aussi avoir écrit des scripts shell qui
  ne peuvent d'ordinaire fonctionner qu'au sain du *Windows Subsystem Linux*.
  Puisque Git installe une couche de compatibilité pour Windows, vous pourrez
  aussi lancer ces scripts avec le *Git Bash*. Vous pouvez cocher cette option
  si désirer que ce soit le cas.

  *Nous n'avons pas de recommandation*

* Check daily for Git for Windows updates

  Cochez cette option si vous voulez que votre ordinateur démarre plus
  lentement parce qu'il ira vérifier à chaque fois si il n'y a pas une mise à
  jour.

  *Nous n'avons pas de recommandation*

* (NEW!) Add a Git Bash Profile to Windows Terminal

  Cochez cette case si vous voulez ça:

  ![winfows-terminal-git-bash](resources/install-windows/windows-terminal-git-bash-integration.png)

* Scalar (Git add-on to manage large-scale repositories)

  Cochez cette case si vous savez ce qu'est scalar et que vous comptez
  l'utiliser. Nous ne savons pas ce que c'est.

---

La **4e étape** vous demande si vous voulez ajouter des raccourcis dans le menu
démarrer et sous quel nom. Vous pouvez simplement passer à l'étape suivante
sans rien changer.

![start-menu](resources/install-windows/setup-04-start-menu.png)

---

La **5e étape** vous demande de choisir votre éditeur de texte préféré. À
chaque fois que vous devrez écrire un message de commit (en moyenne 10x par
jour) cet éditeur de texte s'ouvrira et vous pourrez écrire votre message
dedans.

Quelques éditeurs (nano, vim) viennent pré-installés avec Git. Pour les autres
éditeurs, git utilisera celui qui est installé sur votre système.

![editor](resources/install-windows/setup-05-editor.png)

---

La **6e étape** vous demande si vous préférez utiliser le nom de branche pas
défaut de git (qui est, en 2022, `master`) ou bien si vous souhaiter utiliser
un autre nom de branche par défaut.

Nous vous conseillons de cocher la seconde option et d'y entrer le nom `main`
tout en minuscule. Il s'agit du nom de branche par défaut pour les nouveaux
projets créés sur github (qui elle n'est pas configurable).

![main-branche](resources/install-windows/setup-06-main-branche.png)

---

La **7e étape** vous demande si vous voulez :

1. Rendre git utilisable uniquement dans le *Git Bash*
2. Rendre git utilisable à la fois dans le *Git Bash* ainsi que dans les autres
   terminaux de windows (cmd, powershell) ainsi que vos éditeurs de texte comme
   vscode mais sans casser les commandes de windows existantes.
3. Installer git ainsi que tout le shell Linux directement dans cmd et ainsi
   flinguer votre installation windows.

Nous vous recommandons d'utiliser l'une des deux premières options, en fonction
de si vous voulez (2e option) ou non (1e option) profiter d'une intégration à
git dans votre éditeur de texte.

![cygwin](resources/install-windows/setup-07-cygwin.png)

---

<!--TODO steps 8 -> 15 -->

## Configuration

On pourrait croire qu'en 19 étapes, tout serait configuré mais non. Il vous
reste encore à configurer votre nom+prénom ainsi que votre adresse email pour
correctement vous synchroniser avec votre utilisateur Github. Cette étape est 
commune avec le [tutoriel pour Linux et MacOS](install-linux-macos), pensez 
simplement à ouvrir *Git Bash* lorsqu'il vous est demandé d'ouvrir un terminal.
