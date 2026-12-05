# olivierguntern.github.io

Racine du site. Elle renvoie vers [MedPrev](https://olivierguntern.github.io/medprev/) et publie `.well-known/assetlinks.json`, qui lie l'appli Android de MedPrev (`io.github.olivierguntern.medprev`) au site : sans ce fichier, l'appli affiche une barre d'adresse.

Quand l'appli sera sur le Play Store, ajouter dans ce fichier l'empreinte SHA-256 de la clé de signature de Google Play (Play Console, Intégrité de l'appli), à côté de celle de la clé actuelle.
