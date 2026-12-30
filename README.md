# HuisClos : versions

Les versions compilées de HuisClos, une messagerie chiffrée pour Mac et Android. Les applis viennent chercher
leurs mises à jour ici toutes seules, et vérifient leur signature avant d'installer quoi que ce soit.

## Mac

Pour une première installation : télécharger `HuisClos.zip` de la
[dernière version](https://github.com/pirrokin/HuisClos-versions/releases/latest), le dézipper et glisser
`HuisClos.app` dans le dossier Applications. macOS 14 ou plus récent.

Chaque version contient `HuisClos.zip` et `HuisClos.zip.sig`, une signature Ed25519.

## Android

Pour une première installation : depuis le téléphone, ouvrir la page
[HuisClos pour Android](https://github.com/pirrokin/HuisClos-versions/releases/tag/android), télécharger le fichier
`HuisClos-….apk` au numéro le plus élevé, l'ouvrir et autoriser l'installation. Android 9 ou plus récent.

`android.json` est la fiche signée que l'appli lit pour savoir si une nouvelle version existe.

Empreinte SHA-256 du certificat qui signe l'appli :
`ea9e63cf106e9f5eb33ec36f35d7480a7fd813f89572077571f638a8b30abc69`
