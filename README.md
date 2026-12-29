# Visite 3D d'une maison à rénover

**➡️ [Ouvrir la visite 3D](https://kithain.github.io/visite-3d/)**

La visite est réservée : il faut un code d'accès, à demander au propriétaire. Elle s'ouvre dans le navigateur, sur téléphone ou ordinateur, sans rien installer.

## Le projet

Cette maquette montre une maison ancienne dans son état actuel, avant travaux. Elle sert à :

- faire découvrir les lieux à un artisan avant sa venue ;
- repérer les pièces, les niveaux de sol et les accès ;
- préparer les futurs aménagements, surtout à l'étage arrière, encore en chantier (environ 62 m²).

## Ce qu'on peut faire

| Commande | Résultat |
|---|---|
| **Entrer dans la maison** | Visite à pied, pièce par pièce, escaliers et jardin compris |
| **Extérieur / Étage / RDC** | Enlève la toiture, puis l'étage, pour voir l'intérieur |
| **Pièces** | Affiche les noms et les surfaces |
| **Cotes** | Affiche les dimensions principales |
| **Terrain** | Montre l'ensemble du terrain vu de haut |
| **Mesurer** | Donne la distance entre deux points touchés |
| **Meubles** (pendant la visite) | Affiche ou masque le mobilier |

### Se déplacer pendant la visite

- **Téléphone :** le rond en bas à gauche pour marcher, glisser le doigt ailleurs pour regarder.
- **Ordinateur :** flèches haut et bas pour avancer et reculer, gauche et droite pour tourner, souris pour regarder.
- La liste des pièces permet d'aller directement à un endroit.

## Fiabilité des dimensions

- **Murs et pièces :** plan d'architecte de 1976 recoupé avec des mesures sur place, à quelques centimètres près.
- **Toitures et fenêtres :** hauteurs estimées sur photos, à environ 20 cm près.
- **Meubles, décor et jardin :** redessinés d'après photos, positions approximatives, à environ 1 m près pour le jardin. Ne sert pas à fixer une limite de terrain.

**Ces dimensions ne remplacent pas un relevé.** Tout doit être mesuré sur place avant un devis ferme, une commande ou des travaux.

La toiture du hangar est en plaques ondulées d'aspect fibrociment. La présence d'amiante n'a pas été vérifiée : aucun perçage ni découpe avant un repérage.

## Côté technique

- `index.html` : la page d'accès, qui demande le code.
- `visite.bin` : la visite complète, chiffrée (AES-256-GCM, clé dérivée du code par PBKDF2). Sans le code, ce fichier est illisible.

Le déchiffrement se fait dans le navigateur. Le code n'est ni dans ce dépôt, ni envoyé à un serveur.

L'affichage utilise [three.js](https://threejs.org) 0.128, chargé depuis jsDelivr. La maquette est construite avec [Blender](https://www.blender.org). Le site est hébergé par GitHub Pages et se met à jour à chaque envoi sur la branche `main`.
