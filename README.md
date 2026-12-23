# OSCAR-13 : mesure du Cd des banderoles

Petite carte electronique que je mets dans le satellite OSCAR-13 de la maquette Ariane 44LP au 1/20 (Team Diamant).

Le but : le Cd des banderoles est super approximatif, on trouve un peu tout et n'importe quoi. Du coup je veux mesurer la vraie descente pour voir.

## Comment ca marche

- Au decollage l'accelerometre reveille la carte.
- Pendant tout le vol elle enregistre la pression, la temperature et l'acceleration dans une memoire flash.
- La pression donne l'altitude, donc la vitesse de descente.
- Quand la vitesse est stable, la trainee est egale au poids : `Cd.A = 2 m g / (rho v^2)`
- On recupere OSCAR, on branche un adaptateur USB serie et on lit les donnees.

Attention, ca mesure OSCAR + les banderoles ensemble, pas les banderoles toutes seules.

La carte est toute seule dans son coin : pas de radio, aucun fil vers le reste de la fusee.

## La carte

PCB en etoile, 2 couches, 0,8 mm, faite sur KiCad 10 et pour JLCPCB.

- ATtiny3226 (microcontroleur)
- BMP580 (barometre)
- LIS2DH12 (accelerometre)
- W25Q32 (memoire flash 4 Mo)
- MCP1700 (regulateur 3,3 V)
- LiPo 1S avec protections : fusible rearmable, anti inversion de polarite, BMS (DW01A + FS8205A)
- interrupteur accessible par le cote

## Connecteur (J2, pas de 2,54 mm)

GND, 3V3, UPDI, TX, RX

UPDI sert a programmer, TX et RX a lire les donnees. Mettre l'interrupteur sur OFF si le programmateur alimente la carte en 3,3 V. Jamais de 5 V dessus.

Il y a aussi des points de test : SCK, MOSI, MISO, BAT-, GND, BAT+

## Montage

1. Souder une barrette 5 points sur J2, broches vers l'interieur, et couper ce qui depasse cote couvercle.
2. Mettre la LiPo dans son logement (12 x 15 x 3,5 mm max) et la brancher, le + est marque sur la carte.
3. Poser la carte puis le couvercle, 3 vis M2x6.
4. Une cordelette de 1 a 1,5 mm par bras pour les banderoles.
5. Isoler le connecteur avec un bout de Kapton avant le vol.

Si la carte ne demarre pas apres avoir branche la batterie, relier BAT- et GND une seconde. C'est le BMS qui a besoin d'etre reveille.

La LiPo se charge a part, jamais sur la carte.

## Dossiers

- `fabrication` : gerbers, BOM et CPL pour JLCPCB
- `mecanique` : STL a imprimer, fichier Fusion et STEP
- `lib` : symboles, empreintes et modeles 3D
- `routage` : fichiers de routage et rapport DRC

## Reste a faire

- commander et tester la carte
- ecrire le programme
- faire des essais de chute
