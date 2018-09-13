# Introduction

Afin de faciliter le travail sur les fichiers gamelist.xml, une petite série de programmes en python ont été écrit afin de réaliser des tâches de base : extraction d'informations, tri, modification selon des règles....

Ceux-ci sont accessibles uniquement en ligne de commande en SSH après avoir installer gamelistpower et sont disponibles sous  /recalbox/scripts/gamelistpower

# script gamelist_change_attr.py : modifier les attributs
ce script permet de modifier les attributs des jeux en fonction de valeurs dans d'autres attributs

usage: gamelist_change_attr.py [-h] [--overwrite]
                               {copy_region_from_path,copy_empty_region_from_path}
                               file<br><br>

## copy_region_from_path : extraction de la région à partir du nom de la rom.
On trouve généralement le nom des fichiers sous cette forme : 
`Aero the Acro-Bat 2 (Europe)`<br>
En parenthèse est donc indiqué le nom de la region "Europe"

ce mode "copy_region_from_path" permet d'extraire la valeur en parenthèse dans l'attribut path et de le positionner dans la balise region de la manière suivante : <region>EUROPE<region/>

les couples de recherche / remplacement sont dans le script avec les valeurs suivantes:<br>
Europe=>EUROPE<br>
USA=>USA<br>
Japan=>JAPON<br>
USA, Europe=>USA, EUROPE<br>
France=>FRANCE<br>
World=>WORLD<br>
Japan,Europe=>JAPON, EUROPE<br>
Japan,Korea=>JAPON, COREE<br>
Russie=>RUSSIE<br>
<br>

exemple: python gamelist_change_attr.py copy_region_from_path /recalbox/share/roms/megadrive/gamelist.xml<br>
`Update region EUROPE to AERO THE ACRO-BAT 1`<br>
`Saving`<br>
<br>
_un fichier gamelist_new.xml est généré et à ajouter la région europe à la rom AERO THE ACRO-BAT 1_

## copy_empty_region_from_path:
idem précédente mais l'attribut `<region>` n'est pas écrasé si déjà valeur existante

## écraser le fichier source
au lieu de créer un nouveau fichier gamelist_new.xml, il est possible d'écraser le fichier d'origine<br><br>
exemple: python gamelist_change_attr.py copy_region_from_path /recalbox/share/roms/megadrive/gamelist.xml **--overwrite**<br>

