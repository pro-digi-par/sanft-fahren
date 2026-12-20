# Sanft fahren

Web-App-Prototyp: misst mit dem Beschleunigungssensor des iPhones, wie ruhig ein Auto gefahren wird.

**Kennzahlen pro Fahrt**

- **Unruhe**: Standardabweichung der Längsbeschleunigung (mg), Maß für Abstand und Vorausschau
- **Schaukeln**: langsame Bewegung vor/zurück und seitlich, 0,1–0,5 Hz (mg), relevant für Übelkeit
- **Wechsel/km**: Wechsel zwischen Gas und Bremse
- **Rucke/10 km**: kurze Stöße, typisch für hartes Schalten
- **Bremsungen, Gas, Kurven** über einstellbaren Schwellen
- **Rollanteil**: Anteil der Fahrzeit ohne nennenswerte Längsbeschleunigung

Fahrten bleiben im Browser des jeweiligen iPhones (localStorage). Mit Export/Import (JSON) lassen sie sich zwischen Geräten zusammenführen.

## Installation auf dem iPhone

1. Die GitHub-Pages-Adresse in **Safari** öffnen.
2. Teilen › **Zum Home-Bildschirm**.
3. Beim ersten Start Bewegungssensoren und Standort erlauben.

## Hinweise

- iPhone fest in einer Halterung, Display zum Fahrer (hoch- oder querkant).
- Die App misst nur, solange sie im Vordergrund ist und der Bildschirm an bleibt (Wake Lock).
- Die Fahrtrichtung (was Gas und was Bremse ist) wird bei der ersten Fahrt per GPS gelernt.
