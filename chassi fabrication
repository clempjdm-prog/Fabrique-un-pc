## 🧩 Plans 3D — Châssis PETG (OpenSCAD)

- **Logiciel :** [OpenSCAD](https://openscad.org/) ([Téléchargements](https://openscad.org/downloads.html))
- **Dépôt d'origine :** `clempjdm-prog/lucas-pc-VOTRE-PC`
- **Matière conseillée :** PETG (remplissage 25–35 %, 4 périmètres sur la charnière)

> Choisis la pièce à exporter en STL via la variable `PART` : `"assembly"`, `"base"`, `"keyboard_tray"`, `"lid"` ou `"hinge_pin"`.

```openscad
// ============================================================================
// Projet : lucas-pc-VOTRE-PC (GitHub: clempjdm-prog/lucas-pc-VOTRE-PC)
// Piece  : Chassis PC portable DIY - Raspberry Pi 4 + Ecran 5" + Clavier 65%
// Materiau recommande : PETG
// ============================================================================

PART = "assembly"; // "assembly" | "base" | "keyboard_tray" | "lid" | "hinge_pin"

// --- Dimensions globales (meme empreinte base & ecran) ---
CASE_W = 330;          // Largeur exterieure (format 65% + marges)
CASE_D = 145;          // Profondeur exterieure (alignee sur le capot ecran)
WALL   = 3.0;          // Epaisseur parois PETG
CORNER_R = 8.0;        // Rayon d'arrondi

// --- Hauteurs base & plateau anti-appui ---
BASE_INNER_H = 26.0;   // Hauteur interne sous plateau (Pi 4 + batterie + SSD)
TRAY_THICK   = 2.6;    // Epaisseur plateau de fixation clavier
KB_RECESS_H  = 6.0;    // Hauteur des butees autour du clavier 65%
KB_W         = 312;    // Largeur utile clavier 65% (sans pave numerique)
KB_D         = 104;    // Profondeur utile clavier 65%

// --- Compartiments internes (sous le plateau) ---
BAT_W = 155; BAT_D = 78; BAT_H = 22;   // Batterie externe 20 000 mAh
PI_W  = 88;  PI_D  = 58; PI_H  = 20;   // Raspberry Pi 4 Model B
SSD_W = 112; SSD_D = 36; SSD_H = 14;   // Boitier SSD NVMe USB 3.0
FAN_R = 15;                            // Petit ventilateur ~30mm

// --- Capot ecran 5 pouces paysage (avec grosses bordures) ---
LID_H        = 12.0;   // Epaisseur capot
SCREEN_W     = 122;    // Fenetre visible ecran 5" paysage
SCREEN_D     = 72;     // Hauteur visible ecran 5" paysage
BEZEL_LIP    = 2.0;    // Rebords de maintien de l'ecran

// --- Charniere PETG ---
HINGE_CLEARANCE = 0.45; // Jeu PETG (ajuster 0.35 - 0.6 selon imprimante)
PIN_R           = 1.75; // Rayon axe (diametre ~3.5 mm)
KNUCKLE_R       = 5.2;  // Rayon oreilles charniere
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
    z_pos = is_base ? (BASE_INNER_H + TRAY_THICK - KNUCKLE_R) : (LID_H / 2);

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

module base_chassis() {
    difference() {
        union() {
            rounded_box(CASE_W, CASE_D, BASE_INNER_H + WALL, CORNER_R);
            hinge_knuckles(true);
        }

        // Evidement interne principal
        translate([WALL, WALL, WALL])
            rounded_box(CASE_W - 2*WALL, CASE_D - 2*WALL, BASE_INNER_H + 2, max(2, CORNER_R - WALL));

        // Ventilation sous le ventilateur
        translate([CASE_W - 70, CASE_D/2 - 12, 0])
            vent_grid(4, 4, 9, 9, 2.2, WALL);
    }

    // Cloisons internes (batterie / Raspberry Pi 4 / SSD NVMe)
    translate([WALL + 4, WALL + 4, WALL]) {
        // Logement batterie (gauche)
        cube([BAT_W, BAT_D, min(BAT_H, BASE_INNER_H - 3)]);
        // Logement Raspberry Pi 4 (milieu)
        translate([BAT_W + 10, 0, 0])
            cube([PI_W, PI_D, min(PI_H, BASE_INNER_H - 3)]);
        // Logement SSD NVMe USB 3.0 (avant/bas)
        translate([BAT_W + 10, BAT_D + 8, 0])
            cube([SSD_W, SSD_D, min(SSD_H, BASE_INNER_H - 3)]);
    }

    // Plots de support pour le plateau clavier (anti-appui)
    for (x = [18, CASE_W/2, CASE_W - 18])
        for (y = [18, CASE_D - 18])
            translate([x - 4, y - 4, WALL])
                cube([8, 8, BASE_INNER_H - 2]);
}

module keyboard_tray() {
    // Plateau rigide de fixation au-dessus des composants
    difference() {
        rounded_box(CASE_W - 2*WALL - 0.6, CASE_D - 2*WALL - 0.6, TRAY_THICK, max(2, CORNER_R - WALL));
        // Passage cables (USB clavier / alimentation / NVMe)
        translate([CASE_W/2 - 38, CASE_D/2 - 26, -1])
            cube([24, 18, TRAY_THICK + 2]);
        // Passage air ventilateur
        translate([CASE_W - 62, CASE_D/2, -1])
            cylinder(h = TRAY_THICK + 2, r = FAN_R);
    }

    // Butées / cadres pour bloquer le clavier 65% sans appui direct sur la carte
    x_off = (CASE_W - 2*WALL - 0.6 - KB_W) / 2;
    y_off = (CASE_D - 2*WALL - 0.6 - KB_D) / 2;
    lip_t = 3.2;

    translate([x_off, y_off, TRAY_THICK]) {
        cube([KB_W, lip_t, KB_RECESS_H]);
        translate([0, KB_D - lip_t, 0]) cube([KB_W, lip_t, KB_RECESS_H]);
        cube([lip_t, KB_D, KB_RECESS_H]);
        translate([KB_W - lip_t, 0, 0]) cube([lip_t, KB_D, KB_RECESS_H]);
    }
}

module screen_lid() {
    difference() {
        union() {
            rounded_box(CASE_W, CASE_D, LID_H, CORNER_R);
            hinge_knuckles(false);
        }

        // Cavite arriere de l'ecran 5" (grosses bordures autour)
        translate([(CASE_W - SCREEN_W)/2, (CASE_D - SCREEN_D)/2, WALL])
            cube([SCREEN_W, SCREEN_D, LID_H]);

        // Fenetre visible avant (avec feuillure BEZEL_LIP)
        translate([(CASE_W - (SCREEN_W - 2*BEZEL_LIP))/2, (CASE_D - (SCREEN_D - 2*BEZEL_LIP))/2, -1])
            cube([SCREEN_W - 2*BEZEL_LIP, SCREEN_D - 2*BEZEL_LIP, WALL + 2]);
    }

    // Marquage "Lucas PC" entoure d'un cadre (visible sous l'ecran / face exterieure)
    frame_w = 136;
    frame_h = 26;
    fx = (CASE_W - frame_w) / 2;
    fy = 10;

    translate([fx, fy, 0]) {
        // Cadre entoure
        difference() {
            cube([frame_w, frame_h, 1.4]);
            translate([2.2, 2.2, -0.2])
                cube([frame_w - 4.4, frame_h - 4.4, 1.8]);
        }
        // Texte "Lucas PC"
        translate([frame_w / 2, frame_h / 2, 0])
            linear_extrude(height = 1.4)
                text(LABEL_MAIN, size = 11, halign = "center", valign = "center", font = "Liberation Sans:style=Bold");
    }

    // Trace discrete du depot GitHub sur le bord inferieur
    translate([CASE_W / 2, 4.5, 0])
        linear_extrude(height = 0.8)
            text(LABEL_REPO, size = 4.2, halign = "center", valign = "center", font = "Liberation Sans");
}

module hinge_pin() {
    cylinder(h = CASE_W + 12, r = PIN_R);
}

// --- Rendu ---
if (PART == "base") {
    base_chassis();
} else if (PART == "keyboard_tray") {
    keyboard_tray();
} else if (PART == "lid") {
    screen_lid();
} else if (PART == "hinge_pin") {
    hinge_pin();
} else {
    base_chassis();
    translate([WALL + 0.3, WALL + 0.3, BASE_INNER_H + WALL])
        keyboard_tray();
    translate([0, CASE_D + 22, 0])
        screen_lid();
}
