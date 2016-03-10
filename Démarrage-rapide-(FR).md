# Tutoriel Gephi <br/> Démarrage rapide  
Bienvenue sur ce tutoriel. Vous apprendrez ici les étapes fondamentales pour visualiser et manipuler un réseau dans Gephi.  

Ce tutoriel se base sur la version 0.7alpha2 de Gephi.  
[Télécharger Gephi](https://gephi.org/users/download/)  

# Import de fichiers  
## Ouverture d’un fichier graphe  
* Téléchargez le fichier [LesMiserables.gexf](https://gephi.org/datasets/LesMiserables.gexf)  
* Dans la barre de menu, allez dans le menu **Fichier** et **Ouvrir...**  
~~ Image : tutorial_quickstart1_FR ~~  

<STRONG>Format des graphes</STRONG>  
- GEXF  
- GraphML  
- Pajek NET  
- GDF  
- GML  
- Tulip TLP  
- CSV  
- ZIP compressé  

## Rapport d’import  
<ul>
<li>Lorsque votre fichier s’ouvre, le rapport récapitule les données trouvées et les problèmes rencontrés.</li>  
<ul>
<li>Nombre de noeuds</li>  
<li>Nombre de liens</li>  
<li>Type de graphe</li>  
</ul>  
<li>Cliquez sur **OK** pour valider et visualiser le graphe.</li>  
</ul>
~~ Image : tutorial_quickstart2_FR ~~  

## Affichage du graphe  
Nous avons importé le fichier de données LesMiserables.gexf<sup>1</sup>. Il s’agit du réseau pondéré des apparitions simultanées des personnages du roman _Les Misérables_ de Victor Hugo.  
~~ Image : ? ~~  

Les noeuds sont d’abord placés de manière aléatoire, la présentation que vous voyez peut donc différer légèrement.  

<cite><sup>1</sup>D. E. Knuth, The Stanford GraphBase: A Platform for Combinatorial Computing, Addison-Wesley, Reading, MA (1993)</cite>  

# Visualisation  
## Visualisation du graphe  
<ul>
<li>Utilisez votre souris pour vous déplacer dans la visualisation et modifier son échelle.</li>  
<ul>
<li>Zoom : Molette de la souris</li>  
~~ Image : ? ~~
<li>Panoramique : Glisser à droite</li>  
~~ Image : ? ~~
</ul>
<li>L’**échelle du poids des liens** se trouve en bas de la fenêtre.</li>  
~~ Image : gephi_configure_labels__bisFR ~~
<li>Si vous ne voyez plus votre graphe, réinitialisez l’échelle.</li>  
~~ Image : ? ~~  
</ul>  

# Spatialisation  
## Spatialisation du graphe  
La fonction principale des algorithmes de spatialisation est de définir la forme du graphe.  
* Repérez le module **Spatialisation** dans le volet à gauche de l’écran.  
* Sélectionnez **Force Atlas**.  
Vous pouvez voir les propriétés de la spatialisation sous son nom. Conservez les valeurs.  
* Pour lancer l’algorithme, cliquez sur **Exécuter**.  

<STRONG>Algorithmes de spatialisation</STRONG>  
La spatialisation des graphes est généralement réalisée à partir d’algorithmes basés sur les forces. Ils suivent un principe simple : les noeuds reliés s’attirent et les noeuds non reliés se repoussent.  

## Contrôle de la spatialisation  
Les propriétés de spatialisation vous permettent de contrôler l’algorithme afin de générer une représentation esthétique.  
~~ Image : tutorial_quickstart9_FR ~~
* Pour agrandir le graphe, réglez la **Force de répulsion** sur 10 000.  
* Pour valider la valeur modifiée, appuyez sur la touche **Entrée** de votre clavier.  
* Vous pouvez maintenant **Arrêter** l’algorithme.  

## Affichage du graphe spatialisé  
~~ Image : ? ~~  

# Classement (par couleur)  
## Classement (par couleur)  
Le module **Classement** vous permet de configurer la couleur et la taille d’un noeud.  
* Cliquez sur le module **Classement** en haut à gauche de l’écran.  
* Sélectionnez **Degré** comme paramètre de classement.  
~~ Image : tutorial_quickstart12_FR ~~  

Le panneau de configuration suivant s’affiche :  
~~ Image : tutorial_quickstart13_FR ~~  
* Cliquez sur **Appliquer** pour afficher le résultat.  

## Configuration des couleurs  
~~ Image : tutorial_quickstart13_FR ~~  
* Déplacez la souris sur le curseur de dégradé.  
~~ Image : ? ~~  
* Pour configurer la couleur, double-cliquez sur les triangles.  
~~ Image : ? ~~  

<STRONG>Palette</STRONG>
Pour utiliser la palette, double-cliquez sur le volet.  
~~ Image : tutorial_quickstart17_FR + ? ~~  

## Tableau des résultats du classement  
Vous pouvez voir les valeurs du classement en affichant le tableau des résultats. Le noeud Valjean possède 36 liens et est le plus connecté du réseau.  
* Activez l’affichage des résultats sous forme de tableau.  
* Cliquez à nouveau sur le bouton **Appliquer**.  
~~ Image : tutorial_quickstart18_FR ~~  

# Métriques  
## Métriques  
Nous allons calculer la longueur de chemin moyenne pour le réseau. Cela permet de calculer la longueur du chemin entre toutes les paires de noeuds et de fournir des informations sur la distance entre les noeuds.  
* Dans le volet droit, cliquez sur le module **Statistiques**.  
* Cliquez sur **Exécuter** en face de **Plus courts chemins**.  
~~ Image : tutorial_quickstart19_FR ~~

<STRONG>Métriques disponibles</STRONG>  
- Diamètre  
- Plus courts chemins  
- Coefficient de Clustering  
- PageRank  
- HITS  
- Betweeness Centrality  
- Closeness Centrality  
- Excentricité  
- Détection de communauté (Modularité)  

## Configuration des métriques  
Le panneau de configuration s’affiche.  
~~ Image : tutorial_quickstart20_FR ~~  
Pour calculer la métrique, sélectionnez **Dirigé**, puis cliquez sur **OK**.  

## Résultat des métriques  
À la fin du traitement, le résultat de la métrique est affiché dans un rapport.  
~~ Image : tutorial_quickstart21 ~~  

# Classement (par taille)  
## Classement (par taille)  
Les métriques génèrent des rapports généraux ainsi que les résultats pour chaque noeud.  
Ainsi, trois nouvelles valeurs ont été créées par l’algorithme **Plus courts chemins**.  
- **Betweeness Centrality**  
- **Closeness Centrality**  
- **Excentricité**  

* Retournez sur l’onglet **Classement**.  
* Sélectionnez **Betweeness Centrality** dans la liste déroulante.  
~~ Image : tutorial_quickstart22_FR ~~  
Cette métrique fait ressortir les noeuds les plus importants dont la fréquence est la plus élevée.  



Dernière mise à jour le 5 mars 2010  