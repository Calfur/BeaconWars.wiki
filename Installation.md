# Installations-Checkliste
- [ ] Die Server Datei `spigot-X.XX.X.jar` ausführen `java -jar spigot-X.XX.X.jar nogui`
- [ ] In der eula.txt Datei `eula=false` zu `eula=true` ändern
- [ ] Die `server.properties` Datei anpassen:
  - Den standard Gamemode auf Adventure setzen:
    `gamemode=survival` -> `gamemode=adventure`
  - Eine Zeile mit dem gewünschten Seed hinzufügen:
    `level-seed=123`
    Für mehr Informationen zu geeigneten Seeds siehe [Minecraft Welt](./MinecraftWelt.md).
  - Spawnprotection entfernen:
    `spawn-protection=16` -> `spawn-protection=0`
  - Command Blöcke einschalten:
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
  
- [ ] ...