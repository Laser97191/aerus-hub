# Aerus Hub

Le logiciel Windows gratuit d’[Aerus Controller](https://aeruscontroller.fr/aerus-hub) : manette, performances, réseau et son.
Windows 10 et 11 (64 bits).

Ce dépôt sert uniquement à distribuer l’installateur et ses mises à jour automatiques.

## Installer en 3 étapes

Aerus Hub n’est pas signé avec un certificat payant : à la première installation, Windows affiche un écran de
protection. Guide complet : [aeruscontroller.fr/hub](https://aeruscontroller.fr/hub).

### 1. Télécharger Aerus-Hub-Setup.exe

[**Télécharger la dernière version**](https://github.com/Laser97191/aerus-hub/releases/latest/download/Aerus-Hub-Setup.exe),
puis ouvrir le fichier depuis les téléchargements du navigateur.

![Le fichier Aerus-Hub-Setup.exe dans les téléchargements du navigateur (illustration)](docs/installer-1.svg)

### 2. Cliquer sur « Informations complémentaires »

Écran « Windows a protégé votre ordinateur ».

![Écran « Windows a protégé votre ordinateur », lien « Informations complémentaires » (illustration)](docs/installer-2.svg)

### 3. Cliquer sur « Exécuter quand même »

Puis « Oui » à la demande d’autorisation administrateur.

![Bouton « Exécuter quand même » (illustration)](docs/installer-3.svg)

## Vérifier le fichier

L’empreinte SHA-256 de chaque installateur est affichée à côté du fichier sur la page de chaque
[version](https://github.com/Laser97191/aerus-hub/releases) (et sur [aeruscontroller.fr/hub](https://aeruscontroller.fr/hub)).
Dans PowerShell, depuis le dossier Téléchargements :

```powershell
Get-FileHash .\Aerus-Hub-Setup.exe
```

Le résultat doit être identique ; sinon, ne lance pas le fichier.

## Mises à jour

Aerus Hub télécharge seul ses mises à jour depuis ce dépôt et vérifie leur empreinte SHA-512 avant de les installer.
Un clic sur « Installer » dans Aerus Hub suffit : ni l’écran de protection de Windows, ni autre autorisation.

Si Windows n’affiche pas « Exécuter quand même » (Contrôle intelligent des applications de Windows 11), Aerus Hub ne
peut pas s’installer sur ce PC pour le moment : [écris-nous](https://aeruscontroller.fr/support).
