# Vorarbeit: aktive Bildschirmerkennung mit Taschenlampe (Messungen 1. bis 3. November 2026)

Diese Messungen stammen aus einem früheren Web-Prototyp (PWA im Browser, ohne App-Store), nicht aus Zeugenbild. Sie sind hier veröffentlicht, weil sie zeigen, was eine aktive Prüfung im Browser leistet und wo sie scheitert. Rohdaten (Videos, Sensordaten) werden nicht veröffentlicht, weil sie private Räume zeigen und das Gerät erkennbar machen können.

## Verfahren

Bei der Aufnahme entsteht ein Video von etwa 2 bis 3 Sekunden. Zuerst 0,5 s ohne Licht, dann schaltet die Taschenlampe in 8 Abschnitten nach einem Bitmuster, das aus der Signatur einer öffentlichen drand-Runde abgeleitet ist (SHA-256). Ein vorher aufgezeichnetes Video passt deshalb nicht zum Muster. Ein Abschnitt dauert auf dem iPhone 160 ms, auf Android 260 ms, weil die Lampe dort langsamer reagiert. Die Analyse vergleicht Bildpaare direkt vor und direkt nach jedem Umschalten, bei gleicher Belichtung.

Die Idee: Eine echte Szene aus der Nähe wirft das Licht der Lampe zurück, nähere Gegenstände stärker als fernere, und an Kanten ändert sich die Antwort sprunghaft. Ein Bildschirm leuchtet selbst und reagiert kaum; ein Ausdruck reagiert stark, aber gleichmäßig wie eine Fläche.

Ergebnis: „räumliche Szene“ oder „nicht prüfbar“ mit Grund (zu weit oder zu hell, übersteuert, Rhythmus nicht erkannt, zu flach, eingefrorenes Bild). Die Ergebnisse „Bildschirm erkannt“ und „flache Vorlage“ gibt diese Version nie aus: Dafür gab es zu wenige Versuche, und eine echte Szene darf nie als Fälschung gelten.

## Geräte

- iPhone 14 Pro Max, iOS 26.6, Safari
- Motorola razr 50 ultra, Android 16, Chrome 156 (zum Vergleich Firefox 158)

Ein Tester, eine Wohnung, Tageslicht, Lampenlicht und Dämmerung.

## Was der Browser kann

| | iPhone, Safari | razr, Chrome |
|---|---|---|
| Taschenlampe im Bild sichtbar nach | 41-81 ms | 0,3-0,9 s (bei Dämmerung am längsten) |
| Bilder pro Sekunde im 4K-Video | 30 | etwa 20, bei schwachem Licht etwa 10 |
| Rückkameras im Browser | 6 (auch virtuelle) | 1 (logische Kamera) |
| Manueller Fokus | nein | ja (0,1-8 m) |
| Belichtungssperre | nein | angeboten, liefert ein fast schwarzes Bild |
| Bewegungssensoren | 60 pro Sekunde | 53-60 pro Sekunde, beim teuren Lesen von 4K-Bildern nur etwa 5 |
| Bild lesen in 4K (`drawImage`) | 23-25 ms | 225 ms; verkleinert über `createImageBitmap` 17 ms |
| Foto während des Videos (`takePhoto`) | 0,3-1,6 s, schwarze Bilder, Vorschau friert ein | 1,4-2,1 s |

Firefox auf Android bietet weder Taschenlampe noch `ImageCapture`. Folgen: Fotos werden aus Bildern des Videos genommen, Bilder werden verkleinert über `createImageBitmap` gelesen, die Abschnittslänge hängt vom Telefon ab, und während der Aufnahme gibt es keine Browserfenster (`prompt`, `alert`), weil sie Bild und Sensoren anhalten.

## Merkmale und Schwellen (Analyse, Version 4)

Für jedes Bildpaar wird in linearem Licht auf Blöcken von 8 × 8 Pixeln der relative Zuwachs R = (an - aus) / aus berechnet. Es zählen nur Pixel, die mit Lampe nicht übersteuert (< 245) und ohne Lampe nicht schwarz (≥ 4) sind, und Blöcke mit mindestens 16 solchen Pixeln. Über die Übergänge wird der Median genommen.

„räumliche Szene“ verlangt alle folgenden Bedingungen:

| Merkmal | Bedeutung | Schwelle |
|---|---|---|
| Rhythmus | jeder Lampenwechsel 15-1100 ms nach dem Aufruf sichtbar (Änderung ≥ 10 %), Zuordnung der Bilder per dynamischer Programmierung, Streuung der Verzögerungen ≤ 800 ms | erfüllt |
| Pegel | Median von R | ≥ 1 |
| Übersteuerung | Anteil übersteuerter Pixel | ≤ 0,5 |
| Struktur | MAD des Rests von log(1 + R) nach einer glatten Fläche 2. Grades | ≥ 0,31 |
| radialer Rest | dasselbe nach einem Modell a + b·d + c·d² um den hellsten Block (erkennt den Reflex auf Glas oder glänzendem Papier) | ≥ 0,35 |
| Zuwachsmuster | Korrelation der Reste von log(an - aus) und log(aus); in Szene und Ausdruck wiederholt der Zuwachs das Bild, auf einem Bildschirm nicht | ≥ 0,05 |
| unerklärte Struktur | MAD des Rests nach glatter Fläche und Abhängigkeit von der Helligkeit ohne Lampe (bis 2. Potenz); Tiefe ändert R an Kanten, was Helligkeit nicht erklärt | ≥ 0,2 |

Die Schwellen wurden auf denselben Aufnahmen gewählt, an denen sie gemessen wurden. Sie sind ein Anhaltspunkt, keine Validierung.

## Ergebnisse (Version 4, alle Aufnahmen)

| | iPhone | razr |
|---|---|---|
| Bildschirme und Ausdrucke mit „räumliche Szene“ | 0 | 0 |
| (zusammen 14 Versuche, auch ein kleiner Abzug in echter Umgebung) | | |
| echte Szenen aus der Nähe in Innenräumen mit „räumliche Szene“ | 5 von 5 | 6 von 9 in der App (mit früheren Versuchen 10 von 13) |
| Szenen aus mehreren Metern, Blick aus dem Fenster, Bildschirm aus der Ferne | „nicht prüfbar“ | „nicht prüfbar“ |

Ziel war: mindestens 9 von 10 echten Szenen aus der Nähe als „räumliche Szene“, kein Fälschungsversuch mit diesem Ergebnis. Auf dem iPhone erreicht, auf dem razr nicht.

## Negative Ergebnisse

- Eine frühe Fassung gab einem Monitor „räumliche Szene“.
- Version 1 verglich zusätzlich die Steigung von log R gegen die Helligkeit. Bei Tageslicht von der Seite wies das echte Szenen ab (+0,05 und -0,8); entfernt in Version 2.
- Version 2 gab einem großen Ausdruck an der Wand auf dem iPhone zweimal „räumliche Szene“: Die Tonkurve der Kamera lässt dunkle Stellen des Drucks relativ stärker aufhellen, das sieht wie Tiefe aus. Behoben in Version 3 durch die unerklärte Struktur.
- Die Abstände zu den Schwellen sind klein: Ausdruck an der Wand mit Struktur 0,27 bei Schwelle 0,31, echter Tisch mit Laptop 0,316.
- In der Dämmerung fällt der razr auf etwa 10 Bilder pro Sekunde, die Lampe erscheint erst nach 0,55-0,9 s. Version 3 erkannte den Rhythmus in 0 von 6 Aufnahmen, Version 4 in 5 von 6.
- Eine Jalousie gegen Tageslicht ergab „zu flach“: Ein helles Fenster leuchtet selbst wie ein Bildschirm.
- Eine zusätzliche Bewegung nach einem Pfeil auf dem Bildschirm erkannte die Richtung sicher, lieferte aber keine Tiefe, weil das Telefon um 10-40° gedreht statt verschoben wurde. Verworfen.
- Eine Prüfseite, die das Video in Echtzeit abspielte, las auf einem langsamen Rechner nur 24-26 von 70-82 Bildern. Jetzt hält sie bei jedem Bild an.

Grenzen der Messung: zwei Telefone, ein Tester, eine Wohnung, Schwellen auf denselben Daten gewählt.

## Was daraus für Zeugenbild folgt

Die aktive Prüfung trägt nur aus der Nähe, braucht sichtbares Licht und hängt stark vom Telefon und vom Umgebungslicht ab. Für Menschen, die unter Gefahr fotografieren, ist eine Lampe oft ausgeschlossen. Zeugenbild untersucht deshalb passive Merkmale ohne Licht und ohne Zutun: Parallaxe aus dem Zittern der Hand, Tiefe, wo das Gerät sie liefert, Moiré, Subpixelraster und Flimmerstreifen sowie den Abgleich von Bildbewegung und Gyroskop. Die Messungen folgen einem offenen Versuchskatalog; negative Ergebnisse werden wie hier veröffentlicht.
