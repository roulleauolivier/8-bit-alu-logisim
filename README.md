# ALU 8 bits et registres

J'ai réalisé ce petit projet au milieu de ma première, à une époque où je m'intéressais pas mal au fonctionnement interne des processeurs.

Je me suis largement inspiré des vidéos de [Ben Eater](https://www.youtube.com/@BenEater), surtout de sa série sur la construction d'un ordinateur 8 bits. Ça m'a donné envie d'essayer de reproduire certains des éléments présentés dans ses vidéos pour mieux comprendre comment tout cela fonctionne.

J'ai donc fait ce petit circuit sur Logisim Evolution. Il est composé de :

- Deux registres de 8 bits permettant de stocker les valeurs utilisées pour les calculs.
- Une ALU capable de faire des additions et des soustractions.
- Des boutons et interrupteurs pour charger les registres, choisir l'opération et gérer l'affichage du résultat.
- Huit LED pour visualiser le résultat en binaire.

Les registres sont construits avec des bascules D et les opérations sont réalisées à partir de portes logiques. Je n'ai pas ajouté d'unité de contrôle : je dois donc gérer moi-même les différentes étapes avec les boutons et les interrupteurs.

## Fichier du circuit

Le dépôt contient le fichier `alu_base.circ`, qui correspond au circuit réalisé sur Logisim Evolution. Il suffit de l'ouvrir avec le logiciel pour pouvoir consulter le montage, explorer les différents circuits et lancer la simulation.

## Quelques captures

### Circuit principal

![Circuit principal](img/full_circuit.png)

### Registre 8 bits

![Registre](img/register.png)

### ALU

![ALUl](img/alu.png)

## Retour d'expérience

Depuis la réalisation de ce projet, j'ai eu l'occasion d'approfondir ces sujets en BUT Réseaux & Télécommunications, notamment avec la ressource R106 qui pousse les notions d'infrastructure système beaucoup plus loin.

Depuis, j'ai retrouvé et approfondi plusieurs de ces notions en BUT Réseaux & Télécommunications, notamment avec la ressource R106 :

- Circuits combinatoires et séquentiels
- Compteurs et décompteurs
- Multiplexeurs et démultiplexeurs
- Bascules et registres

Évidemment, ce n'est pas un processeur complet, mais c'était une première approche assez intéressante pour comprendre comment fonctionne une petite partie de celui-ci.

## Installation

Sous Arch Linux, avec `yay` :

```bash
yay -S logisim-evolution
```

## Outils et inspirations

### Logisim Evolution

J'ai choisi Logisim un peu par hasard au départ : c'est tout simplement le premier logiciel que j'ai trouvé pour faire ce genre de choses.

Je l'ai finalement gardé parce qu'il est assez simple à prendre en main tout en proposant pas mal de possibilités. On peut directement construire et simuler ses circuits sans avoir besoin de matériel physique. Il est également très léger, ce qui est plutôt pratique.

Dépôt GitHub : [logisim-evolution/logisim-evolution](https://github.com/logisim-evolution/logisim-evolution)

### Inspiration

Les vidéos de [Ben Eater](https://www.youtube.com/@BenEater) sur la construction d'un ordinateur 8 bits m'ont largement inspiré pour ce projet.