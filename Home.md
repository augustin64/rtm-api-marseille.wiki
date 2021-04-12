## class Line()
#### __init__ :
entrée :

{  
'id': identifiant LNE, sous le format RTM:LNE:xxx ,  
'lepiloteId': identifiant utilisé pour récupérer les horaires du transport via la sous-API lepilote,  
'PublicCode': Nom public de la ligne (7|7B|56|etc) : les lettres doivent être en majuscule  
}

D'autres éléments peuvent être spécifiés, il suffit d'envoyer directement le dictionnaire contenu sur [cette page](https://api.rtm.fr/front/getLines/bus)

Attributs de la classe `Line()` : 

`self.name` : Terminus 1 - Terminus 2  
`self.id` : identifiant LNE  
`self.Carrier` : Transporteur  
`self.Operator` : Opérateur (RTM|CG13|etc)  
`self.PublicCode` : Nom public de la ligne  
`self.TypeOfLine` : type de ligne (Régulière_interne|etc)  
`self.VehicleType` : type de véhicule (Autobus Articulé|Autobus Standard|Métro|Tramway)  
`self.night` : Booléen sous la forme 0 ou 1, indique si le bus passe de nuit  
`self.lepiloteId` : identifiant pour la sous-API lepilote  
`self.color` : code couleur de la ligne  (#xxxxxx)
`self.sqliType` : type de véhicule dans la base de données sql (bus|metro|tram)  