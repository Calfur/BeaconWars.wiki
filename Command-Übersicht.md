## /beaconEvent
Zum hinzufügen oder löschen von Beacon Events

```console
/beaconevent add [StartDatumZeit]
```

Fügt einen neuen Beacon Event hinzu. Der Beacon Event welcher als nächstes startet wird im Scoreboard angezeigt.  
**[StartDatumZeit]** Die Start Zeit des Beacon Events im Format `yyyy-MM-dd_HH:mm`  

```console
/beaconevent add [StartDatumZeit] [EventDauer] [RaubzugDauer]
```
**[EventDauer]** Die Dauer des Beacon Events in Minuten. Standard ist 90.  
**[RaubzugDauer]** Die Zeit in Minuten welche man hat, um den Beacon nach dem abbauen zurück in die eigene Base zu bringen. Standard ist 12.  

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
**[Anzahl]** Wie viele Diamanten der Spieler einsammeln möchte  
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
**[TeamNummer]** Die Id des Teams, zu welchem der Spieler einen Kompass erhalten möchte.  
Gibt dem Spieler einen Kompass, welcher zum Ort wo der Beacon steht zeigt, falls er nicht abgebaut wurde. 

```console
/compass Beacon [TeamNummer]
```
**[TeamNummer]** Die Id des Teams, zu welchem der Spieler einen Kompass erhalten möchte.  
Gibt dem Spieler einen Kompass, welcher zum Beacon zeigt. Wenn der Beacon abgebaut wurde, zeigt der Kompass zur Person mit dem Beacon im Inventar. Dieser Kompass kann mit Rechtsklick aktualisiert werden. 

## /nameNametag
Benennt nametags welche in der Main-Hand gehalten werden

```console
/namenametag [Name...
```
**[Name...** Der Name welchen das Nametag erhalten soll. Mehrere Wörter sind möglich  
Weil Ambosse deaktiviert sind, gibt es keine andere Möglichkeit Nametags umzubenennen. 

## /player
Interagiert mit der Spielerdatenbank

```console
/player list
```
d
```console
/player info [SpielerName]
```
d
```console
/player add [SpielerName] [TeamNummer] [RealName]
```
d
```console
/player edit [SpielerName] [TeamNummer] [RealName]
```
d
```console
/player delete [SpielerName]
```
d
## /playerkill
Interagiert mit der Killdatenbank
```console
/playerkill list
```
d
```console
/playerkill list [Seite]
```
d
```console
/playerkill info [Id]
```
d
```console
/playerkill add [KillerName] [OpferName] [Grund...
```
d
```console
/playerkill delete [Id]
```
d
## /projectStart
Aktiviert oder Deaktiviert den Projektstart Zustand

```console
/projectStart
```
d
## /reloadConfig
Ladet die Konfigurationen neu basierend auf dem config.yml file
```console
/reloadconfig
```
d
## /startProjectForPlayers
Teleportiert Spieler zu ihrem Teambeacon und setzt sie in den Startzustand (Effekte, Hunger, Spawnpoint)
```console
/startprojectforplayers
```
d
```console
/startprojectforplayers [Spieler]
```
d
## /team
Interagiert mit der Teamdatenbank
```console
/<command> list
```
d
```console
/<command> info [TeamNummer]
```
d
```console
/<command> add [TeamNummer] [Farbe] [Beacon_x] [Beacon_y] [Beacon_z] [TeamLeader]
```
d
```console
/<command> edit [TeamNummer] [Farbe] [Beacon_x] [Beacon_y] [Beacon_z] [TeamLeader]
```
d
```console
/<command> delete [TeamNumme]
```
d
## /totemCooldown
Gibt die verbleibende cooldown Zeit zurück
```console
/totemCooldown
```
d
```console
/totemCooldown [PlayerName]
```
d
## /transaction
Interagiert mit der Transaktionsdatenbank
```console
/transaction list
```
d
```console
/transaction list [Seite]
```
d
```console
/transaction info [Id]
```
d
```console
/transaction add diamonds [Anzahl] [SpielerName] [Grund...
```
d negative
```console
/transaction add points [Anzahl] [SpielerName] [Grund...
```
d
```console
/transaction reverse [Id]
```
d
