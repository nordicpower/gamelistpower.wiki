# Création d'une plateforme collections

Vous utilisez de nombreuses roms dans votre recalbox ?

Vous avez finalement trop de favoris ?

Vous aimeriez regrouper toutes vos roms par rapport à une licence de jeux (Outrun, mario, street fighter...)

Gamelistpower vous propose une solution pour gérer vos jeux multi-plateformes à travers des dossiers !!

# Comment cela fonctionne ?
Après installation de GamelistPower, vous aurez une nouvelle entrée **favorites** sous Recalbox. Elle possède des sous-dossiers (GIANA, MARIO, PANG, TETRIS...)

Présentation des dossiers : Chaque dossier possède sa propre image (Recalbox 18.04.20)
![](https://raw.githubusercontent.com/nordicpower/gamelistpower/master/screenshots/Outrun-folder.png)
Depuis RecalBox 18.06.27, les 9 premières images des jeux du dossier apparaissent 
![](https://raw.githubusercontent.com/nordicpower/gamelistpower/master/screenshots/Outrun-folder-RECALBOX-18.06.27.png)
A l'intérieur du dossier outrun
![](https://raw.githubusercontent.com/nordicpower/gamelistpower/master/screenshots/Outrun-inside.png)
Celui fait apparaître toutes les roms de la série "Outrun".

La liste a été créée en fonction des **roms existants sur votre recalbox** _(elles ne sont pas fournies !!)_. 
Gamelistpower permet de réaliser des recherches, de mettre à jour le contenu du dossier /recalbox/share/roms/collections et son fichier gamelist.xml

# Comment l'installer ?
Ouvrir une session ssh et tapez les commandes suivantes :<br>
mount -o remount,rw /<br>
cd /recalbox/share<br>
wget https://github.com/nordicpower/gamelistpower/archive/master.tar.gz<br>
tar xzvf master.tar.gz<br>
cp -r /recalbox/share/gamelistpower-master /recalbox/scripts/gamelistpower<br>
cd /recalbox/scripts/gamelistpower<br>
chmod 777 *.sh<br>
./install.sh<br>
<br>

# Comment faire ses propres séries ?
Les séries de roms sont configurées dans le fichier /recalbox/scripts/gamelistpower/rules_gensh.xml au format XML
Voici la 1ière configuration pour outrun
`<rule>`<br>
`    <name>outrun1</name>`<br>
`    <searchAttribute>name</searchAttribute>`<br>
`    <searchValue>outrun</searchValue>`<br>
`    <destination>/recalbox/share/roms/collections/outrun</destination>`<br>
`</rule>`<br>
Signification des balises:<br>
<name>=nom de la règle<br>
<searchAttribute>=nom de l'attribut utilisé pour la recherche dans les fichiers gamelist.xml<br>
<searchValue>=**valeur recherchée**<br>
<destination>=dossier destination pour la rom<br>

Modifier le fichier rules_gensh.xml avec les règles souhaitées et relancer le fichier "Z-Refresh" dans le menu FAVORITES (à la fin de la liste, cf 1ière copie d'écran). Attention la recalbox sera relancée à la fin de la recherhche

# FAQ
Je souhaite supprimer une rom dans ce menu ? 
=> Bouton droit sur la rom, bouton select, éditer les données du jeu et supprimer le jeu
Le script supporte-t-il les options NETPLAY de RECALBOX 18.06.27 ?
=> La version 0.9.01 ne supporte pas les options NETPLAY, prochaine version à venir