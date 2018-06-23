# Création d'un plateforme collections

Vous utilisez de nombreuses roms dans votre recalbox ?

Vous avez finalement trop de favoris ?

Vous aimeriez regrouper toutes vos roms par rapport à une licence de jeux (Outrun, mario, street fighter...)

Gamelistpower vous propose une solution pour gérer vos jeux multi-plateformes à travers des dossiers !!

# Comment cela fonctionne ?
Après installation de GamelistPower, vous aurez une nouvelle entrée **favorites** sous Recalbox. Elle possède des sous-dossiers (GIANA, MARIO, PANG, TETRIS...)

Présentation des dossiers : Chaque dossier possède sa propre image
![](https://raw.githubusercontent.com/nordicpower/gamelistpower/master/screenshots/Outrun-folder.png)
Zoom du dossier outrun
![](https://raw.githubusercontent.com/nordicpower/gamelistpower/master/screenshots/Outrun-inside.png)
Celui fait apparaître toutes les roms de la série "Outrun".

La liste a été créée en fonction des roms existants sur votre recalbox. 
Gamelistpower permet de réaliser des recherches, de mettre à jour le contenu du dossier /recalbox/share/roms/collections et son fichier gamelist.xml

# Comment l'installer ?
Ouvrir une session ssh et tapez les commandes suivantes :<br>
mount -o remount,rw /<br>
cd /recalbox/share<br>
wget https://github.com/nordicpower/gamelistpower/archive/master.tar.gz<br>
tar xzvf master.tar.gz<br>
cp -r /recalbox/share/gamelistpower-master /recalbox/scripts/gamelistpower<br>
chmod 777 *.sh<br>
./install.sh<br>
<br>
<br>

# Comment faire ses propres séries ?
