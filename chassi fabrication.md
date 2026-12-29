## 🧩 Plans 3D — Châssis PETG (OpenSCAD v2)

- **Logiciel :** [OpenSCAD](https://openscad.org/) ([Téléchargements](https://openscad.org/downloads.html))
- **Dépôt d'origine :** `clempjdm-prog/lucas-pc-VOTRE-PC`
- **Matière conseillée :** PETG (remplissage 25–35 %, 4 périmètres sur la charnière)

> Choisis la pièce à exporter en STL via la variable `PART` : `"assembly"`, `"base"`, `"lid"` ou `"hinge_pin"`.

```openscad
// ============================================================================
// Projet : lucas-pc-VOTRE-PC (GitHub: clempjdm-prog/lucas-pc-VOTRE-PC)
// Piece  : Chassis PC portable DIY - v3 (capot ferme + Lucas PC arriere + base profonde)
// Materiau recommande : PETG
// ============================================================================

PART = "assembly"; // "assembly" | "base" | "lid" | "hinge_pin"

// --- Dimensions globales (meme empreinte base & ecran) ---
CASE_W   = 330;        // Largeur exterieure
CASE_D   = 155;        // Profondeur exterieure
WALL     = 3.0;        // Epaisseur parois PETG
CORNER_R = 8.0;        // Rayon d'arrondi

// --- Base profonde (sans plaque vissée, clavier 65% amovible) ---
BASE_H      = 44.0;    // Hauteur totale de la base (logement composants + decrochement)
KB_POCKET_H = 5.0;     // Profondeur du creux/marche pour poser le clavier
KB_W        = 306;     // Largeur logement clavier 65%
KB_D        = 112;     // Profondeur logement clavier 65%

// --- Compartiments internes (sous le clavier) ---
BAT_W = 152; BAT_D = 76; BAT_H = 24;   // Batterie externe 20 000 mAh
PI_W  = 88;  PI_D  = 58; PI_H  = 22;   // Raspberry Pi 4 Model B
SSD_W = 110; SSD_D = 34; SSD_H = 16;   // Boitier SSD NVMe USB 3.0

// --- Capot ecran 5 pouces paysage (referme derriere, grosses bordures) ---
LID_H        = 22.0;   // Epaisseur totale du capot
BACK_WALL    = 3.2;    // Paroi pleine derriere l'ecran (pas de trou)
MOD_W        = 145;    // Logement module 5" (ex. Touch Display 2)
MOD_D        = 94;     // Logement module 5"
MOD_DEPTH    = 15.5;   // Profondeur du logement (depuis la face avant)
VIEW_W       = 112;    // Fenetre visible paysage (~110.5 mm actif)
VIEW_D       = 66;     // Hauteur visible paysage

// --- Charniere PETG ---
HINGE_CLEARANCE = 0.45; // Jeu PETG
PIN_R           = 1.75; // Axe ~3.5 mm
KNUCKLE_R       = 5.5;  // Rayon oreilles charniere
KNUCKLE_COUNT   = 5;    // Nombre impair (3 base, 2 capot)

// --- Marquage arriere (derriere l'ecran) ---
LABEL_MAIN = "Lucas PC";
LABEL_REPO = "clempjdm-prog/lucas-pc-VOTRE-PC";

$fn = 48;

module rounded_box(w, d, h, r) {
    hull() {
        for (x = [r, w - r])
            for (y = [r, d - r])
                translate([x, y, 0])
                    cylinder(h = h, r = r);
    }
}

module vent_grid(cols, rows, pitch_x, pitch_y, hole_r, h) {
    for (ix = [0 : cols - 1])
        for (iy = [0 : rows - 1])
            translate([ix * pitch_x, iy * pitch_y, -1])
                cylinder(h = h + 2, r = hole_r);
}

module hinge_knuckles(is_base = true) {
    seg_w = CASE_W / KNUCKLE_COUNT;
    y_pos = CASE_D + KNUCKLE_R - 1.5;
    z_pos = is_base ? (BASE_H - KNUCKLE_R) : (LID_H / 2);

    for (i = [0 : KNUCKLE_COUNT - 1]) {
        parity = (i % 2 == 0);
        if ((is_base && parity) || (!is_base && !parity)) {
            x0 = i * seg_w + (parity ? 0 : HINGE_CLEARANCE);
            w  = seg_w - (parity ? HINGE_CLEARANCE : 2 * HINGE_CLEARANCE);
            difference() {
                translate([x0, y_pos, z_pos])
                    rotate([0, 90, 0])
                        cylinder(h = max(2, w), r = KNUCKLE_R);
                translate([x0 - 1, y_pos, z_pos])
                    rotate([0, 90, 0])
                        cylinder(h = max(4, w + 2), r = PIN_R + HINGE_CLEARANCE);
            }
        }
    }
}

module side_ports_cutouts() {
    z_port = 12;
    // Cote gauche : alimentation USB-C + cable clavier
    translate([-1, 34, z_port]) cube([WALL + 2, 16, 11]);
    translate([-1, 68, z_port]) cube([WALL + 2, 18, 11]);
    // Cote droit : USB 3.0 (SSD NVMe) + Micro-HDMI + Ethernet/Audio
    translate([CASE_W - WALL - 1, 26, z_port]) cube([WALL + 2, 20, 12]);
    translate([CASE_W - WALL - 1, 58, z_port]) cube([WALL + 2, 14, 10]);
    translate([CASE_W - WALL - 1, 88, z_port]) cube([WALL + 2, 24, 15]);
}

module base_chassis() {
    difference() {
        union() {
            rounded_box(CASE_W, CASE_D, BASE_H, CORNER_R);
            hinge_knuckles(true);
        }

        // Decrochement discret en haut pour poser le clavier 65% de facon amovible
        translate([(CASE_W - KB_W)/2, (CASE_D - KB_D)/2, BASE_H - KB_POCKET_H])
            rounded_box(KB_W, KB_D, KB_POCKET_H + 1, 4);

        // Cavite interne profonde sous le clavier
        translate([WALL + 4, WALL + 6, WALL])
            rounded_box(CASE_W - 2*(WALL + 4), CASE_D - 2*(WALL + 6), BASE_H - KB_POCKET_H - WALL - 2, 4);

        // Encoches ports sur les cotes
        side_ports_cutouts();

        // Ventilation sous le ventilateur
        translate([CASE_W - 76, CASE_D/2 - 12, 0])
            vent_grid(4, 4, 9, 9, 2.2, WALL);
    }

    // Cloisons basses de calage (batterie / Raspberry Pi 4 / SSD NVMe)
    inner_h = BASE_H - KB_POCKET_H - WALL - 4;
    translate([WALL + 6, WALL + 8, WALL]) {
        cube([BAT_W, BAT_D, min(BAT_H, inner_h)]);
        translate([BAT_W + 10, 0, 0])
            cube([PI_W, PI_D, min(PI_H, inner_h)]);
        translate([BAT_W + 10, BAT_D + 8, 0])
            cube([SSD_W, SSD_D, min(SSD_H, inner_h)]);
    }
}

module screen_lid() {
    difference() {
        union() {
            rounded_box(CASE_W, CASE_D, LID_H, CORNER_R);
            hinge_knuckles(false);
        }

        // Fenetre avant (face ecran) : ne traverse PAS BACK_WALL
        translate([(CASE_W - VIEW_W)/2, (CASE_D - VIEW_D)/2, -0.5])
            cube([VIEW_W, VIEW_D, BACK_WALL + 0.5]);

        // Logement module 5" (pose depuis l'avant, arrete avant l'arriere)
        translate([(CASE_W - MOD_W)/2, (CASE_D - MOD_D)/2, BACK_WALL])
            cube([MOD_W, MOD_D, min(MOD_DEPTH, LID_H - BACK_WALL - 1.5)]);
    }

    // Face arriere (derriere l'ecran) : "Lucas PC" entoure d'un cadre + trace GitHub
    frame_w = 156;
    frame_h = 30;
    fx = (CASE_W - frame_w) / 2;
    fy = (CASE_D - frame_h) / 2;

    translate([fx, fy, LID_H]) {
        difference() {
            cube([frame_w, frame_h, 1.4]);
            translate([2.5, 2.5, -0.2])
                cube([frame_w - 5.0, frame_h - 5.0, 1.8]);
        }
        translate([frame_w / 2, frame_h / 2, 0])
            linear_extrude(height = 1.4)
                text(LABEL_MAIN, size = 12.5, halign = "center", valign = "center", font = "Liberation Sans:style=Bold");
    }

    translate([CASE_W / 2, 7, LID_H])
        linear_extrude(height = 0.8)
            text(LABEL_REPO, size = 4.5, halign = "center", valign = "center", font = "Liberation Sans");
}

module hinge_pin() {
    cylinder(h = CASE_W + 12, r = PIN_R);
}

// --- Rendu ---
if (PART == "base") {
    base_chassis();
} else if (PART == "lid") {
    screen_lid();
} else if (PART == "hinge_pin") {
    hinge_pin();
} else {
    base_chassis();
    translate([0, CASE_D + 26, 0])
        screen_lid();
}
