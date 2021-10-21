# Installations-Checkliste
- [ ] Die Server Datei `spigot-X.XX.X.jar` ausführen `java -jar spigot-X.XX.X.jar nogui`
- [ ] In der eula.txt Datei `eula=false` zu `eula=true` ändern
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

![diamond](diamond.png)