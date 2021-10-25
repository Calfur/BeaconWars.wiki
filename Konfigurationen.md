Nach Wunsch können einige Dinge selbst anders gebalanced werden, ohne den Sourcecode anzupassen. Dazu gibt es für BeaconWars ein eigenes config file, welches sich hier befindet: `\Plugins\BeaconWars\config.yml`  
Falls Eine Konfiguration nicht im config file ist, wird automatisch der Default Wert verwendet.  

Das hier ist ein Beispiel von allen möglichen Konfigurationen, jeweils mit ihrem Default Wert. Es empfiehlt sich nicht alle, sondern nur die Konfigurationen welche man anpassen möchte hier zu kopieren und ins config.yml File einzufügen. Nach dem speichern des files können die Konfigurationen mit dem Command [/reloadconfig](./Command-Übersicht#reloadconfig) oder durch das neustarten des Servers neu geladen werden. 

```yaml
# The title of the scoreboard
ScoreboardTitle: Beacon Wars

# The here set amount of points gets removed from the team whose beacon gets stolen and returned
DeductionBeaconRaidLostDefensePoints: -500

# The reward given to the player who steals a beacon and brings it back
RewardBeaconRaidSuccessDiamonds: 5
RewardBeaconRaidSuccessPoints: 1000

# The multiplicator of the bounty reward.
# Example 1: When a player has a bounty of 2 and gets killed, the killer gets 2x the set reward.
# If the reward is set to 5, the player will get 10
# 
# Example 2: When a player has a bounty of 3 and gets killed, the killer gets 3x the set reward.
# If the reward is set to 0, the player will get 0
RewardKillBountyMultiplicatorDiamonds: 1
RewardKillBountyMultiplicatorPoints: 50

# If this is set to true every full hour spawns a diamond
AreHungerGamesEnabled: true

# X coordinate where the hunger game diamond spawns
HungerGamesLocationX: 0.5

# Y coordinate where the hunger game diamond spawns
HungerGamesLocationY: 80.0

# Z coordinate where the hunger game diamond spawns
HungerGamesLocationZ: 0.5

# World name where the hunger game diamond spawns
HungerGamesLocationWorld: world

# Minimum amout of teams of which at least one player must be online, that the hunger games diamond spawns. 
# If this is set to 0, the diamond will as well spawn if no one is online.
HungerGamesMinimumAmountOfRequiredOnlineTeams: 2

# If this is set to true the team points are displayed in the scoreboard
AreTeamPointsDisplayedInScoreboard: true

# The duration after using a totem until the player is able to use another one
TotemCooldownLengthInMinutes: 15

# The time until the attack disapears from the scoreboard, after a player gets damage by player from another team.
# In this time players from both teams can't switch to the buildmode
AttackDurationInSeconds: 180

# The time until the death does not count as kill anymore.
# Example: This configuration is set to 60. 
# Player A hits Player B with his bow.
# After 24s Blayer B dies in lava.
# This death counts as kill for Player A
TimeUntilDeathCountsNotAsKillInSeconds: 60

# The cooldown until a player can use the buildmode again after exiting it 
BuildModeCooldownInMinutes: 30

# The radius around the team beacon in which team members are able to activate the buildmode
BuildModeBaseRangeRadiusInBlocks: 100

# The duration of the ban after a player dies
DeathBanDurationInMinutes: 10

# The duration of the ban after a player dies during a beacon event 
DeathBanDurationDuringBeaconFightInMinutes: 2

# World name where the base beacons for the teams get created
BeaconEventWorldName: world
```

