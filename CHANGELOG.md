# Changelog

## v1.2.1 (2026-12-09)

- Performances : changer d'onglet ne recrée plus les icônes, elles sont gardées en mémoire et simplement affichées ou cachées (environ 6 fois plus rapide).
- Le fond des zones (dégradés, palmiers, trame zen, lignes cyber) est dessiné une seule fois puis réutilisé : survoler une icône ne recalcule plus le décor (environ 4 fois plus rapide).
- Les icônes personnalisées et spéciales ne sont lues qu'une fois ; l'icône de la Corbeille est vérifiée au plus toutes les 5 secondes.

## v1.2.0 (2026-11-25)

- Clic droit sur une icône : le vrai menu de l'Explorateur Windows (Ouvrir, Exécuter en tant qu'administrateur, Copier, Couper, Propriétés, Envoyer vers, entrées ajoutées par 7-Zip, l'antivirus...), avec les options de Tatami Desk en haut.
- Clic droit sur une zone : « Coller » quand le presse-papiers contient des fichiers (copier = copie dans Tatami Desk, couper = déplacement).
- Si un fichier est supprimé depuis le menu Windows, il disparaît aussi de la zone.
- Test automatique des appels Windows à chaque fabrication de l'exe.

## v1.1.2 (2026-11-25)

- Raccourcis de jeux en .url (Ubisoft, Steam, Epic...) : l'icône du jeu est lue directement dans le raccourci, au lieu du globe par défaut des liens internet.
- Clic droit sur une icône > « Changer l'icône… » (fichier .ico, .png, .exe ou .dll) et « Icône d'origine » pour revenir en arrière.

## v1.1.1 (2026-11-24)

- Double-clic sur le bureau : les icônes sont masquées avec la commande officielle de Windows (Affichage > Afficher les icônes du bureau). Un simple clic ne les fait plus réapparaître.
- Si l'ancienne version de développement tourne encore, Tatami Desk propose de la fermer au démarrage : les deux applications ensemble annulaient le double-clic et affichaient des éléments introuvables.
- Nettoyage à chaque démarrage du lancement automatique et du raccourci de l'ancienne version.

## v1.1.0 (2026-11-23)

- Icônes : elles viennent maintenant de Windows lui-même, comme dans l'Explorateur, en 48 px. Les raccourcis de jeux (Steam, Epic, Ubisoft, fichiers .url) affichent leur vraie icône au lieu d'une page blanche, et les icônes ne sont plus pixelisées.
- Couleur des zones : choix entre une couleur différente par zone ou la même couleur pour toutes, dans Paramètres > Apparence ou dans le clic droit d'une zone. La couleur choisie remplace aussi celle imposée par un thème.
- Trois couleurs néon en plus : cyan, vert et magenta.

## v1.0.0 (2026-11-18)

Première version publique.

- Zones à onglets posées sur le bureau, glisser-déposer depuis le bureau, réordonnancement, fusion et détachement d'onglets.
- Éléments Windows (Corbeille avec icône vide / pleine, Ce PC, Réseau, Documents, Téléchargements, Panneau de configuration, Paramètres).
- Double-clic sur le bureau pour masquer icônes et zones.
- Aimantation, tailles calées sur les voisins et sur la grille d'icônes, positions mémorisées par configuration d'écrans.
- Rangement automatique par règles.
- 13 thèmes personnalisables, flou Windows.
- Fenêtre de paramètres, sauvegardes quotidiennes et restauration, installation dans le menu Démarrer, lancement au démarrage.
