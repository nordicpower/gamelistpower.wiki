# Introduction

Afin de faciliter le travail sur les fichiers gamelist.xml, une petite série de programmes en python ont été écrit afin de réaliser des tâches de base : extraction d'informations, tri, modification selon des règles....

Ceux-ci sont accessibles uniquement en ligne de commande en SSH après avoir installer gamelistpower et sont disponibles sous  /recalbox/scripts/gamelistpower

# script gamelist_check.py : tester le fichier et extraire des données

usage: gamelist_check.py [-h] [--attribute ATTRIBUTE]                        {load,empty,list,list_single,count,list_hash_multiple,list_favorite,list_hidden} file<br>
exemple: python gamelist_check.py empty /recalbox/share/roms/megadrive/gamelist.xml --attribut hash 

c'est un peu barbare... on va faire des exemples pour expliquer tout cela...

## load : test de chargement d'un fichier XML
ce mode permet de vérifier si le fichier est valide au sens XML, à savoir par exemple si une balise ouvrante `<desc>` est bien accompagnée par une balise fermante `</desc>`<br><br>
exemple : python gamelist_check.py load /recalbox/share/roms/megadrive/gamelist.xml<br>
`charset:utf-8`<br>
`file loading OK`<br><br>
Ces deux messages permettent de connaitre l'encodage du fichier (et donc le support des accents) et s'assurer de la validité XML.<br>
Exemple avec une erreur que j'injecte dans un fichier :<br>
`<name>3 NINJAS KICK BACK</name>`<br>
je supprime le / de la deuxième balise<br>
`<name>3 NINJAS KICK BACK<name>`<br><br>
J'obtiens alors ce message d'erreur: <br>
`charset:utf-8`<br>
`Fichier /recalbox/share/roms/megadrive/gamelist.xml mal formé à la ligne 18 position 4`<br>
`Conseil : vérifier la ligne ou les précédents avec les ouvertures (<) ou fermetures de tag (>)`<br>
`Ligne en erreur :   </game>`<br><br>
Il devient possible simplement de retrouver l'erreur et de corriger...
