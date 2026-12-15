# GPrime — téléchargements

Lecteur IPTV pour Android TV. Ce dépôt sert uniquement à distribuer les APK signés : il ne contient ni code source, ni clé, ni identifiant, ni chaîne.

## Installer sur une TV Android

**Prérequis :**

- une TV Android TV ou Google TV sous Android 9 ou plus récent ;
- votre **propre abonnement IPTV au format Xtream**, car l'application ne fournit aucune chaîne.

1. Installez **Downloader** depuis le Play Store de la TV.
2. Dans Downloader, ouvrez `github.com/ilias972/iptv-player-updates/releases` et téléchargez le fichier `.apk` de la dernière version.
3. Autorisez Downloader à installer des applications inconnues, puis appuyez sur **Installer**.
4. Ouvrez **GPrime** et saisissez vos identifiants IPTV.

## Mises à jour

L'application vérifie elle-même si une nouvelle version existe et propose de l'installer : il n'y a rien à retélécharger à la main.

## Vérifier l'authenticité

Chaque version contient l'APK, `update.json` (lu par l'application) et `SHA256SUMS-public.txt`. L'application n'installe une mise à jour que si elle est signée par le même certificat que la version déjà installée.

Empreinte SHA-256 du certificat de signature (information publique, ce n'est pas une clé) :

`222a7524a1317ab8b3509d6defeb81952ecf3ef1136e520f39ed51157ba02dfd`
