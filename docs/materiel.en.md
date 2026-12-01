# The kit

The kit is made of **3D-printed** pieces that can be assembled, taken apart,
combined or used on their own. They follow the workshop's zoom, from the
whole plant down to the photosynthetic chain.

!!! warning "Models being finalised"
    Some pieces are still evolving. The latest files are always in the
    folders listed below.

## The pieces, step by step

<div class="grid cards" markdown>

-   :material-flower:{ .lg .middle } **The leaf box**

    ---

    ![The leaf box](images/materiel/boite_feuille.png){ .illustration }

    An *Arabidopsis thaliana* rosette in its pot, which opens like a box
    onto panels describing the structure of the leaf. The panel visuals are
    printed on card and glued on.

    [:octicons-file-directory-24: 3D files](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/Boite_feuille)

-   :material-hexagon-multiple-outline:{ .lg .middle } **The plant cell**

    ---

    ![The detailed cell](images/materiel/cellule2.png){ .illustration-demi }
    ![The cell as seen under the microscope](images/materiel/cellule.png){ .illustration-demi }

    Two versions: a detailed cell, in which each compartment (nucleus,
    vacuole, mitochondria, chloroplast) can be handled separately, and a
    cell "as seen under the microscope", ideal for young children.

    [:octicons-file-directory-24: 3D files](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/Plant_cell)

-   :material-sun-thermometer:{ .lg .middle } **Photosynthesis for young children**

    ---

    ![Simplified photosynthesis](images/materiel/petits.png){ .illustration }

    A large leaf that receives water, CO~2~ and sunlight, and produces
    sugar and oxygen.

    [:octicons-file-directory-24: 3D files](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/Photosynth%C3%A8se_petits)

-   :material-pill:{ .lg .middle } **The chloroplast**

    ---

    ![The chloroplast](images/materiel/chloroplaste.png){ .illustration }

    A base, a lid… and the stacked thylakoids inside.

    [:octicons-file-directory-24: 3D files](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/Chloroplaste)

-   :material-transit-connection-variant:{ .lg .middle } **The photosynthetic chain**

    ---

    ![The photosynthetic chain](images/materiel/chaine.png){ .illustration }

    The complexes lined up on their membrane, and a chute along which the
    electrons travel.

    [:octicons-file-directory-24: 3D files](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/photosynthesis_chain)

-   :material-sync:{ .lg .middle } **The Calvin-Benson-Bassham cycle**

    ---

    ![The Calvin-Benson-Bassham cycle box](images/materiel/cycle.png){ .illustration }

    A box with two drawers: one receives the marbles (the electrons) coming
    from the chain, the other holds the sweets (the sugar) that come out!

    [:octicons-file-directory-24: 3D files](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/cycle%20Calvin)

</div>

A few accessories complete the kit:
[:octicons-file-directory-24: Accessories](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/Accessoires).

## What you need besides the printed pieces

- **Glass marbles**, which represent the electrons, and **metal** ones (15 mm diameter), which represent the H^+^ protons;
- **sweets**, which represent the sugar produced (no electrons… no sweets!);
- if possible, a school **microscope** to look at a leaf;
- the [cards](cartes.md), printed on thick paper.

## Downloading the files

Each "3D files" button above opens the corresponding folder on GitHub.
To download the pieces one by one, use the [printing table](#impression)
below instead.

You can also download **the whole project at once** (models, cards, guide,
photos):

[:material-download: Download everything (zip)](https://github.com/cecile-lecampion/VCCV/archive/refs/heads/main.zip){ .md-button }

??? question "I don't have a 3D printer. What can I do?"
    Many places offer open access to 3D printers: fablabs and makerspaces,
    libraries, schools, universities… Just bring the downloaded files.

## Printing and assembly { #impression }

The table lists every piece to print, element by element.
Clicking :material-download: downloads the file directly.

??? info "Which file do I open in my slicer?"
    - **.stl**: opens directly in your slicer (Bambu Studio, PrusaSlicer,
      Cura…).
    - **.zip**: unzip it; it contains an **.obj** file (the piece) and
      sometimes an **.mtl** file (its colours).
    - **.obj** (not zipped): the link opens the file's page on GitHub;
      click the :material-download: icon at the top right.
    - **.plasticity** (`src` folders): source files, to modify the models
      with [Plasticity](https://www.plasticity.xyz/). Not needed for printing.

### General settings

<!-- To be completed: settings that apply to every piece unless the table
     says otherwise. -->

| Setting | Recommended value |
|---|---|
| Material | |
| Nozzle | |
| Layer height | |
| Infill | |
| Walls | |

### Piece by piece

=== "Leaf box"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | Pot base | [fond.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Boite_feuille/fond.obj) |  |  |  |  |
    | Soil | [terre.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Boite_feuille/terre.obj) |  |  |  |  |
    | Lid | [couvercle.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Boite_feuille/couvercle.obj) |  |  |  |  |
    | *Arabidopsis* lid | [:material-download: At_couvercle.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Boite_feuille/At_couvercle.stl) |  |  |  |  |
    | Panels (pages) | [:material-download: Page_boite.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Boite_feuille/Page_boite.stl) |  |  |  |  |

=== "Cell"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | **Detailed** – cell base | [:material-download: cell_fond.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/cell_fond.stl) |  |  |  |  |
    | Nucleus | [:material-download: noyau.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/noyau.stl) |  |  |  |  |
    | Vacuole | [:material-download: vacuole.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/vacuole.stl) |  |  |  |  |
    | Mitochondria | [:material-download: mitochondries.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/mitochondries.stl) |  |  |  |  |
    | Chloroplast | [:material-download: chloroplaste.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/chloroplaste.stl) |  |  |  |  |
    | **Microscope** – membrane | [membrane_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/membrane_micro.obj) |  |  |  |  |
    | Cytoplasm | [cyto_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/cyto_micro.obj) |  |  |  |  |
    | Vacuole | [vacuole_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/vacuole_micro.obj) |  |  |  |  |
    | Chloroplasts | [chloroplaste_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/chloroplaste_micro.obj) |  |  |  |  |

=== "Little ones"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | **Leaf** | [:material-download: leaf.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/leaf.zip) |  |  |  |  |
    | Drawer 1 | [:material-download: drawer1.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/drawer1.zip) |  |  |  |  |
    | Drawer 2 | [:material-download: drawer2.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/drawer2.zip) |  |  |  |  |
    | Fasteners | [:material-download: fasteners.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/fasteners.zip) |  |  |  |  |
    | **Sun** (sun, arms, base) | [:material-download: soleil complet final.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/soleil/obj/soleil%20complet%20final.zip) |  |  |  |  |
    | Large **water drop** | [:material-download: goutte_grande.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/goutte/obj/goutte_grande.zip) |  |  |  |  |
    | Water drop drawer | [:material-download: tiroir.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/goutte/obj/tiroir.zip) |  |  |  |  |
    | Small water drop | [goutte_petite.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/goutte/obj/goutte_petite.obj) |  |  |  |  |
    | **CO~2~** – carbon (large) | [:material-download: C_grand.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/obj/C_grand.zip) |  |  |  |  |
    | Oxygen (large) | [:material-download: O_grand.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/obj/O_grand.zip) |  |  |  |  |
    | CO~2~ drawer | [:material-download: tiroir.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/obj/tiroir.zip) |  |  |  |  |
    | Small CO~2~ | [:material-download: CO2_petit.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/CO2_petit.stl) |  |  |  |  |
    | Large **O~2~** | [O2_gros.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/O2/O2_gros.obj) |  |  |  |  |
    | Small O~2~ | [:material-download: O2_petit.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/O2/O2_petit.stl) |  |  |  |  |
    | Large **sugar** | [sucre_grand.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/obj/sucre_grand.obj) |  |  |  |  |
    | Eye plate | [plaque yeux.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/obj/plaque%20yeux.obj) |  |  |  |  |
    | Mouths | [:material-download: Mouth_stls.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/obj/Mouth_stls.zip) |  |  |  |  |
    | Small sugar | [:material-download: sucre_petit.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/sucre_petit.stl) |  |  |  |  |

=== "Chloroplast"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | Base | [chloroplast_down.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Chloroplaste/obj/chloroplast_down.obj) |  |  |  |  |
    | Lid | [couvercle.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Chloroplaste/obj/couvercle.obj) |  |  |  |  |
    | Thylakoids | [thylacoids.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Chloroplaste/obj/thylacoids.obj) |  |  |  |  |

=== "Chain"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | **Base** 1 – PSII | [:material-download: bloc1_PSII.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/base/obj/bloc1_PSII.zip) |  |  |  |  |
    | Base 2 – cytochrome *b~6~f* | [:material-download: bloc2_cytb6f.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/base/obj/bloc2_cytb6f.zip) |  |  |  |  |
    | Base 3 – PSI | [:material-download: bloc3_PSI.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/base/obj/bloc3_PSI.zip) |  |  |  |  |
    | Base 4 – ATP synthase | [:material-download: bloc4_ATPsynthase.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/base/obj/bloc4_ATPsynthase.zip) |  |  |  |  |
    | **Photosystem II** | [:material-download: PS2.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/elements/obj/PS2.zip) |  |  |  |  |
    | Cytochrome *b~6~f* | [:material-download: cytb6f.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/elements/obj/cytb6f.zip) |  |  |  |  |
    | Photosystem I | [:material-download: PS1.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/elements/obj/PS1.zip) |  |  |  |  |
    | Antenna | [:material-download: antenna.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/elements/obj/antenna.zip) |  |  |  |  |
    | Antenna with hole | [:material-download: antenna_hole.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/elements/obj/antenna_hole.zip) |  |  |  |  |
    | ATP cube | [cube ATP.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/photosynthesis_chain/ATPsynthase/obj/cube%20ATP.obj) |  |  |  |  |
    | **Starting water drop** – top | [:material-download: start_waterdrop_up.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/start_waterdrop/obj/start_waterdrop_up.zip) |  |  |  |  |
    | Starting water drop – bottom | [:material-download: start_waterdrop_down.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/start_waterdrop/obj/start_waterdrop_down.zip) |  |  |  |  |
    | **Proton path** | [:material-download: proton_path.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/proton_path/obj/proton_path.zip) |  |  |  |  |
    | Proton path support | [:material-download: proton_path_support.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/proton_path/obj/proton_path_support.zip) |  |  |  |  |

=== "Calvin cycle"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | Core (spool) | [:material-download: cycle_noyeau.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/cycle%20Calvin/obj/cycle_noyeau.zip) |  |  |  |  |
    | Drawers | [:material-download: cycle_tiroirs.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/cycle%20Calvin/obj/cycle_tiroirs.zip) |  |  |  |  |

=== "Accessories"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | Energy | [:material-download: energie.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Accessoires/energie.stl) |  |  |  |  |
    | Stop sign | [:material-download: stop-sign.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Accessoires/stop-sign.stl) |  |  |  |  |

*Assembly instructions will be added once the models are finalised.*
