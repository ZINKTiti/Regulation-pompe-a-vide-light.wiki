# PCB V1

Vous trouverez dans ce chapitre toute les informations pour la fabrication du PCB.

Entre la V0 et la V1 les amélioration suivante on été faite : 
* Dégagement de la piste SCL qui viens toucher la masse du connecteur USB de l'Arduino
* Ajout de fusible de protection de primaire et du secondaire
* déplacement de borne DT et CLK du rotacteur sur les pin 3 et 2
* Elargissement des contact pour faciliter l'assemblage

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/10%20Electronique/V1/20%20Image/PompeVideRegulationLight_V1_circuit%20imprim%C3%A9.jpg)

# le Schéma éléctronique

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/10%20Electronique/V1/20%20Image/PompeVideRegulationLight_V1_sch%C3%A9ma.jpg)
 
# Fabrication du PCB

Vous avez diffèrent choix pour la fabrication du PCB

## Commande sur internet 

Le commander sur internet est le plus facile et le plus rapide. Il existe un grand nombre de fournisseur capable de vous le fabriqué.
Vous trouverez toutes les information pour la fabrication [ici](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/tree/main/10%20Electronique/V1/10%20Production)

## La fabrication chimique

Si vous maitriser cet art et vous êtes un parfait petit chimiste a vous de jouer
Vous trouverez toutes les information pour la fabrication [ici](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/tree/main/10%20Electronique/V1/10%20Production)

## La fabrication a l'anglaise

C'est une option que je choisi surtout pour mes prototypes mais pour cela il faut être bien équiper avec une bonne CNC. moi j'utilise [FlatCAM](http://flatcam.org/) un super petit Open Source pour ce genre de job.

# Montage

1. Je commence par monter tous les passage dessus/dessous

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/25%20Document/PCB_passage.jpg)

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/25%20Document/PCB_passage1.jpg)

2. Je monte le MPX5100DP. Attention de bien souder dessus et dessous pour la Pin en rouge ci dessous

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/25%20Document/PCB_MPX.jpg)

3. Je monte le HLK-5M05

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/25%20Document/PCB_HLK-5M05.jpg)

4. Je monte les deux porte fusible

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/25%20Document/PCB_F1.jpg)

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/25%20Document/PCB_F2.jpg)

5. Je monte les connections pour Arduino

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/25%20Document/PCB_connecteur%20Arduino.jpg)

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/25%20Document/PCB_connecteur%20Arduino1.jpg)

6. Je monte les PCB Bornier à Vis

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/25%20Document/PCB_Bornier.jpg)

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/25%20Document/PCB_Bornier1.jpg)

7. Je fini par venir mettre le l'étain sur les piste 220V en rouge ci dessous

![](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/blob/main/25%20Document/PCB_Piste.jpg)

8. vous pouvez venir clipser vos fusible dans les support

# Chargement de Arduino

[vous pouvez passer au chargement de l'Arduino](https://github.com/ZINKTiti/Regulation-pompe-a-vide-light/wiki/Chargement-du-programme)



