## ⚡ Débloquer les 8 Go de RAM (Supprimer la limite logicielle de 3 Go)

Par défaut, le firmware UEFI utilisé pour lancer Windows 11 sur un Raspberry Pi 4 limite la mémoire vive détectée à **3 Go** pour assurer une compatibilité maximale avec certains anciens pilotes. Si vous utilisez la version **8 Go de RAM** du Raspberry Pi 4, vous pouvez désactiver cette limite en moins d'une minute afin de profiter de toute la mémoire.

### 🛠️ Tutoriel étape par étape

1. **Redémarrer le PC portable :**
   Allumez (ou redémarrez) le Raspberry Pi 4. Dès que l'écran s'allume (avant que le logo Windows ne tourne), **tapotez plusieurs fois la touche `Échap` (Esc)** sur votre clavier pour entrer dans le menu UEFI.
   * *Vérification :* Un écran bleu/gris de configuration avec un menu texte (contenant *Select Language*, *Device Manager*, etc.) apparaît.

2. **Accéder à la configuration du Raspberry Pi :**
   À l'aide des flèches directionnelles du clavier, naviguez jusqu'à :
   **`Device Manager`** → appuyez sur **`Entrée`**
   → **`Raspberry Pi Configuration`** → appuyez sur **`Entrée`**
   → **`Advanced Configuration`** → appuyez sur **`Entrée`**.
   * *Vérification :* Vous voyez apparaître une liste d'options avancées, dont la ligne `Limit RAM to 3 GB`.

3. **Désactiver la limite de 3 Go :**
   Descendez sur la ligne **`Limit RAM to 3 GB`**, appuyez sur **`Entrée`**, sélectionnez **`Disabled`** (Désactivé) puis appuyez de nouveau sur **`Entrée`**.
   * *Vérification :* En face de `Limit RAM to 3 GB`, la valeur affichée est maintenant bien **`Disabled`**.

4. **Sauvegarder et quitter :**
   * Appuyez sur la touche **`F10`** (sur un clavier compact 65 %, utilisez **`Fn + 0`** ou la combinaison correspondant à `F10` sur votre clavier).
   * Tapez **`Y`** (*Yes*) pour confirmer l'enregistrement des modifications.
   * Appuyez sur **`Échap`** plusieurs fois pour revenir au menu principal, puis sélectionnez **`Reset`** (ou **`Continue`**) et appuyez sur **`Entrée`**.
   * *Vérification :* Le Raspberry Pi 4 redémarre et lance Windows 11 normalement.

### ✅ Vérifier que les 8 Go de RAM sont bien actifs sous Windows 11

Une fois sur le bureau Windows :
1. Faites un clic droit sur la barre des tâches et ouvrez le **Gestionnaire des tâches** (ou appuyez sur `Ctrl + Maj + Échap`).
2. Allez dans l'onglet **Performances**, puis cliquez sur **Mémoire**.
3. *Vérification :* En haut à droite du graphique, la mémoire totale affichée doit maintenant être d'environ **8,0 Go** (et non plus 3,0 Go).

> 💡 **Astuce en cas de problème :** Si Windows 11 plante au démarrage après cette modification (écran bleu / BSOD), redémarrez, appuyez sur `Échap` et remettez simplement `Limit RAM to 3 GB` sur **`Enabled`**. Assurez-vous ensuite d'avoir bien mis à jour le firmware UEFI et les pilotes via WoR avant de réessayer.
