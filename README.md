# Zeugenbild

Überprüfbare Beweisfotos für Journalismus und Menschenrechtsdokumentation.

## Worum es geht

Redaktionen erhalten Fotos von Korrespondent*innen und Hinweisgebenden und müssen entscheiden, ob sie echt sind. Metadaten gehen beim Versand über Messenger und Plattformen oft verloren, und die Menschen, die fotografieren, dürfen weder Standort noch Identität preisgeben.

Zeugenbild soll einen Nachweis liefern, den Redaktionen selbst und offline prüfen können:

- das Foto ist unverändert,
- es stammt von einem bekannten Schlüssel,
- es entstand in einem engen Zeitfenster.

Ebenso klar sagt der Prüfer, was er **nicht** beweist: die Wahrheit der Szene.

## Geplante Bausteine

- **Kernbibliothek** in Rust mit Referenzimplementierung in Python: Signatur (Ed25519), Prüflogik und ein reversibles Wasserzeichen in den Pixeln, das verlorene Metadaten übersteht und das Original bitgenau wiederherstellt.
- **Android-Kameramodul** (Kotlin, Camera2): Signatur beim Auslösen mit einem Schlüssel im Android Keystore samt Key Attestation.
- **Passive Bildschirmerkennung**: erkennt ohne Blitz und ohne Zutun der Fotografierenden, ob ein Bildschirm statt einer Szene fotografiert wurde.
- **Zeitfenster**: nicht früher als eine öffentliche drand-Runde, nicht später als ein Stempel im öffentlichen [Sigelith](https://sigelith.org)-Log. An das Log geht nur ein gesalzener Hash.
- **Offline-Prüfer** als Kommandozeilenwerkzeug und als statische Webseite (WebAssembly) ohne Server. Statt einer Echtheitszahl zeigt er eine Liste von Bedingungen: erfüllt, nicht erfüllt oder auf diesem Gerät nicht verfügbar.

## Grundsätze

- Keine Konten, keine Cloud, kein Standort.
- Eingefrorene Formate für jede Version, Testvektoren ab dem ersten Tag.
- Der Prüfer sagt nur, was geprüft wurde.
- Messungen nach einem offenen Versuchskatalog auf Telefonen verschiedener Hersteller; auch negative Ergebnisse werden veröffentlicht.

## Vorarbeiten

Zeugenbild wird von öffentlichen Bausteinen unterstützt werden, die ich 2026 entwickelt habe:

- [Sigelith](https://sigelith.org): öffentliches Beweislog, das nur 32-Byte-Hashes annimmt. Zeugenbild nutzt es für die obere Grenze des Zeitfensters.
  - [sigelith-log](https://github.com/DeiFlagellum/sigelith-log): unveränderliche wöchentliche Kopien der signierten Checkpoints (CC0).
  - [sigelith-cosigner](https://github.com/DeiFlagellum/sigelith-cosigner): unabhängiger Mitsignierer, liest das Log jede Minute, prüft es gegen die eigene Uhr und signiert mit (Go, nur Standardbibliothek).
  - [sigelith-hourglass](https://github.com/DeiFlagellum/sigelith-hourglass): öffentliche Uhr aus sequentieller Arbeit nach Cohen und Pietrzak (Rust ohne Abhängigkeiten, Prüfer in Python).
  - [beat-key](https://github.com/DeiFlagellum/beat-key): Schlüsselserver für zeitversiegelte Umschläge, gibt einen BLS-Anteil erst frei, wenn sein Zeitpunkt erreicht ist.
  - [sigelith-desktop](https://github.com/DeiFlagellum/sigelith-desktop): Windows-Client, stempelt Dateien und prüft offline.
  - [sigelith-backup](https://github.com/DeiFlagellum/sigelith-backup): Sicherungen mit Zeitnachweisen je Datei (GPL-3.0-or-later).
- [Messungen zur aktiven Bildschirmerkennung](docs/vorarbeiten/messung-2026-11.md) (November 2026): ein früherer Web-Prototyp schaltet beim Aufnehmen die Taschenlampe im Rhythmus einer drand-Runde. Gemessen auf iPhone und Android, mit negativen Ergebnissen. Sie zeigen, warum Zeugenbild eine passive Erkennung braucht.

## Verwandte Projekte

- [ProofMode](https://proofmode.org): signierte Beweispakete mit Sensordaten.
- [C2PA](https://c2pa.org): Herkunftsangaben als signierte Metadaten in der Datei.
- [eyeWitness to Atrocities](https://www.eyewitness.global): Aufnahme-App mit Beweiskette über ein eigenes Archiv.
- [Truepic](https://truepic.com): kommerzielle Plattform für Herkunftsnachweise auf Basis von C2PA.
- [SecureDrop](https://securedrop.org): sichere Übergabe von Dokumenten an Redaktionen.

Zeugenbild ergänzt diese Werkzeuge dort, wo der Nachweis ohne Metadaten, ohne Dienst eines Anbieters und ohne Mitwirkung der Fotografierenden auskommen muss. Offene Formate sollen es ihnen erlauben, die Bausteine zu übernehmen.

## Grundlagen

- [drand](https://drand.love): öffentliche, überprüfbare Zufallsrunden, hier als untere Grenze des Zeitfensters.
- [Android Key Attestation](https://developer.android.com/privacy-and-security/security-key-attestation): Nachweis, dass ein Schlüssel in geschützter Hardware erzeugt wurde.
- Reversible Wasserzeichen durch Prädiktionsfehler-Expansion, z. B. D. M. Thodi, J. J. Rodríguez: [*Expansion Embedding Techniques for Reversible Watermarking*](https://doi.org/10.1109/TIP.2006.891046), IEEE Transactions on Image Processing 16(3), 2007.

## Stand

Planung. Der Code entsteht hier öffentlich.

## Lizenz

[Apache-2.0](LICENSE)
