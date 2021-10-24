## /beaconEvent
Zum hinzufügen oder löschen von [Beacon Events](./Beacon-Events)

```console
/beaconevent add [StartDatumZeit]
```

**[StartDatumZeit]** Die Start Zeit des Beacon Events im Format `yyyy-MM-dd_HH:mm`.  

Fügt einen neuen Beacon Event hinzu. Der Beacon Event welcher als nächstes startet wird im Scoreboard angezeigt.

```console
/beaconevent add [StartDatumZeit] [EventDauer] [RaubzugDauer]
```
**[EventDauer]** Die Dauer des Beacon Events in Minuten. Standard ist 90.  
**[RaubzugDauer]** Die Zeit in Minuten welche man hat, um den Beacon nach dem abbauen zurück in die eigene Base zu bringen. Standard ist 12.  

Fügt einen neuen Beacon Event mit angepassten Zeiten hinzu.

```console
/beaconevent delete
```
Löscht den Beacon Event, welcher als nächstes startet.  


## /buildmode
Aktiviert oder Deaktiviert den Baumodus
```console
/buildmode
```
Mit diesem Command wird der Baumodus aktiviert. Dazu müssen folgende Bedingungen erfüllt sein:

- Kein Baumodus Cooldown
- In der Nähe des eigenen Beacons
- Keiner aus dem eigenen Team hat in der letzten Zeit gekämpft
- Kein Beacon Event aktiv

Die Bedingungen können durch [Konfigurationen](Konfigurationen) angepasst werden.  

Wenn der Baumodus bereits aktiv ist, wird er mit dem selben Command wieder deaktiviert. Nun startet ein Cooldown, bis der Spieler wieder in den Baumodus wechseln kann.

## /collect
Gibt dem Spieler die gewünschte Anzahl Diamanten aus seinem Belohnungsguthaben
```console
/collect diamond [Anzahl]
```
**[Anzahl]** Wie viele Diamanten der Spieler einsammeln möchte.  

Durch das töten von gegnerischen Spielern bekommt man Diamanten gutgeschrieben. Den aktuellen Kontostand kann man sich ansehen, in dem man Tab drückt.  Der Command kann nur ausgeführt werden, wenn ein Inventarslot frei ist.

## /compass
Erhalte einen Kompass welcher auf das ausgewählten Ziel zeigt

```console
/compass Spawn
```
Gibt dem Spieler einen Kompass, welcher zum stündlichen Diamantdrop zeigt. 
```console
/compass Base [TeamNummer]
```
**[TeamNummer]** Die Id des Teams, zu welcher Base der Spieler einen Kompass erhalten möchte.  

Gibt dem Spieler einen Kompass, welcher zum Ort wo der Beacon steht zeigt, falls er nicht abgebaut wurde. 

```console
/compass Beacon [TeamNummer]
```
**[TeamNummer]** Die Id des Teams, zu welchem Beacon der Spieler einen Kompass erhalten möchte.  

Gibt dem Spieler einen Kompass, welcher zum Beacon zeigt. Wenn der Beacon abgebaut wurde, zeigt der Kompass zur Person mit dem Beacon im Inventar. Dieser Kompass kann mit Rechtsklick aktualisiert werden. 

## /nameNametag
Benennt nametags welche in der Main-Hand gehalten werden

```console
/namenametag [Name...
```
**[Name...** Der Name welchen das Nametag erhalten soll. Mehrere Wörter sind möglich.  

Weil Ambosse deaktiviert sind, gibt es keine andere Möglichkeit Nametags umzubenennen. 

## /player
Interagiert mit der Spielerdatenbank

```console
/player list
```
Listet alle Spieler auf, mit Kills, Toden und Kopfgeld.
```console
/player info [SpielerName]
```
**[SpielerName]** Minecraft Name des Spielers.  

Gibt folgende Informationen:

- Team Nummer
- Real Name
- Diamant Guthaben
- K/D (Tode nur durch Gegner)
- Anzahl Tode insgesammt
- Spielzeit
- Kopfgeld

```console
/player add [SpielerName] [TeamNummer] [RealName]
```
**[TeamNummer]**  Die Nummer des Teams vom Spieler  
**[RealName]**  Der Name des Spielers, mit welchem der Spieler ausserhalb von Minecraft identifiziert wird  

Fügt einen Spieler hinzu. Das Team des Spielers muss zuerst hinzugefügt werden. 

```console
/player edit [SpielerName] [TeamNummer] [RealName]
```
Editiert den bestehenden Spieler mit dem **[SpielerName]**. Der **[SpielerName]** kann mit dem Command nicht editiert werden. Falls dies nötig ist, weil der Spieler seinen Namen gewechselt hat, muss der Server gestoppt werden und der Spieler Name in der Datei manuell angepasst werden. 
```console
/player delete [SpielerName]
```
Löscht den Spieler, dies kann nicht rückgängig gemacht werden.
## /playerkill
Interagiert mit der Killdatenbank
```console
/playerkill list
```
Listet die neusten Kills auf, mit Id, Killer und Opfer
```console
/playerkill list [Seite]
```
**[Seite]** Seitenzahl um ältere Kills anzuzeigen.   

Listet 10 Kills auf, welche sich auf der angegebenen Seite befinden.

```console
/playerkill info [Id]
```
**[Id]** Nummer des Kills.  

Gibt folgende Informationen:

- Killer Name
- Opfer Name
- Datum & Zeit

```console
/playerkill add [KillerName] [OpferName] [Grund...
```
**[KillerName]**  Der Spieler Name vom Killer  
**[OpferName]**  Der Spieler Name vom Opfer  
**[Grund...**  Der Grund, warum der Kill manuell hinzugefügt wird. Mehrere Wörter sind möglich.  

Fügt einen Kill manuell hinzu. Das Kopfgeld aktuelle Kopfgeld wird ausgezahlt. Wird benutzt, wenn Kills vom Plugin nicht registriert wurden, zB. aufgrund einer Falle oder TNT.

```console
/playerkill delete [Id]
```
Löscht den Kill, dies kann nicht rückgängig gemacht werden.  
Das löschen des Kills hat keinen Einfluss auf die ausgezahlte Belohnung. Um diese Rückgängig zu machen, muss der Command [/transaction reverse](#transaction) benutzt werden.

## /projectStart
Aktiviert oder Deaktiviert den Projektstart Zustand

```console
/projectStart
```
Beim ersten mal benutzen wird der Server in den Startzustand versetzt. In diesem Zustand sind folgende Einstellungen aktiv:

- Difficulty Peaceful
- Immer Tag
- Kein Mobspawning
- Kein Wetter
- Kein PvP
- Kein Stündlicher Diamantdrop

Beim zweiten mal benutzen startet ein 10s Countdown im Chat. Nach den 10s wird das Projekt gestartet:

- Alle Spieler werden zu ihrem Beacon Teleportiert
- Alle Spieler werden in den Survival Modus gesetzt
- Spawnpoint wird zum Beacon gesetzt 
- Difficulty Normal
- Time set 0, Tag startet
- Wetter wird aktiviert
- Mobs spawnen
- PvP wird aktiviert
- Stündlicher Diamantdrop wird aktiviert

Wenn der Command während dem Countdown erneut ausgeführt wird, wird der Countdown abgebrochen und der Server bleibt im Startzustand.

Wenn der Server im Startzustand neu gestartet oder mit `/reload` neu geladen wird, bleiben die veränderten gamerules bestehen, das Plugin befindet sich aber nicht mehr im Startmodus. Darum muss der Command erneut ausgeführt werden.   

## /reloadConfig
Ladet die Konfigurationen neu basierend auf dem config.yml file
```console
/reloadconfig
```
Die BeaconWars [Konfigurationen](./Konfigurationen) werden neu geladen. Mit diesem Befehl kann das Neustarten oder Reloaden des Kompletten Servers umgangen werden, ein aktiver Beacon Event wird nicht gelöscht.
## /startProjectForPlayers
Teleportiert Spieler zu ihrem Teambeacon und setzt sie in den Startzustand (Effekte, Hunger, Spawnpoint). Der Command wird benötigt für Spieler welche den Projektstart verpasst haben oder keinen Spawnpoint mehr haben. 
```console
/startprojectforplayers
```
Dieser Befehl kann nur von Command Blöcken ausgeführt werden. Er teleportiert alle Spieler welche sich maximal 5 Blöcke um den Command Block herum befinden zu ihrer Base und setzt sie in den Startzustand.
```console
/startprojectforplayers [SpielerName]
```
**[SpielerName]** Name des Spielers welcher teleportiert werden soll.  

Dieser Befehl kann nicht von Command Blöcken ausgeführt werden. Er wird benutzt um für den ausgewählten Spieler das Projekt manuell zu starten.

## /team
Interagiert mit der Teamdatenbank
```console
/team list
```
Listet alle Teams auf, mit Beacon Koordinaten und Punkten
```console
/team info [TeamNummer]
```
**[TeamNummer]** Id des Teams.  

Gibt folgende Informationen:

- Teamleader
- Farbe
- Punkte
- Beacon Koordinaten

```console
/team add [TeamNummer] [Farbe] [Beacon_x] [Beacon_y] [Beacon_z] [TeamLeader]
```
**[Farbe]** Die Teamfarbe, ein Wert aus dieser Liste: `AQUA, BLUE, DARK_AQUA, DARK_BLUE, DARK_GREEN, DARK_PURPLE, DARK_RED, GREEN, LIGHT_PURPLE, RED, WHITE, YELLOW `.  
**[Beacon_x]** Die X-Koordinate vom Beacon.  
**[Beacon_y]** Die Y-Koordinate vom Beacon.  
**[Beacon_z]** Die Z-Koordinate vom Beacon.  
**[TeamLeader]** Der Team Leader welcher zuständig ist für das Team. Auf diesen Namen werden Teampunkte abgezogen wenn der Beacon geklaut wurde. Ansonsten hat der Team Leader keine funktion im Plugin.  

Fügt ein neues Team hinzu. Bei den Beacon Koordinaten wird automatisch ein Beacon mit 9 Netheriteblöcken platziert. Die Welt in welcher der Beacon platziert wird kann mit einer [Konfiguration](./Konfigurationen) geändert werden. 

```console
/team edit [TeamNummer] [Farbe] [Beacon_x] [Beacon_y] [Beacon_z] [TeamLeader]
```
Editiert das bestehende Team mit der **[TeamNummer]**. Die **[TeamNummer]** kann mit dem Command nicht editiert werden.   
Wenn sich die Beacon Koordinaten geändert haben, wird der Beacon durch Luft ersetzt und am neuen Ort platziert. 

```console
/team delete [TeamNumme]
```
Löscht das Team, dies kann nicht rückgängig gemacht werden.  

## /totemCooldown
Gibt die verbleibende cooldown Zeit zurück
```console
/totemCooldown
```
Zeigt die verbleibende Zeit vom eigenen Totem-Cooldown an.
```console
/totemCooldown [PlayerName]
```
**[PlayerName]** Der Name von einem Spieler.

Zeigt die verbleibende Zeit vom Totem-Cooldown an.

## /transaction
Interagiert mit der Transaktionsdatenbank
```console
/transaction list
```
Listet die neusten Transaktionen auf, mit Id, Zeit, Spieler, Diamanten und Punkten
```console
/transaction list [Seite]
```
**[Seite]** Seitenzahl um ältere Transaktionen anzuzeigen.   

Listet 10 Transaktionen auf, welche sich auf der angegebenen Seite befinden.

```console
/playerkill info [Id]
```

**[Id]** Nummer der Transaktion.  

Gibt folgende Informationen:

- Datum & Zeit
- Spieler
- Team
- Anzahl ausgezahlte/abgezogene Diamanten
- Anzahl ausgezahlte/abgezogene Punkte
- Grund

```console
/transaction add diamonds [Anzahl] [SpielerName] [Grund...
```
**[Anzahl]** Die Anzahl Diamanten welche transferiert werden. Kann auch negativ sein.  
**[SpielerName]** Der Name des Empfängers  
**[Grund...** Der Grund, warum die Transaktion manuell hinzugefügt wird. Mehrere Wörter sind möglich.  

Führt eine neue Transaktion aus. Die Diamanten werden zum Guthaben vom ausgewählten Spieler dazu oder abgerechnet. Das Guthaben des Spielers kann so auch ins negative fallen.

```console
/transaction add points [Anzahl] [SpielerName] [Grund...
```
**[Anzahl]** Die Anzahl Punkte welche transferiert werden. Kann auch negativ sein.  
**[SpielerName]** Der Name des Empfängers  
**[Grund...** Der Grund, warum die Transaktion manuell hinzugefügt wird. Mehrere Wörter sind möglich.  

Führt eine neue Transaktion aus. Die Punkte werden dem Team vom ausgewählten Spieler dazu oder abgerechnet.

```console
/transaction reverse [Id] [Grund...
```

Macht eine Transaktion rückgängig. Statt sie zu löschen wird automatisch eine neue Transaktion mit den umgedrehten Punkte- und Diamant- Anzahlen ausgeführt. So kann man im Nachhinein noch nachvollziehen was warum rückgängig gemacht wurde. Darum ist es Theoretisch möglich, die selbe Transaktion mehrmals rückgängig zu machen.

