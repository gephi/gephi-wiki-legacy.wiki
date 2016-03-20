# Tutoriel Gephi <br /> Spatialisations  

# Introduction  

Bienvenue sur ce tutoriel avancé.Vous apprendrez ici les techniques avancées de spatialisation de réseaux dans Gephi et notamment l’utilisation d’algorithmes qui déterminent la position des noeuds dans l’espace graphique.  

Ce tutoriel se base sur la version 0.8alpha de Gephi.  
[Télécharger Gephi](https://gephi.org/users/download/)  

# Installation des plug-ins  
## Installation des plug-ins de spatialisation  

Il est nécessaire d’installer des plug-ins supplémentaires.  

~~ Image : blog_geolayout1_FR.png ~~

* Dans le menu **Outils**, cliquez sur **Plug-ins**.  
* Dans l’onglet **Plug-ins disponibles**, cochez :
<ul>
<li>OpenOrdLayout</li>
<li>CircularLayout</li>
<li>GeoLayout</li>
<li>Geometric Transformation</li>
<li>NoverlapLayout</li>
</ul>
* Cliquez sur **Installer**. Les plug-ins s’installent et vous êtes invité à redémarrer Gephi. Cliquez sur **OK**.  

# Import de fichiers  
## Ouverture d’un fichier de graphe  

~~ Image : tutorial_quickstart1_FR.png ~~  

* Téléchargez le fichier [LesMiserables.gexf](https://gephi.org/datasets/LesMiserables.gexf)  
* Dans la barre de menu, allez dans le menu **Fichier** et cliquez sur **Ouvrir...**.  
* Lorsque votre fichier est ouvert, le rapport récapitule les données trouvées et les problèmes rencontrés.  
<ul>
<li>Nombre de noeuds</li>
<li>Nombre de liens</li>
<li>Type de graphe</li>
</ul>
* Pour valider et voir le graphe, cliquez sur **OK**.  

<STRONG>Format du graphe  <STRONG>
- GEXF
- GraphML
- Pajek NET
- GDF
- GML
- Tulip TLP
- CSV
- Netdraw VNA
- Archives ZIP/GZ  

## Affichage du graphe  

Nous avons importé l’ensemble de données du graphe LesMiserables.gexf<sup>1</sup>. Il s’agit d’un réseau pondéré des apparitions simultanées des personnages du roman _Les Misérables_ de Victor Hugo.  

~~ Image : ? ~~  

Les noeuds sont d’abord placés de manière aléatoire, la présentation que vous voyez peut donc différer légèrement.  

<cite><sup>1</sup>D. E. Knuth, The Stanford GraphBase: A Platform for Combinatorial Computing, Addison-Wesley, Reading, MA (1993).</cite>  

# Exécution  
## Exécution d’une spatialisation  

La fonction principale des algorithmes de spatialisation est de définir la forme du graphe.  

* Dans le volet à gauche de l’écran, affichez le module **Spatialisation**.  
~~ Image : tutorial_quickstart6_FR.png ~~  
* Sélectionnez **Force Atlas**.  
Vous pouvez voir les propriétés de la spatialisation sous son nom. Laissez les valeurs par défaut.  
* Pour lancer l’algorithme, cliquez sur **Exécuter**.  
* Vous voyez à présent les positions des noeuds qui changent en temps réel.  

<STRONG>Algorithmes de spatialisation</STRONG>  
La spatialisation des graphes est généralement réalisée à partir d’algorithmes basés sur les forces.
Ils suivent un principe simple : les noeuds reliés s’attirent et les noeuds non reliés se repoussent.  

## Contrôle de la spatialisation  


Dernière mise à jour le 13 juin 2011  