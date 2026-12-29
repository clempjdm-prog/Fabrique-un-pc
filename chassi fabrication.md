## 🧩 Plans 3D — Châssis PETG (OpenSCAD v2)

- **Logiciel :** [OpenSCAD](https://openscad.org/) ([Téléchargements](https://openscad.org/downloads.html))
- **Dépôt d'origine :** `clempjdm-prog/lucas-pc-VOTRE-PC`
- **Matière conseillée :** PETG (remplissage 25–35 %, 4 périmètres sur la charnière)

> Choisis la pièce à exporter en STL via la variable `PART` : `"assembly"`, `"base"`, `"lid"` ou `"hinge_pin"`.

```openscad
// ============================================================================
// Projet : lucas-pc-VOTRE-PC (GitHub: clempjdm-prog/lucas-pc-VOTRE-PC)
// Piece  : Chassis PC portable DIY - v5.1 (bordures clavier + tige charniere)
// Materiau recommande : PETG
// ============================================================================

PART = "assembly"; // "assembly" | "base" | "lid" | "hinge_pin"

// --- Dimensions globales ---
CASE_W   = 330;        // Largeur exterieure
CASE_D   = 155;        // Profondeur exterieure
FLOOR_T  = 3.0;        // Epaisseur du fond
WALL_T   = 3.4;        // Epaisseur des parois externes
CORNER_R = 8.0;        // Rayon d'arrondi

// --- Base creuse + rebord clavier large, bas et colle au bord ---
BASE_H     = 42.0;     // Hauteur totale de la base
KB_RIM_H   = 2.6;      // Rebord bas pour poser le clavier sans le bloquer
KB_RIM_W   = 8.5;      // Bordure elargie (fusionnee sur le bord haut)
KB_W       = 306;      // Largeur utile clavier 65%
KB_D       = 112;      // Profondeur utile clavier 65%
KB_LEDGE_Z = BASE_H - 6.0; // Hauteur du rebord d'appui abaisse
KB_LEDGE_W = 12.0;     // Largeur de la bordure elargie sur les cotes/avant
KB_LEDGE_H = 3.2;      // Epaisseur de la bordure d'appui

// --- Compartiments internes (gauche -> droite) ---
PI_ZONE_W  = 96;       // 1. Raspberry Pi 4 (cote gauche, ports alignes)
BAT_W      = 150;      // 2. Batterie externe (milieu)
SSD_ZONE_W = 68;       // 3. SSD NVMe + adaptateur (droite)
DIV_H      = 12.0;     // Hauteur cloisons basses
DIV_T      = 2.0;      // Epaisseur cloisons

// --- Vis Raspberry Pi 4 (demontage rapide) ---
SCREW_OUT_R  = 3.2;
SCREW_HOLE_R = 1.3;
POST_H       = 6.0;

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

module ports_cutouts() {
    z_port = 11;

    // 1. COTE GAUCHE (zone Raspberry Pi 4 : ports importants)
    // Alimentation USB-C
    translate([-1, 32, z_port]) cube([WALL_T + 2, 16, 11]);
    // 2x Micro-HDMI
    translate([-1, 56, z_port]) cube([WALL_T + 2, 22, 10]);
    // USB 3.0 / USB 2.0 (coté gauche)
    translate([-1, 88, z_port]) cube([WALL_T + 2, 34, 15]);

    // 2. AVANT (y = 0 : acces rapide USB / cable clavier)
    translate([42, -1, z_port]) cube([22, WALL_T + 2, 13]);
    translate([CASE_W - 72, -1, z_port]) cube([22, WALL_T + 2, 13]);

    // 3. COTE DROIT (zone SSD NVMe : passage cable USB 3.0)
    translate([CASE_W - WALL_T - 1, 64, z_port]) cube([WALL_T + 2, 22, 13]);

    // 4. ARRIERE (ports moins prioritaires : Ethernet / audio, sous la charniere)
    translate([36, CASE_D - WALL_T - 1, 6]) cube([24, WALL_T + 2, 13]);
    translate([70, CASE_D - WALL_T - 1, 6]) cube([14, WALL_T + 2, 10]);
}

module keyboard_edge_collar() {
    // Rebord colle et elargi sur tout le pourtour haut (pas de trait flottant)
    inner_w = CASE_W - 2 * KB_RIM_W;
    inner_d = CASE_D - 2 * KB_RIM_W;
    translate([0, 0, BASE_H - KB_RIM_H])
        difference() {
            linear_extrude(height = KB_RIM_H)
                rounded_rect_2d(CASE_W, CASE_D, CORNER_R);
            translate([KB_RIM_W, KB_RIM_W, -0.5])
                linear_extrude(height = KB_RIM_H + 1)
                    rounded_rect_2d(inner_w, inner_d, max(2, CORNER_R - KB_RIM_W));
        }
}

module keyboard_side_ledges() {
    // Bordures elargies et abaissees collees aux parois pour poser le clavier
    // Gauche
    translate([WALL_T - 0.5, WALL_T, KB_LEDGE_Z])
        cube([KB_LEDGE_W, CASE_D - 2 * WALL_T, KB_LEDGE_H]);
    // Droite
    translate([CASE_W - WALL_T - KB_LEDGE_W + 0.5, WALL_T, KB_LEDGE_Z])
        cube([KB_LEDGE_W, CASE_D - 2 * WALL_T, KB_LEDGE_H]);
    // Avant
    translate([WALL_T, WALL_T - 0.5, KB_LEDGE_Z])
        cube([CASE_W - 2 * WALL_T, KB_LEDGE_W, KB_LEDGE_H]);
}

module base_chassis() {
    x_pi  = WALL_T;
    x_bat = x_pi + PI_ZONE_W;
    x_ssd = x_bat + BAT_W;

    difference() {
        union() {
            // Cuve principale creuse
            hollow_shell(CASE_W, CASE_D, BASE_H - KB_RIM_H, WALL_T, FLOOR_T, CORNER_R);
            // Bordure clavier large, basse et solidaire du bord
            keyboard_edge_collar();
            // Appuis lateraux/avant elargis et abaisses
            keyboard_side_ledges();
            // Charniere PETG
            hinge_knuckles(true);
        }

        // Encoches ports logiques (gauche / avant / droite / arriere)
        ports_cutouts();

        // Aerations sous le Raspberry Pi 4
        for (ix = [0 : 3])
            for (iy = [0 : 3])
                translate([24 + ix*9, 48 + iy*9, -1])
                    cylinder(h = FLOOR_T + 2, r = 2.2);
    }

    // --- Cloisons basses de separation (Pi 4 / Batterie / SSD) ---
    inner_d = CASE_D - 2 * WALL_T;
    translate([x_bat, WALL_T, FLOOR_T])
        cube([DIV_T, inner_d, DIV_H]);
    translate([x_ssd, WALL_T, FLOOR_T])
        cube([DIV_T, inner_d, DIV_H]);

    // --- 4 plots de vis Raspberry Pi 4 (entraxe 58 x 49 mm) ---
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
    // Tige PETG longue sur toute la charniere (orientee a plat pour l'impression)
    rotate([0, 90, 0])
        cylinder(h = CASE_W + 14, r = PIN_R);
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
    // Apercu de la tige le long de la charniere
    translate([-7, CASE_D + KNUCKLE_R - 1.5, BASE_H - KNUCKLE_R])
        hinge_pin();
}
