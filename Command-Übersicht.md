## /beaconEvent
Zum hinzufügen oder löschen von Beacon Events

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
Fügt neue Spieler hinzu. Das Team des Spielers muss zuerst hinzugefügt werden. 

```console
/player edit [SpielerName] [TeamNummer] [RealName]
```
Editiert bestehende Spieler. Der **[SpielerName]** kann mit dem Command nicht editiert werden. Falls dies nötig ist, weil der Spieler seinen Namen gewechselt hat, muss der Server gestoppt werden und der Spieler in der Datei manuell angepasst werden. 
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

- Killer
- Opfer
- Datum & Zeit

```console
/playerkill add [KillerName] [OpferName] [Grund...
```
**[KillerName]**  Der Spieler Name vom Killer  
**[OpferName]**  Der Spieler Name vom Opfer  
**[Grund...**  Der Grund, warum der Kill manuell hinzugefügt wird. Mehrere Wörter sind möglich.  
Fügt Kills manuell hinzu. Wird benutzt, wenn Kills vom Plugin nicht registriert wurden, zB. aufgrund einer Falle oder TnT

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
