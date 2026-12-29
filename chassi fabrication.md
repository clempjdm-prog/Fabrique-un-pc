## 🧩 Plans 3D — Châssis PETG (OpenSCAD v2)

- **Logiciel :** [OpenSCAD](https://openscad.org/) ([Téléchargements](https://openscad.org/downloads.html))
- **Dépôt d'origine :** `clempjdm-prog/lucas-pc-VOTRE-PC`
- **Matière conseillée :** PETG (remplissage 25–35 %, 4 périmètres sur la charnière)

> Choisis la pièce à exporter en STL via la variable `PART` : `"assembly"`, `"base"`, `"lid"` ou `"hinge_pin"`.

```openscad
// ============================================================================
// Projet : lucas-pc-VOTRE-PC (GitHub: clempjdm-prog/lucas-pc-VOTRE-PC)
// Piece  : Chassis PC portable DIY - v4 (cuve creuse + cloisons + plots vis)
// Materiau recommande : PETG
// ============================================================================

PART = "assembly"; // "assembly" | "base" | "lid" | "hinge_pin"

// --- Dimensions globales ---
CASE_W   = 330;        // Largeur exterieure
CASE_D   = 155;        // Profondeur exterieure
FLOOR_T  = 3.0;        // Epaisseur du fond (cuve vide au-dessus)
WALL_T   = 3.2;        // Epaisseur des parois externes
CORNER_R = 8.0;        // Rayon d'arrondi

// --- Base creuse + rebord fin pour clavier 65% ---
BASE_H     = 42.0;     // Hauteur totale de la base
KB_LIP_H   = 3.5;      // Hauteur du rebord fin qui retient le clavier
KB_LIP_T   = 2.2;      // Epaisseur fine de la levre / bordure clavier
KB_W       = 306;      // Largeur du clavier 65%
KB_D       = 112;      // Profondeur du clavier 65%

// --- Compartiments internes (cloisons basses, pas de remplissage) ---
DIV_H      = 12.0;     // Hauteur des cloisons de separation
DIV_T      = 2.0;      // Epaisseur des cloisons
BAT_W      = 148;      // Zone batterie (gauche)
PI_ZONE_W  = 96;       // Zone Raspberry Pi 4 (milieu)
SSD_ZONE_W = 64;       // Zone SSD NVMe + adaptateur (droite)

// --- Vis (plots pleins + trous de vis) ---
SCREW_OUT_R  = 3.2;    // Rayon plot de vis
SCREW_HOLE_R = 1.25;   // Avant-trou (~M2.5 / autotaraudeuse PETG)
POST_H       = 6.0;    // Hauteur plots de fixation

// --- Capot ecran 5 pouces paysage (referme derriere, grosses bordures) ---
LID_H        = 22.0;
BACK_WALL    = 3.2;
MOD_W        = 145;
MOD_D        = 94;
MOD_DEPTH    = 15.5;
VIEW_W       = 112;
VIEW_D       = 66;

// --- Charniere PETG ---
HINGE_CLEARANCE = 0.45;
PIN_R           = 1.75;
KNUCKLE_R       = 5.5;
KNUCKLE_COUNT   = 5;

// --- Marquage arriere ---
LABEL_MAIN = "Lucas PC";
LABEL_REPO = "clempjdm-prog/lucas-pc-VOTRE-PC";

$fn = 48;

module rounded_rect_2d(w, d, r) {
    hull() {
        for (x = [r, w - r])
            for (y = [r, d - r])
                translate([x, y])
                    circle(r = r);
    }
}

module hollow_shell(w, d, h, wall, floor_t, r) {
    difference() {
        linear_extrude(height = h)
            rounded_rect_2d(w, d, r);
        translate([wall, wall, floor_t])
            linear_extrude(height = h - floor_t + 1)
                rounded_rect_2d(max(4, w - 2*wall), max(4, d - 2*wall), max(1, r - wall));
    }
}

module screw_post(x, y, h) {
    translate([x, y, FLOOR_T])
        difference() {
            cylinder(h = h, r = SCREW_OUT_R);
            translate([0, 0, -0.5])
                cylinder(h = h + 1, r = SCREW_HOLE_R);
        }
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
    // Gauche : alimentation USB-C + cable clavier
    translate([-1, 34, z_port]) cube([WALL_T + 2, 16, 11]);
    translate([-1, 68, z_port]) cube([WALL_T + 2, 18, 11]);
    // Droite : USB 3.0 (SSD NVMe) + Micro-HDMI + Ethernet/Audio
    translate([CASE_W - WALL_T - 1, 26, z_port]) cube([WALL_T + 2, 20, 12]);
    translate([CASE_W - WALL_T - 1, 58, z_port]) cube([WALL_T + 2, 14, 10]);
    translate([CASE_W - WALL_T - 1, 88, z_port]) cube([WALL_T + 2, 24, 15]);
}

module base_chassis() {
    difference() {
        union() {
            // Cuve principale vide (sans plateforme au-dessus)
            hollow_shell(CASE_W, CASE_D, BASE_H - KB_LIP_H, WALL_T, FLOOR_T, CORNER_R);

            // Rebord fin en haut pour poser/caler le clavier 65%
            translate([(CASE_W - KB_W)/2 - KB_LIP_T, (CASE_D - KB_D)/2 - KB_LIP_T, BASE_H - KB_LIP_H])
                hollow_shell(
                    KB_W + 2*KB_LIP_T,
                    KB_D + 2*KB_LIP_T,
                    KB_LIP_H,
                    KB_LIP_T,
                    0,
                    4
                );

            hinge_knuckles(true);
        }

        // Encoches ports sur les cotes
        side_ports_cutouts();

        // Aerations sous le fond (zone Raspberry Pi 4)
        for (ix = [0 : 3])
            for (iy = [0 : 3])
                translate([WALL_T + BAT_W + 18 + ix*9, 45 + iy*9, -1])
                    cylinder(h = FLOOR_T + 2, r = 2.2);
    }

    // --- Petites cloisons basses de separation (Batterie / Carte mere / SSD) ---
    inner_d = CASE_D - 2*WALL_T;
    x_bat = WALL_T;
    x_pi  = x_bat + BAT_W;
    x_ssd = x_pi + PI_ZONE_W;

    // Cloison entre Batterie et Raspberry Pi 4
    translate([x_pi, WALL_T, FLOOR_T])
        cube([DIV_T, inner_d, DIV_H]);

    // Cloison entre Raspberry Pi 4 et SSD NVMe
    translate([x_ssd, WALL_T, FLOOR_T])
        cube([DIV_T, inner_d, DIV_H]);

    // --- Plots de vis (coins de cuve + entraxe Raspberry Pi 4 : 58 x 49 mm) ---
    screw_post(14, 14, POST_H);
    screw_post(CASE_W - 14, 14, POST_H);
    screw_post(14, CASE_D - 14, POST_H);
    screw_post(CASE_W - 14, CASE_D - 14, POST_H);

    pi_cx = x_pi + PI_ZONE_W / 2;
    pi_cy = CASE_D / 2;
    for (dx = [-29, 29])
        for (dy = [-24.5, 24.5])
            screw_post(pi_cx + dx, pi_cy + dy, POST_H);
}

module screen_lid() {
    difference() {
        union() {
            linear_extrude(height = LID_H)
                rounded_rect_2d(CASE_W, CASE_D, CORNER_R);
            hinge_knuckles(false);
        }

        // Fenetre avant 5" (fermee derriere par BACK_WALL)
        translate([(CASE_W - VIEW_W)/2, (CASE_D - VIEW_D)/2, -0.5])
            cube([VIEW_W, VIEW_D, BACK_WALL + 0.5]);

        // Logement module 5" (pose depuis l'avant)
        translate([(CASE_W - MOD_W)/2, (CASE_D - MOD_D)/2, BACK_WALL])
            cube([MOD_W, MOD_D, min(MOD_DEPTH, LID_H - BACK_WALL - 1.5)]);
    }

    // Face arriere : "Lucas PC" entoure d'un cadre + trace GitHub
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
