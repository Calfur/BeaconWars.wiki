### Installations-Checkliste
- [ ] Die Server Datei `spigot-X.XX.X.jar` in einem ansonsten leeren Ordner ausführen:  
   `java -jar spigot-X.XX.X.jar nogui`
- [ ] In der damit erstellten eula.txt Datei `eula=false` zu `eula=true` ändern
- [ ] Die `server.properties` Datei anpassen:
  - [ ] Den standard **Gamemode** auf Adventure setzen:  
    `gamemode=survival` -> `gamemode=adventure`
  - [ ] Eine Zeile mit dem gewünschten **Seed** hinzufügen:  
    `level-seed=123`
    Für mehr Informationen zu geeigneten Seeds siehe [Minecraft Welt](./Minecraft-Welt#Seed).
  - [ ] **Spawnprotection** entfernen:  
    `spawn-protection=16` -> `spawn-protection=0`
  - [ ] **Command Blöcke** einschalten:  
    `enable-command-block=false` -> `enable-command-block=true`
- [ ] [Beaconwars](https://github.com/Calfur/BeaconWars/releases/latest) und die anderen empfohlenen Plugins downloaden und im Ordner Plugins abspeichern.  
Das [DeathBan](https://www.spigotmc.org/resources/deathban.64283/) Plugin wird benötigt, [SleepMost](https://www.spigotmc.org/resources/sleep-most-1-8-1-17-the-most-advanced-sleep-plugin-available.60623/) und [VillagerSaver](https://www.spigotmc.org/resources/villager-saver-1-17-1.84738/) werden empfohlen, [ServerRestorer](https://www.spigotmc.org/resources/serverrestorer.48853/) ist optional.  
Die Ordnerstruktur des Servers sollte jetzt ungefähr so aussehen:
```
│   eula.txt
│   server.properties
│   spigot-1.17.1.jar
│  
├───logs  
│       latest.log
│  
└───Plugins  
        BeaconWars-2.0.0.jar
        DeathBan-1.1.1.jar
        ServerRestorer.jar
        sleep-most-4.10.2.jar
        VillagerSaver.jar
```
- [ ] Den Server erneut starten `java -jar spigot-X.XX.X.jar nogui`  
  Im Server Verzeichnis sollten jetzt alle weiteren Serverdateien erstellt worden sein.

- [ ] Die Datei `permissions.yml` öffnen und folgenden Inhalt einfügen:  
  ```yaml
  Default:
    description: Default permissions for everyone
    default: true
    children:
      deathban.command.revive: false
  ```
  Datei speichern und Server neu laden mit dem Command `/reload`.
  
- [ ] Die 3 Teams hinzufügen mit [/team](./Command-Übersicht\#team)  
  Beispiel für die Konsole:

  ```console
  team add 1 BLUE 500 80 400 Bob
  team add 2 RED 200 70 -600 Patrick
  team add 3 DARK_GREEN -450 75 200 Letsjohannes
  ```
  
- [ ] Spieler hinzufügen mit [/player](./Command-Übersicht\#player)  
  Admins und Spectators sollen ebenfalls hinzugefügt werden, ins Team mit der Id -1  
  Beispiel für die Konsole:
  
  ```console
  player add Calfur -1 Robin
  player add Aramur 1 Benjamin
  player add ValeCrafter 1 Valerio
  player add Migibigibu 2 Tobias
  player add Daemler 3 Damian
  ```
  
- [ ] Die [Vorgebauten Dinge](./Minecraft-Welt#Vorgebaute-Dinge) bauen (Spawn, Lobby...)

- [ ] **Backup** vom kompletten Server erstellen und Teststart durchführen

- [ ] Projektstart

  - [ ] Den Befehl [/projectstart](./Command-Übersicht\#projectstart) ausführen, um das Projekt in den **Startmodus** zu versetzen.
    Im Startmodus ist PvP deaktiviert und der Server läuft auf peaceful.
  - [ ] Sobald alle Spieler in die Lobby gejoint sind, erneut den Befehl [/projectstart](./Command-Übersicht\#projectstart) ausführen, um den Countdown zu starten.
    Die Spieler werden nun in den Survival Modus gesetzt und zu ihrem Beacon teleportiert. 
  
- [ ] [Beacon Events](./Beacon-Events) erstellen & Durchführen

- [ ] [Eigene Events](./Eigene-Events) durchführen

- [ ] Falls nach einigen Stunden Spielen die **Serverperformance** nachlässt, empfiehlt es sich den Server neu zu starten.  
  Wichtig: wenn der Server während eines Beacon Events neu gestartet wird, wird der Beacon Event gelöscht.
  
- [ ] Es ist Theoretisch leicht möglich, eine **Webseite** zu programmieren, welche **Statistiken** aus dem Projekt anzeigt. Man könnte zum Beispiel den aktuellen Punktestand der Teams anzeigen, oder eine Liste mit allen Kills mit Informationen wie der Uhrzeit etc. Falls man Angst vor DDoS Attacken hat, könnte man regelmässig eine Kopie der Datenbank (json Files) vom Minecraft Server auf einen zweiten Webserwer schicken.
