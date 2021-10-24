## Allgemeine Informationen

- Entwickelt mit Eclipse
- Basierend auf Bukkit/Spigot
- Als Datenbank werden Json files benutzt

## Testen

### Chest loot generieren

```console
setblock ~ ~1 ~2 minecraft:chest[facing=south]{LootTable:"minecraft:chests/end_city_treasure"} replace
```
```console
setblock ~ ~2 ~ air
```

![Chest loot Test](./images/ChestLootTest.png)

