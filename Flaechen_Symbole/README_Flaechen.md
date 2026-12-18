# Flächensymbole für RIWA GIS

Alle SVGs sind **nahtlos kachelbare Mustersteine** (Tiles). Sie enthalten nur die Signatur selbst –
keinen Rahmen. In RIWA GIS als Füllmuster einbinden (Kachel wiederholt sich horizontal + vertikal),
dann funktionieren sie für Polygone jeder Größe. Zusätzlich gibt es RandSignaturen als Linien-Kacheln
für die Polygongrenze (Füllmuster + Rand kombinierbar, z. B. Fläche = Schraffur, Rand = StrichPunkt).

Farbe ist durchgehend Schwarz (#000000) – auf Wunsch erstelle ich Varianten in anderen Farben.

## Schraffuren/
- `Schraffur_0Grad_A8.svg`   = horizontale Linien
- `Schraffur_90Grad_A8.svg`  = vertikale Linien
- `Schraffur_45Links_A8.svg` = Diagonale "/" (von links unten nach rechts oben)
- `Schraffur_45Rechts_A8.svg`= Diagonale "\" (von links oben nach rechts unten)
- `A3 / A5 / A8 / A12 / A16` = Linienabstand in Pixeln (Mitte zu Mitte) bei 1:1-Darstellung
- `Kreuzschraffur_A8/_A16`   = 45° + 135° gekreuzt
- `Gitterschraffur_A8/_A16`  = 0° + 90° gekreuzt

## Muster/
- `Punktraster_A4/_A8/_A12`      = regelmäßiges Punktraster
- `Punkte_Sand_fein/_grob`       = unregelmäßig gestreute Punkte (Sand-Signatur, Geologie-Stil)
- `Kreise_offen_A12/_A20`        = kleine offene Kreise (Kies-Signatur)
- `Kreuze_A12/_A20`              = Plus-Zeichen im Raster
- `Karo_A4/_A8`                  = Schachbrettmuster (einfarbig, Zellgröße 4/8 px)
- `Rauten_A10/_A16`              = gefüllte Rauten
- `Ziegel`                       = Verbund-/Ziegelmuster
- `Wellen/_eng`                  = Wellenlinien
- `Dreiecke`                     = gefüllte Dreiecke
- `Striche_Torf`                 = versetzte horizontale Kurzstriche (Torf-Signatur)
- `Striche_Loess`                = versetzte vertikale Kurzstriche (Löss-Signatur)
- `Schotter`                     = kleine gedrehte Vierecke (Schotter/Steine-Signatur)

## RandSignaturen/
Horizontale Linien-Kacheln für Polygongrenzen (nur horizontal kacheln):
- `Rand_durchgezogen_1px/_2px`
- `Rand_gestrichelt` (Strich 6, Lücke 4)
- `Rand_StrichPunkt` und `Rand_strichpunktlang`
- `Rand_Doppellinie`
- `Rand_wellig`

`Vorschau.png` zeigt alle Muster gekachelt als Flächenstück.
