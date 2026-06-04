# Imperium Mediævi – 4X Strategiespiel

Mittelalterliches rundenbasiertes 4X-Strategiespiel als digitaler Prototyp für eine spätere Brettspiel-Simulation.

## Starten

Einfach `index.html` im Browser öffnen – kein Server, keine Abhängigkeiten nötig.

## Spielregeln (Prototyp Phase 1)

- **2–6 Spieler** im Hotseat-Modus (alle am gleichen Gerät)
- Jeder Spieler startet mit einem **Ritter (♞)** auf seinem Heimatkönigreich
- **Pro Runde**: eine Figur einen Schritt auf ein Nachbarfeld bewegen
- Bewegbare Felder werden **grün hervorgehoben**
- Klick auf eigene Figur → auswählen; Klick auf grünes Feld → bewegen
- **„Zug beenden"** übergibt an den nächsten Spieler

## Karte

| Symbol | Bedeutung |
|--------|-----------|
| ♛ (Gold) | Zentrales Kaiserreich – das mächtigste Feld |
| Farbiger Rand | Heimatkönigreich des jeweiligen Spielers |
| ▲ | Gebirge – kann betreten werden |
| Blaues Feld | Neutrale Provinz |

## Technologie

- Reines HTML5 / CSS3 / Vanilla JavaScript
- Keine Build-Tools, keine Abhängigkeiten
- SVG-Rendering mit axialem Hex-Koordinatensystem (q, r)
