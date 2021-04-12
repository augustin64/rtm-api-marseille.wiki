## class Line()
#### __init__ :
entrée :

{
'id': identifiant LNE, sous le format RTM:LNE:xxx ,

'lepiloteId': identifiant utilisé pour récupérer les horaires du transport via la sous-API lepilote,

'PublicCode': Nom public de la ligne (7|7B|56|etc) : les lettres doivent être en majuscule

}

D'autres éléments peuvent être spécifiés, il suffit d'envoyer directement le dictionnaire contenu sur [cette page](https://api.rtm.fr/front/getLines/bus)