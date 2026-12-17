# Minecraft Datapack Export

Export the starter registry as a Minecraft-compatible datapack:

```shell
./gradlew run --args="--target=mc-datapack --namespace=rbi"
```

The output contains `pack.mcmeta`, item, biome, loot, and tag JSON where present.
