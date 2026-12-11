# Le matériel

Le set se compose d'éléments **imprimés en 3D**, que l'on peut monter,
démonter, associer ou utiliser séparément. Ils suivent le zoom de l'atelier,
de la plante entière jusqu'à la chaîne photosynthétique.

!!! warning "Modèles en cours de finalisation"
    Certains éléments évoluent encore. Les fichiers les plus récents sont
    toujours dans les dossiers indiqués ci-dessous.

## Les éléments, étape par étape

<div class="grid cards" markdown>

-   :material-flower:{ .lg .middle } **La boîte-feuille**

    ---

    ![La boîte-feuille](images/materiel/boite_feuille.png){ .illustration }

    Une rosette d'*Arabidopsis thaliana* dans son pot, qui s'ouvre comme une
    boîte sur des plaques décrivant la structure de la feuille. Les visuels
    des plaques sont à imprimer sur papier cartonné et à coller.

    [:octicons-file-directory-24: Fichiers 3D](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/Boite_feuille)

-   :material-hexagon-multiple-outline:{ .lg .middle } **La cellule végétale**

    ---

    ![La cellule en détail](images/materiel/cellule2.png){ .illustration-demi }
    ![La cellule comme au microscope](images/materiel/cellule.png){ .illustration-demi }

    Deux versions : une cellule détaillée, dont chaque compartiment (noyau,
    vacuole, mitochondries, chloroplaste) se manipule séparément, et une
    cellule « comme au microscope », idéale pour les plus petits.

    [:octicons-file-directory-24: Fichiers 3D](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/Plant_cell)

-   :material-sun-thermometer:{ .lg .middle } **La photosynthèse pour les plus petits**

    ---

    ![La photosynthèse simplifiée](images/materiel/petits.png){ .illustration }

    Une grande feuille à laquelle on apporte l'eau, le CO~2~ et la lumière
    du soleil, et qui produit le sucre et l'oxygène.

    [:octicons-file-directory-24: Fichiers 3D](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/Photosynth%C3%A8se_petits)

-   :material-pill:{ .lg .middle } **Le chloroplaste**

    ---

    ![Le chloroplaste](images/materiel/chloroplaste.png){ .illustration }

    Un fond, un couvercle… et les thylakoïdes empilés à l'intérieur.

    [:octicons-file-directory-24: Fichiers 3D](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/Chloroplaste)

-   :material-transit-connection-variant:{ .lg .middle } **La chaîne photosynthétique**

    ---

    ![La chaîne photosynthétique](images/materiel/chaine.png){ .illustration }

    Les complexes alignés sur leur membrane, et une goulotte pour faire
    circuler les électrons.

    [:octicons-file-directory-24: Fichiers 3D](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/photosynthesis_chain/full_chain)

-   :material-sync:{ .lg .middle } **Le cycle de Calvin-Benson-Bassham**

    ---

    ![La boîte du cycle de Calvin-Benson-Bassham](images/materiel/cycle.png){ .illustration }

    Une boîte à double tiroir : l'un reçoit les billes (les électrons) qui
    arrivent de la chaîne, l'autre les bonbons (le sucre) qui en sortent !

    [:octicons-file-directory-24: Fichiers 3D](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/photosynthesis_chain/full_chain/parts/Calvin_cycle)

</div>

Quelques accessoires complètent le set :
[:octicons-file-directory-24: Accessoires](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/Accessoires).

## À prévoir en plus des impressions

- des **billes en verre**, qui représentent les électrons, et d'autres en **métal** (diamètre 15 mm) pour les protons H^+^ ;
- des **bonbons**, qui représentent le sucre produit (pas d'électron… pas de bonbon !) ;
- si possible, un **microscope** pédagogique pour observer une feuille ;
- les [cartes](cartes.md), imprimées sur papier épais.

## Télécharger les fichiers

Chaque bouton « Fichiers 3D » ci-dessus ouvre le dossier correspondant sur
GitHub. Pour télécharger les pièces une à une, utilisez plutôt le
[tableau d'impression](#impression) ci-dessous.

Vous pouvez aussi télécharger **tout le projet d'un coup** (modèles, cartes,
guide, photos) :

[:material-download: Tout télécharger (zip)](https://github.com/cecile-lecampion/VCCV/archive/refs/heads/main.zip){ .md-button }

??? question "Je n'ai pas d'imprimante 3D, comment faire ?"
    De nombreux lieux proposent des imprimantes 3D en accès libre :
    fablabs, médiathèques, établissements scolaires, universités…
    Apportez simplement les fichiers téléchargés.

## Impression et montage { #impression }

Le tableau liste toutes les pièces à imprimer, élément par élément.
Un clic sur :material-download: télécharge directement le fichier.

??? info "Quel fichier ouvrir dans mon trancheur ?"
    - **.stl** : s'ouvre directement dans le logiciel d'impression
      (Bambu Studio, PrusaSlicer, Cura…).
    - **.zip** : à décompresser ; il contient un fichier **.obj** (la pièce)
      et parfois un **.mtl** (ses couleurs).
    - **.obj** (sans zip) : le lien ouvre la page du fichier sur GitHub ;
      cliquez sur l'icône :material-download: en haut à droite.
    - **.plasticity** (dossiers `src`) : fichiers sources, pour modifier les
      modèles avec le logiciel [Plasticity](https://www.plasticity.xyz/).
      Inutiles pour imprimer.

### Réglages communs

| Réglage | Valeur conseillée |
|---|---|
| Matériau | PLA |
| Buse | 0,4 mm |
| Hauteur de couche | 0,08 mm, surtout pour les pièces à assembler |
| Remplissage | 15 % par défaut ; peut être réduit à 10 % pour économiser du filament et du temps |
| Nombre de parois (périmètres) | 2 |

### Pièce par pièce

<!-- Pour chaque pièce : Nb = nombre d'exemplaires à imprimer pour un set,
     Supports = oui / non, Remarques = orientation, pause pour changer de
     couleur, collage, etc. -->

=== "Boîte-feuille"

    | Pièce | Fichier | Nb | Couleur | Supports | Remarques |
    |---|---|:-:|---|:-:|---|
    | Fond du pot | [fond.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Boite_feuille/fond.obj) | 1| Noir|Non |  |
    | Terre | [terre.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Boite_feuille/terre.obj) | 1| Marron|Non |  |
    | Couvercle | [couvercle.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Boite_feuille/couvercle.obj) | 1| Noir| oui | À imprimer creux vers le haut|
    | Couvercle *Arabidopsis* | [:material-download: At_couvercle.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Boite_feuille/At_couvercle.stl) | 1| Vert clair et vert foncé | Oui|  |
    | Plaques (pages) | [:material-download: Page_boite.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Boite_feuille/Page_boite.stl) | 6| Vert clair| Non|  |

=== "Cellule"

    | Pièce | Fichier | Nb | Couleur | Supports | Remarques |
    |---|---|:-:|---|:-:|---|
    | Détaillée – fond de la cellule | [:material-download: cell_fond.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/cell_fond.stl) | 1| Vert foncé| Non|  |
    | Noyau | [:material-download: noyau.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/noyau.stl) | 1| Noir| Oui + brim 8%|  |
    | Vacuole | [:material-download: vacuole.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/vacuole.stl) |1 |Translucide |Non |  |
    | Mitochondries | [:material-download: mitochondries.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/mitochondries.stl) |3 |Blanc |Oui + brim 8% |  |
    | Chloroplaste | [:material-download: chloroplaste.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/chloroplaste.stl) | 10|Vert clair | Oui + brim 8% |  |
    | Microscope – membrane | [membrane_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/membrane_micro.obj) |1|Vert foncé | Non| |
    | Cytoplasme | [cyto_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/cyto_micro.obj) | 1| Beige rosé| Non|  |
    | Vacuole | [vacuole_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/vacuole_micro.obj) | 1| Translucide| Non|  |
    | Chloroplastes | [chloroplaste_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/chloroplaste_micro.obj) | 12| Vert clair | Oui + brim 8% |  |

=== "Plus petits"

    | Pièce | Fichier | Nb | Couleur | Supports | Remarques |
    |---|---|:-:|---|:-:|---|
    | Feuille | [:material-download: leaf.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/leaf.zip) | 1|Vert clair et vert foncé| Oui | Impression très longue : envisager de peindre les nervures plutôt qu'une impression en deux couleurs|
    | Tiroir 1 | [:material-download: drawer1.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/drawer1.zip) | 1| Vert clair| Oui |  |
    | Tiroir 2 | [:material-download: drawer2.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/drawer2.zip) | 1| Vert clair| Oui | |
    | Attaches | [:material-download: fasteners.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/fasteners.zip) | 2| Vert clair| Non |  |
    | Soleil (soleil, bras, socle) | [:material-download: soleil complet final.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/soleil/obj/soleil%20complet%20final.zip) | 1| Jaune | Oui|  |
    | Goutte d'eau grande | [:material-download: goutte_grande.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/goutte/obj/goutte_grande.zip) | 1| Bleu| Oui |  |
    | Tiroir de la goutte | [:material-download: tiroir.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/goutte/obj/tiroir.zip) | 1| Bleu| Oui|  |
    | Goutte d'eau petite | [goutte_petite.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/goutte/obj/goutte_petite.obj) | 4 ou 5| Bleu| brim 8%|  |
    | CO~2~ – carbone (grand) | [:material-download: C_grand.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/obj/C_grand.zip) | 1| Noir| Oui|  À assembler avec les oxygènes|
    | Oxygène (grand) | [:material-download: O_grand.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/obj/O_grand.zip) | 2| Rouge| Oui | À assembler avec le carbone|
    | Tiroir du CO~2~ | [:material-download: tiroir.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/obj/tiroir.zip) | 1| Noir| Oui|  |
    | CO~2~ petit | [:material-download: CO2_petit.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/CO2_petit.stl) | 4 ou 5| Noir et rouge | Oui +brim 8% | Pour éviter les changements de couleur, imprimer en blanc et peindre |
    | O~2~ gros | [O2_gros.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/O2/O2_gros.obj) | 1| Rouge| Oui|  |
    | O~2~ petit | [:material-download: O2_petit.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/O2/O2_petit.stl) | 3| Rouge| Oui +brim 8% |  |
    | Sucre grand | [sucre_grand.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/obj/sucre_grand.obj) | 1| Translucide| Non | Pour l'aspect granuleux : *Fuzzy skin* sur *All walls*, *Fuzzy skin point distance* 0,1 |
    | Plaque des yeux | [plaque yeux.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/obj/plaque%20yeux.obj) |1 | Noir et blanc|Non |  |
    | Bouches | [:material-download: Mouth_stls.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/obj/Mouth_stls.zip) |1 | Blanc | Non |  |
    | Sucre petit | [:material-download: sucre_petit.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/sucre_petit.stl) | 1| Translucide| Non | Pour l'aspect granuleux : *Fuzzy skin* sur *All walls*, *Fuzzy skin point distance* 0,1 |

=== "Chloroplaste"

    | Pièce | Fichier | Nb | Couleur | Supports | Remarques |
    |---|---|:-:|---|:-:|---|
    | Fond | [chloroplast_down.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Chloroplaste/obj/chloroplast_down.obj) |1 | Translucide jaune | Oui | Le translucide permet de montrer que le vert ne vient pas de la membrane. On peut aussi l'imprimer en vert |
    | Couvercle | [couvercle.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Chloroplaste/obj/couvercle.obj) |1 | Translucide jaune | Oui | Le translucide permet de montrer que le vert ne vient pas de la membrane. On peut aussi l'imprimer en vert |
    | Thylakoïdes | [thylacoids.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Chloroplaste/obj/thylacoids.obj) | 1| Vert clair| Oui|  |

=== "Chaîne"

    | Pièce | Fichier | Nb | Couleur | Supports | Remarques |
    |---|---|:-:|---|:-:|---|
    | Socle 1 – PSII | [:material-download: bloc1_PSII.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/bases/obj/bloc1_PSII.zip) | 1 | Blanc et beige rosé | Oui |  |
    | Socle 2 – cytochrome *b~6~f* | [:material-download: bloc2_cytb6f.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/bases/obj/bloc2_cytb6f.zip) | 1 | Blanc et beige rosé | Oui |  |
    | Socle 3 – PSI | [:material-download: bloc3_PSI.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/bases/obj/bloc3_PSI.zip) | 1 | Blanc et beige rosé | Oui |  |
    | Socle 4 – ATP synthase | [:material-download: bloc4_ATPsynthase.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/bases/obj/bloc4_ATPsynthase.zip) | 1 | Blanc et beige rosé | Oui |  |
    | Photosystème II | [:material-download: PSII.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/PSII.zip) | 1 | Vert foncé | Oui |  |
    | Antennes du PSII – gauche | [:material-download: PSII_antennas_left.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/PSII_antennas_left.zip) | 4 | Vert | Non |  |
    | Antennes du PSII – droite | [:material-download: PSII_antennas_right.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/PSII_antennas_right.zip) | 2 | Vert | Non |  |
    | Cytochrome *b~6~f* | [:material-download: cytb6f.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/cytb6f.zip) | 1 | Rouge | Oui |  |
    | Photosystème I | [:material-download: PSI.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/PSI.zip) | 1 | Vert foncé | Oui |  |
    | Antennes du PSI | [:material-download: PSI_antennas.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/PSI_antennas.zip) | 2 | Vert | Non |  |
    | ATP synthase – protéine 1 (partie membranaire) | [:material-download: protein_1.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/protein_1.zip) | 1 | Rouge | Oui + brim 8 mm |  |
    | ATP synthase – protéine 2 | [:material-download: protein_2.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/protein_2.zip) | 1 | Rouge | Oui + brim 8 mm |  |
    | ATP synthase – protéine 3 (tête) | [:material-download: protein_3.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/protein_3.zip) | 1 | Rouge | Oui |  |
    | ATP synthase – axe | [:material-download: axis.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/axis.zip) | 1 | Au choix (pièce non visible) | Oui | 2 roulements à billes 686-ZZ sont nécessaires, par exemple :<br>diamètre intérieur 6 mm, diamètre extérieur 13 mm, épaisseur 5 mm<br>Référence amazon.fr : 686-ZZ roulements à billes miniatures, lot de 10, 6x13x5 mm |
    | ATP synthase – engrenage | [:material-download: gear.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/gear.zip) | 1 | Au choix (pièce non visible) | Oui |  |
    | ATP synthase – crémaillères | [:material-download: racks.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/racks.zip) | 1 | Au choix (pièce non visible) | Oui |  |
    | ATP synthase – guide | [:material-download: guide.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/guide.zip) | 1 | Au choix (pièce non visible) | Oui |  |
    | ATP synthase – réservoir A | [:material-download: container_A.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/container_A.zip) | 1 | Au choix (pièce non visible) | Oui |  |
    | ATP synthase – réservoir B | [:material-download: container_B.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/container_B.zip) | 1 | Au choix (pièce non visible) | Oui |  |
    | ATP synthase – verrou des billes | [:material-download: ball_bearing_lock.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/ball_bearing_lock.zip) | 1 | Au choix (pièce non visible) | Oui |  |
    | ATP synthase – supports | [:material-download: supports.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/supports.zip) | 1 | Au choix (pièce non visible) | Oui |  |
    | ATP synthase – outil d'alignement de l'axe | [:material-download: axis_alignment_tool.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/axis_alignment_tool.zip) | 1 | Au choix (pièce non visible) | Oui | Outil de montage, ne fait pas partie du modèle |
    | Cube ATP | [:material-download: ATP_cube.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/ATP_cube.zip) | 1 | Jaune | Non |  |
    | Goutte de départ – haut | [:material-download: start_waterdrop_up.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/start_waterdrop/obj/start_waterdrop_up.zip) | 1 | Bleu | Oui + brim 10% |  |
    | Goutte de départ – fond | [:material-download: start_waterdrop_down.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/start_waterdrop/obj/start_waterdrop_down.zip) | 1 | Bleu | Oui + brim 10% |  |
    | Chemin des protons | [:material-download: proton_path.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/proton_path/obj/proton_path.zip) | 1 | Blanc | Oui |  |
    | Supports du chemin des protons | [:material-download: proton_path_supports.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/proton_path/obj/proton_path_supports.zip) | 1 | Bleu | Non | 3 pièces (A, B, C) dans le fichier |

=== "Cycle de Calvin"

    | Pièce | Fichier | Nb | Couleur | Supports | Remarques |
    |---|---|:-:|---|:-:|---|
    | Noyau (bobine) | [:material-download: CBB-cycle_main.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/Calvin_cycle/obj/CBB-cycle_main.zip) | 1 | Blanc et noir | Oui |  |
    | Tiroirs | [:material-download: CBB-cycle_drawers.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/Calvin_cycle/obj/CBB-cycle_drawers.zip) | 1 | Blanc | Oui |  |

=== "Accessoires"

    | Pièce | Fichier | Nb | Couleur | Supports | Remarques |
    |---|---|:-:|---|:-:|---|
    | Énergie | [:material-download: energie.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Accessoires/energie.stl) | 5 | Jaune | Non |  |
    | Panneau stop | [:material-download: stop-sign.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Accessoires/stop-sign.stl) | 4 | Rouge et blanc | Non | Imprimer sur le dos |

### Réglages des supports

Les supports sont souvent difficiles à enlever, tout particulièrement sur les imprimantes Bambu Lab, qui privilégient la réussite de l'impression plutôt que la facilité de retrait des supports. Quelques réglages (dans Bambu Studio, onglet *Support*) facilitent le retrait :

| Réglage                          | Valeur       |
| -------------------------------- | ------------ |
| Type                             | tree (auto)  |
| Style                            | Tree Organic |
| Threshold angle                  | 15           |
| Remove small overhangs           | Oui          |
| Top Z distance                   | 0.32         |
| Bottom Z distance                | 0.16         |
| Base pattern                     | Hollow       |
| Interface pattern                | Concentric   |
| Independent support layer height | Oui          |

En contrepartie, les surplombs importants sont moins nets. L'idéal est d'utiliser un filament spécial pour l'interface des supports, mais cela équivaut à un changement de couleur, donc à une consommation de filament plus importante et à une impression plus longue. C'est en revanche la solution parfaite avec une imprimante à plusieurs têtes.

*Les instructions de montage seront ajoutées quand les modèles seront
finalisés.*
