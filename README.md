# Modèle SPICE Transistor-Level — Régulateur Linéaire +5 V (type LM7805)
[English version](README.en.md)
Modèle SPICE complet au niveau composants (transistors bipolaires et JFET) d'un régulateur positif **+5,00 V** de type **LM7805**, conçu et validé pour les analyses **DC, thermiques, AC (stabilité de boucle) et transitoires** (démarrage, échelons de charge et limitation de courant).

Contrairement aux macromodèles comportementaux classiques, cette modélisation reproduit fidèlement le comportement réel de la puce silicium : montée de la référence interne à la mise sous tension, saturation de l'étage de puissance en limitation de courant et sensibilité à l'ESR du condensateur de sortie.

---

## Contenu du dépôt

* **`LM7805.LIB`** : Modèle SPICE principal à 3 broches (`1=IN`, `2=GND`, `3=OUT`).
* **`LM7805.TSM`** : Macro TINA 9 prête à l'emploi générée via le *New Macro Wizard* à partir de `LM7805.LIB` (utilisée pour les schémas transitoires et thermiques).
* **`LM7805_power_test.lib`** *(exemple de validation AC)* : Variante à 5 broches exposant l'étage de puissance et le retour de boucle afin de mesurer la marge de phase en boucle fermée par la méthode d'injection de Middlebrook (diagramme de Bode).

---

## Brochage

### Modèle principal (`LM7805.LIB` / `LM7805.TSM`)
```text
          +------------+
  1 (IN) -|            |- 3 (OUT +5.00V)

          |   LM7805   |
          +------------+
                |
             2 (GND)
```
* **`1` (`IN`)** : Entrée d'alimentation non régulée (`+7,5 V` à `+35 V`, nominal `+12 V`)
* **`2` (`GND`)** : Masse de référence (`0 V`)
* **`3` (`OUT`)** : Sortie régulée (`+5,00 V`)

### Variante de validation AC (`LM7805_power_test.lib`)
Ce fichier isole la boucle de régulation (amplificateur d'erreur, étage de gain Miller, étage Darlington et pont diviseur `403 Ω / 400 Ω`) en remplaçant le bandgap interne par une référence externe fixe (`2,4900 V`). Il permet d'ouvrir la boucle de contre-réaction pour mesurer la marge de phase par la **méthode d'injection de Middlebrook** (tension + courant).
* **`1` (`IN`)** : Entrée d'alimentation (`+12 V`)
* **`2` (`GND`)** : Masse de référence (`0 V`)
* **`3` (`OUT`)** : Sortie de puissance (vers charge et condensateur de découplage)
* **`4` (`VREF_IN`)** : Entrée de la tension de référence externe (`2,4900 V`)
* **`5` (`FB_TOP`)** : Point haut du pont diviseur interne (`5,000 V` nominal), utilisé pour l'injection AC dans la boucle

---

## Architecture interne

1. **Référence Bandgap de Brokaw cascodée (2:1)** : Calibrée à `2,4896 V` à `27 °C` (`Eg=1.205`, `Xti=3`) avec miroir PNP 2:1, *Beta-Helper* et capacité de compensation interne (`22 pF`).
2. **Circuit de démarrage (*Start-up*)** : Injection par JFET (`J_STARTUP`) à la mise sous tension, automatiquement coupée dès que la référence dépasse `~1,35 V`.
3. **Amplificateur d'erreur à charge active de Wilson** : Paire différentielle dégénérée (`1,5 kΩ`) avec miroir de courant de Wilson pour un gain élevé et une réjection d'alimentation soignée.
4. **Étage de gain PNP compensé Miller** : Compensation RC série (`1 kΩ` + `47 pF`) et résistance d'amortissement DC (`R_conv = 2 MΩ`) garantissant une convergence numérique rapide.
5. **Étage de puissance Darlington & limitation de courant** : Limitation intégrée autour de **`1,35 A` à `1,45 A`** via résistance de détection `R_lim = 0,48 Ω`.
6. **Pont diviseur interne & impédance de sortie HF** : Courant de repos d'environ `6,2 mA`, résistance série `2 mΩ`, inductance de bonding `50 nH` et diode de protection contre l'inversion `OUT > IN`.
### Résultats visuels de simulation (TINA 9)

**Analyse de stabilité AC (Méthode de Middlebrook) :**
![Diagramme de Bode - Marge de phase LM7805](PHASE%20MARGING.JPG)

**Réponse transitoire aux échelons de charge et limitation de courant :**
![Simulation transitoire LM7805](TRANSIENT.JPG)

---

## Performances vérifiées en simulation

Mesures effectuées sous **TINA 9** à $V_{IN} = 12\text{ V}$ :

| Paramètre | Condition de test | Résultat mesuré |
| :--- | :--- | :--- |
| **Tension de sortie nominale** | $T = 27\text{ °C}$, charge $25\ \Omega$ (`200 mA`) | **`5,00 V`** |
| **Dérive thermique** | $-40\text{ °C}$ à $+60\text{ °C}$ (`200 mA`) | **`4,62 ppm/°C`** (`2,31 mV` crête-à-crête) |
| **Gain en boucle ouverte (DC)** | Charge $25\ \Omega$ à $25\text{ k}\Omega$ | **`~60 dB`** |
| **Bande passante / Marge de phase** | Charge $25\text{ k}\Omega$ (quasi à vide), $C_{out} = 10\ \mu\text{F}$ | **`60 kHz` / `53°`** |
| **Bande passante / Marge de phase** | Charge $25\ \Omega$ (`200 mA`), $C_{out} = 10\ \mu\text{F}$ + ESR $0,3\ \Omega$ | **`272–322 kHz` / `80–81°`** |
| **Temps de récupération transitoire** | Échelons `23,5 mA`, `214 mA`, `1,35 A` ($100\text{ nF} // 10\ \mu\text{F}$ ESR $0,3\ \Omega$) | **`~4,6 µs`** (réponse monotone type Bessel) |
| **Limitation de courant** | Surcharge / court-circuit | **`~1,35 A` – `1,45 A`** |

---

## Utilisation

### Sous TINA 9 / TINA-TI
1. Insérer directement la macro **`LM7805.TSM`** (*Insert > Macro...*) ou importer **`LM7805.LIB`** via *Tools > New Macro Wizard* sur un symbole standard à 3 broches (`1=IN`, `2=GND`, `3=OUT`).
2. Placer un découplage réaliste en sortie (`100 nF` céramique + `10 µF` à `220 µF` chimique avec son **ESR** explicite de `0,1 Ω` à `0,5 Ω`).
3. Pour les simulations de démarrage (`0 V -> 12 V`), sélectionner **Zero initial values** dans *Analysis > Transient*.
4. Pour reproduire la mesure de marge de phase en boucle fermée (méthode de Middlebrook), utiliser la macro à 5 broches issue de **`LM7805_power_test.lib`**.

### Dans une netlist SPICE (LTspice, ngspice, PSpice)
```spice
.INCLUDE LM7805.LIB

VIN  in  0  PULSE(0 12 50u 100u 100u 50m 100m)
CIN  in  0  10u Rser=50m
XU1  in  0  out LM7805
COUT out 0  10u Rser=0.3
CBYP out 0  100n
RL   out 0  25

.TRAN 500n 5m UIC
.END
```

---

## Licence

Distribué sous licence **MIT** — libre d'utilisation, de modification et de partage à des fins éducatives, amateurs ou professionnelles.
