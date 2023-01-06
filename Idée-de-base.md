
3D Low poly

On vit sur une planète hostile, on est une dizaine de personne.

Objectif de survie jusqu'au secours, multiplier par le nombre de survivants.

Gameplay tour par tour, avec autant d'actions que de survivants.

Tour divisé en planification et calcul des résultats

Calculs : 
- passe d'un batiment a l'autre dans un ordre définit (élec prems)
- répare OU produit si fonctionel
- les gens mangent et boivent
- consomme d'abors ce qui est produit fraichement puis le contenu accessible des stocks
- stocks le reste des prod (oxy bouffe elec détruit au dela de max) (eau caca gelé au dela du max)
- dégél le caca et l'eau si place dans les stocks

donc par ressource var "stockDispo" , "prod" et pour eau et caca var ""stockNonDispo"

Vue divisé en deux, une vue extérieure avec les éléments secondaires et une vue du champ de carotte.

stocks de ressources ameillorable (ingé) et déstructible par event

events aléatoires après les calculs: 
- météorite (detruit un batiment)
- tempête de sable (plsr tours réduit/bloque/réduit prod élec)
- arrivée de survivants

ressources :
- eau (pourcentage)
- electricité 
- caca
- bouffe
- oxygène

Batiments : 
- champs (eau oxy elec => bouffe) [planter(bot)/arroser/fertiliser(bot)/récolter]
- traitement des eaux (elec => eau caca) [réparer/booster caca (Chi)]
- centrale electrique (elec) [réparer]
- sistèmes vitaux (elec => oxy) [réparer/booster(chi)]
- stockage d'eau 
- frigo
- batterie
- reservoir a caca
- reserve d'oxy

Affecté les survivants aux différentes tâches (réparer oxygéne, réparer eau, améliorer le champ par exemple)

différentes plantes : 
- besoin d'eau
- prod d'oxygène
- temps de pousse
- conservation en terre

les tâches se font dans un certain ordre

les tâches peuvent échouer si une condition manque

Les survivants on des spécialités : 
- botaniste (bonus prod bouffe / 50% répar)
- ingé (100% chance de répar)
- chimiste (multiplicateur de caca/oxy / 50% répar)

Planification des récoltes fonction des plantations.