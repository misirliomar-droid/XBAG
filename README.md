# XBAG Minecraft Risiko (Fabric, Minecraft 1.21.11)

**Stand: Quellcode. Noch nicht kompiliert und nicht getestet.**

## JAR bauen
Ohne Installation: neues GitHub-Repository anlegen, den Inhalt dieses Ordners hochladen
(inklusive `.github`), Tab *Actions* > *Mod bauen* abwarten, Artefakt `xbag-risiko-jar` laden.
Lokal: JDK 21 und Gradle 9.2.1 installieren, `gradle build`; Ergebnis in `build/libs/`
(die Datei ohne `-sources`).

## Installation
Server und jeder Spieler: Fabric Loader 0.18.4+, Fabric API 0.141.1+1.21.11, diese JAR in `mods/`.
Ohne Client-Mod fehlen HUD und Logos. PvP muss in den Server-/Gamerule-Einstellungen erlaubt sein.

Erste Einrichtung (als OP): Spieler einmal joinen lassen, `/kingdom set <spieler> <königreich>`,
`/rang set <spieler> <rang>`, je Königreich `/warp set <königreich>`.

## Befehle (OP = Gamemaster-Rechte)
| Befehl | Wer |
|---|---|
| `/herz info <spieler>` | alle |
| `/herz give|set <spieler> <0-3>`, `/herz reset <spieler>`, `/herz remove <spieler> combat|alles|könig` | OP |
| `/rang info <spieler>` / `/rang set|reset ...` | alle / OP |
| `/kingdom list`, `/kingdom info <k>` / `set`, `spawn` | alle / OP |
| `/warp <k>` (eigenes Königreich, OP überall) / `/warp set <k>` | alle / OP |
| `/koenig info` / `/koenig auslosen|freigeben <k>` | alle / OP |
| `/combat info|stats|top` / `friendlyfire on|off`, `time <s>`, `reload` | alle / OP |
| `/phase info` / `/phase set farm|pvp`, `/pvp`, `/farmphase` | alle / OP |
| `/risiko info` / `/risiko reload|admin` | alle / OP |

## Herzsystem
- König: Combat (PvP), Alles (jeder Tod), Königsauslosung (nur erneute Auslosung).
  Alle drei weg: dauerhaft gesperrt (Kick bei jedem Join). `/herz reset` hebt das auf.
- General: Combat und Alles. Beide weg: Zuschauermodus.
- Ritter: ein PvP-Leben, Umwelttode zählen nicht. Neue Spieler sind Ritter.
- Standard: ein PvP-Tod nimmt Combat- und Alles-Herz. Ein General ist damit nach
  **einem** PvP-Tod raus. Ändern: `pvpDeathRemovesBothHearts: false`.

## Combat
Ein Treffer markiert beide Spieler (30 s, bei jedem Treffer neu). Logout im Kampf zählt als
PvP-Tod: Inventar fällt, Herzen und Statistik werden verbucht, nächster Join am Königreich-Spawn.
Das gilt auch bei Verbindungsabbruch. Serverstopp zählt nicht.

## Dateien
- `config/xbagrisiko.json`: Combat-Zeit, Friendly Fire, Regeloptionen, Farben.
- `<welt>/xbagrisiko.json` (+ `.bak`): Spielstand.
- Logos: `assets/xbagrisiko/textures/font/*.png` (weiß, 8x8), per Resourcepack ersetzbar.

## Bekannte Abweichungen
Nametag einzeilig (`Logo Rang Name [Königreich]`). Auslosung zieht nur unter Spielern, die online sind.
Der bisherige König wird dabei Ritter.

## Testplan
1. Je Rang: Lavatod und PvP-Tod, danach `/herz info`.
2. Logout im Kampf, neu joinen: genau ein Abzug.
3. Zweimal denselben König ziehen (nur er online, `/koenig freigeben`): König-Herz weg.
4. Server neu starten: Ränge, Herzen, Spawns, Phase noch da.
