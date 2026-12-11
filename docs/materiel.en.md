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

    [:octicons-file-directory-24: 3D files](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/photosynthesis_chain/full_chain)

-   :material-sync:{ .lg .middle } **The Calvin-Benson-Bassham cycle**

    ---

    ![The Calvin-Benson-Bassham cycle box](images/materiel/cycle.png){ .illustration }

    A box with two drawers: one receives the marbles (the electrons) coming
    from the chain, the other holds the sweets (the sugar) that come out!

    [:octicons-file-directory-24: 3D files](https://github.com/cecile-lecampion/VCCV/tree/main/Modele_3D/photosynthesis_chain/full_chain/parts/Calvin_cycle)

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

| Setting | Recommended value |
|---|---|
| Material | PLA |
| Nozzle | 0.4 mm |
| Layer height | 0.08 mm, especially for pieces that fit together |
| Infill | 15% by default; can be reduced to 10% to save filament and time |
| Number of walls (perimeters) | 2 |

### Piece by piece

=== "Leaf box"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | Pot base | [fond.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Boite_feuille/fond.obj) | 1 | Black | No |  |
    | Soil | [terre.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Boite_feuille/terre.obj) | 1 | Brown | No |  |
    | Lid | [couvercle.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Boite_feuille/couvercle.obj) | 1 | Black | Yes | Print hollow side up |
    | *Arabidopsis* lid | [:material-download: At_couvercle.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Boite_feuille/At_couvercle.stl) | 1 | Light and dark green | Yes |  |
    | Panels (pages) | [:material-download: Page_boite.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Boite_feuille/Page_boite.stl) | 6 | Light green | No |  |

=== "Cell"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | Detailed – cell base | [:material-download: cell_fond.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/cell_fond.stl) | 1 | Dark green | No |  |
    | Nucleus | [:material-download: noyau.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/noyau.stl) | 1 | Black | Yes + 8% brim |  |
    | Vacuole | [:material-download: vacuole.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/vacuole.stl) | 1 | Translucent | No |  |
    | Mitochondria | [:material-download: mitochondries.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/mitochondries.stl) | 3 | White | Yes + 8% brim |  |
    | Chloroplast | [:material-download: chloroplaste.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Plant_cell/ceel_detailled/chloroplaste.stl) | 10 | Light green | Yes + 8% brim |  |
    | Microscope – membrane | [membrane_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/membrane_micro.obj) | 1 | Dark green | No |  |
    | Cytoplasm | [cyto_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/cyto_micro.obj) | 1 | Pinkish beige | No |  |
    | Vacuole | [vacuole_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/vacuole_micro.obj) | 1 | Translucent | No |  |
    | Chloroplasts | [chloroplaste_micro.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Plant_cell/Cell_micro/chloroplaste_micro.obj) | 12 | Light green | Yes + 8% brim |  |

=== "Little ones"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | Leaf | [:material-download: leaf.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/leaf.zip) | 1 | Light and dark green | Yes | Very long print: consider painting the veins rather than printing in two colours |
    | Drawer 1 | [:material-download: drawer1.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/drawer1.zip) | 1 | Light green | Yes |  |
    | Drawer 2 | [:material-download: drawer2.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/drawer2.zip) | 1 | Light green | Yes |  |
    | Fasteners | [:material-download: fasteners.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/leaf_with_colored_vein/obj/fasteners.zip) | 2 | Light green | No |  |
    | Sun (sun, arms, base) | [:material-download: soleil complet final.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/soleil/obj/soleil%20complet%20final.zip) | 1 | Yellow | Yes |  |
    | Large water drop | [:material-download: goutte_grande.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/goutte/obj/goutte_grande.zip) | 1 | Blue | Yes |  |
    | Water drop drawer | [:material-download: tiroir.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/goutte/obj/tiroir.zip) | 1 | Blue | Yes |  |
    | Small water drop | [goutte_petite.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/goutte/obj/goutte_petite.obj) | 4 or 5 | Blue | 8% brim |  |
    | CO~2~ – carbon (large) | [:material-download: C_grand.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/obj/C_grand.zip) | 1 | Black | Yes | To be assembled with the oxygens |
    | Oxygen (large) | [:material-download: O_grand.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/obj/O_grand.zip) | 2 | Red | Yes | To be assembled with the carbon |
    | CO~2~ drawer | [:material-download: tiroir.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/obj/tiroir.zip) | 1 | Black | Yes |  |
    | Small CO~2~ | [:material-download: CO2_petit.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/CO2/CO2_petit.stl) | 4 or 5 | Black and red | Yes + 8% brim | To avoid colour changes, print in white and paint |
    | Large O~2~ | [O2_gros.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/O2/O2_gros.obj) | 1 | Red | Yes |  |
    | Small O~2~ | [:material-download: O2_petit.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/O2/O2_petit.stl) | 3 | Red | Yes + 8% brim |  |
    | Large sugar | [sucre_grand.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/obj/sucre_grand.obj) | 1 | Translucent | No | For a grainy look: *Fuzzy skin* on *All walls*, *Fuzzy skin point distance* 0.1 |
    | Eye plate | [plaque yeux.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/obj/plaque%20yeux.obj) | 1 | Black and white | No |  |
    | Mouths | [:material-download: Mouth_stls.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/obj/Mouth_stls.zip) | 1 | White | No |  |
    | Small sugar | [:material-download: sucre_petit.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Photosynth%C3%A8se_petits/sucre/sucre_petit.stl) | 1 | Translucent | No | For a grainy look: *Fuzzy skin* on *All walls*, *Fuzzy skin point distance* 0.1 |

=== "Chloroplast"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | Base | [chloroplast_down.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Chloroplaste/obj/chloroplast_down.obj) | 1 | Translucent yellow | Yes | Translucent filament shows that the green colour does not come from the membrane. It can also be printed in green |
    | Lid | [couvercle.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Chloroplaste/obj/couvercle.obj) | 1 | Translucent yellow | Yes | Translucent filament shows that the green colour does not come from the membrane. It can also be printed in green |
    | Thylakoids | [thylacoids.obj](https://github.com/cecile-lecampion/VCCV/blob/main/Modele_3D/Chloroplaste/obj/thylacoids.obj) | 1 | Light green | Yes |  |

=== "Chain"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | Base 1 – PSII | [:material-download: bloc1_PSII.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/bases/obj/bloc1_PSII.zip) | 1 | White and pinkish beige | Yes |  |
    | Base 2 – cytochrome *b~6~f* | [:material-download: bloc2_cytb6f.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/bases/obj/bloc2_cytb6f.zip) | 1 | White and pinkish beige | Yes |  |
    | Base 3 – PSI | [:material-download: bloc3_PSI.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/bases/obj/bloc3_PSI.zip) | 1 | White and pinkish beige | Yes |  |
    | Base 4 – ATP synthase | [:material-download: bloc4_ATPsynthase.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/bases/obj/bloc4_ATPsynthase.zip) | 1 | White and pinkish beige | Yes |  |
    | Photosystem II | [:material-download: PSII.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/PSII.zip) | 1 | Dark green | Yes |  |
    | PSII antennas – left | [:material-download: PSII_antennas_left.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/PSII_antennas_left.zip) | 4 | Green | No |  |
    | PSII antennas – right | [:material-download: PSII_antennas_right.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/PSII_antennas_right.zip) | 2 | Green | No |  |
    | Cytochrome *b~6~f* | [:material-download: cytb6f.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/cytb6f.zip) | 1 | Red | Yes |  |
    | Photosystem I | [:material-download: PSI.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/PSI.zip) | 1 | Dark green | Yes |  |
    | PSI antennas | [:material-download: PSI_antennas.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/elements/obj/PSI_antennas.zip) | 2 | Green | No |  |
    | ATP synthase – protein 1 (membrane part) | [:material-download: protein_1.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/protein_1.zip) | 1 | Red | Yes + 8 mm brim |  |
    | ATP synthase – protein 2 | [:material-download: protein_2.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/protein_2.zip) | 1 | Red | Yes + 8 mm brim |  |
    | ATP synthase – protein 3 (head) | [:material-download: protein_3.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/protein_3.zip) | 1 | Red | Yes |  |
    | ATP synthase – axis | [:material-download: axis.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/axis.zip) | 1 | Any (hidden part) | Yes | Two 686-ZZ ball bearings are required, for example:<br>inner diameter 6 mm, outer diameter 13 mm, thickness 5 mm<br>Reference on amazon.fr: 686-ZZ miniature ball bearings, pack of 10, 6x13x5 mm |
    | ATP synthase – gear | [:material-download: gear.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/gear.zip) | 1 | Any (hidden part) | Yes |  |
    | ATP synthase – racks | [:material-download: racks.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/racks.zip) | 1 | Any (hidden part) | Yes |  |
    | ATP synthase – guide | [:material-download: guide.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/guide.zip) | 1 | Any (hidden part) | Yes |  |
    | ATP synthase – container A | [:material-download: container_A.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/container_A.zip) | 1 | Any (hidden part) | Yes |  |
    | ATP synthase – container B | [:material-download: container_B.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/container_B.zip) | 1 | Any (hidden part) | Yes |  |
    | ATP synthase – ball lock | [:material-download: ball_bearing_lock.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/ball_bearing_lock.zip) | 1 | Any (hidden part) | Yes |  |
    | ATP synthase – supports | [:material-download: supports.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/supports.zip) | 1 | Any (hidden part) | Yes |  |
    | ATP synthase – axis alignment tool | [:material-download: axis_alignment_tool.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/axis_alignment_tool.zip) | 1 | Any (hidden part) | Yes | Assembly tool, not part of the model |
    | ATP cube | [:material-download: ATP_cube.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/ATPsynthase/obj/ATP_cube.zip) | 1 | Yellow | No |  |
    | Starting water drop – top | [:material-download: start_waterdrop_up.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/start_waterdrop/obj/start_waterdrop_up.zip) | 1 | Blue | Yes + 10% brim |  |
    | Starting water drop – bottom | [:material-download: start_waterdrop_down.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/start_waterdrop/obj/start_waterdrop_down.zip) | 1 | Blue | Yes + 10% brim |  |
    | Proton path | [:material-download: proton_path.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/proton_path/obj/proton_path.zip) | 1 | White | Yes |  |
    | Proton path supports | [:material-download: proton_path_supports.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/proton_path/obj/proton_path_supports.zip) | 1 | Blue | No | 3 parts (A, B, C) in the file |

=== "Calvin cycle"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | Core (spool) | [:material-download: CBB-cycle_main.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/Calvin_cycle/obj/CBB-cycle_main.zip) | 1 | White and black | Yes |  |
    | Drawers | [:material-download: CBB-cycle_drawers.zip](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/photosynthesis_chain/full_chain/parts/Calvin_cycle/obj/CBB-cycle_drawers.zip) | 1 | White | Yes |  |

=== "Accessories"

    | Piece | File | Qty | Colour | Supports | Notes |
    |---|---|:-:|---|:-:|---|
    | Energy | [:material-download: energie.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Accessoires/energie.stl) | 5 | Yellow | No |  |
    | Stop sign | [:material-download: stop-sign.stl](https://github.com/cecile-lecampion/VCCV/raw/main/Modele_3D/Accessoires/stop-sign.stl) | 4 | Red and white | No | Print on its back |

### Support settings

Supports are often hard to remove, especially on Bambu Lab printers, which
favour print success over easy support removal. A few settings (in Bambu
Studio, *Support* tab) make removal easier:

| Setting                          | Value        |
| -------------------------------- | ------------ |
| Type                             | tree (auto)  |
| Style                            | Tree Organic |
| Threshold angle                  | 15           |
| Remove small overhangs           | Yes          |
| Top Z distance                   | 0.32         |
| Bottom Z distance                | 0.16         |
| Base pattern                     | Hollow       |
| Interface pattern                | Concentric   |
| Independent support layer height | Yes          |

On the other hand, large overhangs come out less clean. Ideally, use a
dedicated support filament for the support interface, but this amounts to a
colour change, meaning more filament and a longer print. It is, however,
the perfect solution on printers with several print heads.

*Assembly instructions will be added once the models are finalised.*
