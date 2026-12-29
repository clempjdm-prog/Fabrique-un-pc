## 🧩 Plans 3D — Châssis PETG (OpenSCAD v2)

- **Logiciel :** [OpenSCAD](https://openscad.org/) ([Téléchargements](https://openscad.org/downloads.html))
- **Dépôt d'origine :** `clempjdm-prog/lucas-pc-VOTRE-PC`
- **Matière conseillée :** PETG (remplissage 25–35 %, 4 périmètres sur la charnière)

> Choisis la pièce à exporter en STL via la variable `PART` : `"assembly"`, `"base"`, `"lid"` ou `"hinge_pin"`.

```openscad
// ============================================================================
// Projet : lucas-pc-VOTRE-PC (GitHub: clempjdm-prog/lucas-pc-VOTRE-PC)
// Piece  : Chassis PC portable DIY - Raspberry Pi 4 + Ecran 5" (vraie taille) + Clavier 65%
// Materiau recommande : PETG
// ============================================================================

PART = "assembly"; // "assembly" | "base" | "lid" | "hinge_pin"

// --- Dimensions globales (meme empreinte base & ecran) ---
CASE_W   = 330;        // Largeur exterieure
CASE_D   = 155;        // Profondeur exterieure (alignee sur le capot ecran)
WALL     = 3.0;        // Epaisseur parois PETG
CORNER_R = 8.0;        // Rayon d'arrondi

// --- Base : bord large puis decrochement affiné pour clavier amovible ---
BASE_H         = 30.0; // Hauteur totale de la base
STEP_RIM_W     = 10.0; // Largeur du rebord large autour du clavier
KB_POCKET_D    = 4.5;  // Profondeur du creux (paroi affinee sous le clavier)
KB_W           = 306;  // Largeur logement clavier 65%
KB_D           = 112;  // Profondeur logement clavier 65%

// --- Compartiments internes (accessibles en retirant le clavier) ---
BAT_W = 152; BAT_D = 76; BAT_H = 22;   // Batterie externe 20 000 mAh
PI_W  = 88;  PI_D  = 58; PI_H  = 20;   // Raspberry Pi 4 Model B
SSD_W = 110; SSD_D = 34; SSD_H = 14;   // Boitier SSD NVMe USB 3.0

// --- Capot ecran 5 pouces paysage (cotes reelles + grosses bordures) ---
LID_H        = 18.0;   // Epaisseur capot (module 5" ~16 mm)
MOD_W        = 145;    // Logement module 5" (ex. Touch Display 2 ~143.5 mm)
MOD_D        = 94;     // Logement module 5" (ex. ~91.5 mm + jeu)
VIEW_W       = 112;    // Fenetre visible paysage (~110.5 mm actif)
VIEW_D       = 66;     // Hauteur visible paysage (~62-65 mm actif)

// --- Charniere PETG ---
HINGE_CLEARANCE = 0.45; // Jeu PETG
PIN_R           = 1.75; // Axe ~3.5 mm
KNUCKLE_R       = 5.5;  // Rayon oreilles charniere
KNUCKLE_COUNT   = 5;    // Nombre impair (3 base, 2 capot)

// --- Marquage sous l'ecran ---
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
    z_port = 11;
    // Cote gauche : alimentation USB-C + cable clavier
    translate([-1, 34, z_port]) cube([WALL + 2, 16, 10]);
    translate([-1, 68, z_port]) cube([WALL + 2, 18, 10]);
    // Cote droit : USB 3.0 (SSD NVMe) + Micro-HDMI + Ethernet/Audio
    translate([CASE_W - WALL - 1, 26, z_port]) cube([WALL + 2, 20, 11]);
    translate([CASE_W - WALL - 1, 58, z_port]) cube([WALL + 2, 14, 9]);
    translate([CASE_W - WALL - 1, 88, z_port]) cube([WALL + 2, 24, 14]);
}

module base_chassis() {
    difference() {
        union() {
            rounded_box(CASE_W, CASE_D, BASE_H, CORNER_R);
            hinge_knuckles(true);
        }

        // Decrochement discret en haut : paroi plus fine pour poser le clavier amovible
        translate([(CASE_W - KB_W)/2, (CASE_D - KB_D)/2, BASE_H - KB_POCKET_D])
            rounded_box(KB_W, KB_D, KB_POCKET_D + 1, 4);

        // Cavite interne sous le clavier (acces direct en retirant le clavier)
        translate([WALL + 4, WALL + 6, WALL])
            rounded_box(CASE_W - 2*(WALL + 4), CASE_D - 2*(WALL + 6), BASE_H - KB_POCKET_D - WALL - 2, 4);

        // Encoches ports sur les cotes
        side_ports_cutouts();

        // Grille ventilation sous le ventilateur
        translate([CASE_W - 76, CASE_D/2 - 12, 0])
            vent_grid(4, 4, 9, 9, 2.2, WALL);
    }

    // Cloisons basses de calage (n'empechent pas de retirer le clavier)
    translate([WALL + 6, WALL + 8, WALL]) {
        cube([BAT_W, BAT_D, min(BAT_H, BASE_H - KB_POCKET_D - WALL - 4)]);
        translate([BAT_W + 10, 0, 0])
            cube([PI_W, PI_D, min(PI_H, BASE_H - KB_POCKET_D - WALL - 4)]);
        translate([BAT_W + 10, BAT_D + 8, 0])
            cube([SSD_W, SSD_D, min(SSD_H, BASE_H - KB_POCKET_D - WALL - 4)]);
    }
}

module screen_lid() {
    difference() {
        union() {
            rounded_box(CASE_W, CASE_D, LID_H, CORNER_R);
            hinge_knuckles(false);
        }

        // Cavite arriere pour module 5" (grosses bordures autour)
        translate([(CASE_W - MOD_W)/2, (CASE_D - MOD_D)/2, WALL])
            cube([MOD_W, MOD_D, LID_H]);

        // Fenetre visible paysage (vraie zone active 5")
        translate([(CASE_W - VIEW_W)/2, (CASE_D - VIEW_D)/2, -1])
            cube([VIEW_W, VIEW_D, WALL + 2]);
    }

    // Marquage "Lucas PC" entoure d'un cadre sous l'ecran
    frame_w = 142;
    frame_h = 26;
    fx = (CASE_W - frame_w) / 2;
    fy = 8;

    translate([fx, fy, 0]) {
        difference() {
            cube([frame_w, frame_h, 1.4]);
            translate([2.2, 2.2, -0.2])
                cube([frame_w - 4.4, frame_h - 4.4, 1.8]);
        }
        translate([frame_w / 2, frame_h / 2, 0])
            linear_extrude(height = 1.4)
                text(LABEL_MAIN, size = 11, halign = "center", valign = "center", font = "Liberation Sans:style=Bold");
    }

    // Trace discrete du depot GitHub
    translate([CASE_W / 2, 3.5, 0])
        linear_extrude(height = 0.8)
            text(LABEL_REPO, size = 4.2, halign = "center", valign = "center", font = "Liberation Sans");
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
    translate([0, CASE_D + 24, 0])
        screen_lid();
}
