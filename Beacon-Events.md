## Ablauf

Mit dem Command [/beaconEvent](./Command-Übersicht#beaconEvent) wird das Event hinzugefügt. Das jeweils nächste Beaconevent wird im Scoreboard angezeigt:  

![BeaconEventScoreboard](./Images/BeaconEventScoreboard.png)

Sobald der gesetzte Zeitpunkt erreicht ist, wird das Beaconevent gestartet. Alle Spieler werden zu ihrem Beacon teleportiert und im Chat wird eine Info angezeigt. Nun wird das Ende des Beaconevents im Scoreboard angezeigt. Nether und Endportale sind während dem Event deaktiviert. Ausserdem werden die Spieler beim Tod nur 2min gebannt.  
Die Spieler können nun zu einem gegnerischen Team laufen und dort einen **Beacon klauen**. Danach müssen sie ihn innerhalb von 12min zurück zur eigenen Base bringen. Gleichzeitig muss der eigene Beacon verteidigt werden. Um die Person welche einen Beacon geklaut hat zu verfolgen, kann der Command [/compass beacon](./Command-Übersicht#compass) verwendet werden.   
Der Spieler mit dem Beacon im Inventar hat einige Nachteile, um die **Verfolgung** leichter zu machen:

- Enderperlen deaktiviert
- Weakness I
- Glowing
- Beacon kann nicht aus dem Inventar entfernt werden (Truhen, dropen, platzieren)

Leavt oder stirbt der Spieler mit dem Beacon im Inventar, wird der Beacon aus dem Inventar gelöscht und zurück in die Base platziert. Das selbe passiert, wenn die 12min oder das gesammte Event abgelaufen sind.  


![BeaconEventOngoingRaid](./Images/BeaconEventOngoingRaid.png)

## Belohungen

Die Belohnung wird erst ausgezahlt wenn der geklaute Beacon innerhalb der limitierten Zeit zurückgebracht wird. Falls das Beaconevent fertig ist und jemand noch einen Beacon am zurückbringen ist, wird dieser Raubzug abgebrochen. 

Wenn der Beacon zurück zur eigenen Base gebracht wurde, kann er mit **Shift-Rechtsklick** an den eigenen Beacon abgegeben werden. Falls der eigene Beacon gerade geklaut wird, kann ein anderer Block anstelle des eigenen Beacons platziert werden, um ihn abzugeben. Sofort wird folgende **Belohnung** gutgeschrieben:

- 5 Diamanten
- 1000 Punkte

Das Team welches den Beacon verloren hat bekommt folgenden **Abzug**:

- -500 Punkte

Diese Belohnungen können mit dem [Konfigurationen](./Konfigurationen) angepasst werden. 

