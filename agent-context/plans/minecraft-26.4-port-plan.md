# Minecraft 26.4 port

## Scope and dependency baseline

Target Minecraft 26.4 with Java 25, Fabric Loader 0.20.1, Fabric API 0.169.3+26.4,
Fabric Loom 1.19.7, Gradle 9.8.2 (Loom 1.19.7 requires Gradle 9.8.0+), and BlueMap 5.31 / BlueMap API 2.8.4.
All dependency versions live in `gradle.properties`; mod version is `26.4-1.0.1`.

Upstream references:

- [Fabric 26.4 migration notes](https://fabricmc.net/2026/12/08/264.html)
- [Fabric API artifacts](https://maven.fabricmc.net/net/fabricmc/fabric-api/fabric-api/)
- [Loom artifacts](https://maven.fabricmc.net/net/fabricmc/fabric-loom/)
- [BlueMap 5.31 release](https://github.com/BlueMap-Minecraft/BlueMap/releases/tag/v5.31)
- [BlueMap API Maven metadata](https://repo.bluecolored.de/releases/de/bluecolored/bluemap-api/maven-metadata.xml)

## Minecraft, Fabric API, and BlueMap verification

- Inspected `minecraft-merged-deobf-26.4.jar` via `javap`:
  - `SignBlockEntity.updateSignText(Player, SignTextSlot, List<FilteredText>)`,
    `SignBlockEntity.updateText(UnaryOperator<SignText>, SignTextSlot)`, `getText(SignTextSlot)`,
    `SignText.getMessages(boolean)` returning `List<Component>`, and `SignText.getColor()` returning `DyeColor` are
    all unchanged from 26.3.
  - `DyeItem`, `InkSacItem`, and `GlowInkSacItem` still apply edits through
    `SignBlockEntity.updateText(UnaryOperator<SignText>, SignTextSlot)`.
  - `StandingSignBlock`, `WallSignBlock`, `CeilingHangingSignBlock`, and `WallHangingSignBlock` all extend
    `SignBlock` without overriding `BlockBehaviour.affectNeighborsAfterRemoval(BlockState, ServerLevel, BlockPos,
    boolean)`, and `LevelChunk` still dispatches through `BlockStateBase.affectNeighborsAfterRemoval(...)`.
  - `DyeColor.getTextureDiffuseColor()` was removed from `DyeColor` in 26.4, while all 16 `DyeColor` enum constant
    names remain unchanged; `ColorResolver`'s static `DYE_RGB` map and `SignHelper`'s `getColor().name()` continue
    to work without modification.
  - `Level.dimension().identifier()`, `ChunkPos.x()`/`z()`, `LevelChunk.getBlockEntity(BlockPos)`,
    `Entity.getStringUUID()`, and `LevelResource.ROOT` (`"."`) are all unchanged.
- Inspected `fabric-lifecycle-events-v1-4.1.15+766e951b72.jar` via `javap`:
  `ServerLifecycleEvents.SERVER_STARTING`/`SERVER_STOPPING`, `ServerBlockEntityEvents.BLOCK_ENTITY_LOAD`, and
  `ServerChunkEvents.CHUNK_LOAD` (`(ServerLevel, LevelChunk, boolean)`) all retain the same callback signatures.
- Checked `BlueMapAPI` `v2.8.0...v2.8.4` on GitHub: only build/Gradle/CI files changed, with zero Java source diffs.
  BlueMap 5.31 is the first BlueMap release supporting Minecraft 26.4 (5.30 only targeted 26.1–26.3) and bundles
  BlueMapAPI 2.8.4.
- BlueMap 5.31 switched Fabric permissions from `fabric-permissions-api` to Fabric API's built-in
  `fabric-permission-api-v1` (`net.fabricmc.fabric.api.permission.v1.PermissionPredicates`), so `build.gradle` adds
  `runtimeOnly fabricApi.module("fabric-permission-api-v1", project.fabric_api_version)` for `runServer`.

## Validation

1. `./gradlew clean build` compiled main/test sources with Java 25, ran the JUnit 5 suite, and packaged the mod jar.
2. Inspected the built jar's `fabric.mod.json`, `bluemapsignmarkers.mixins.json` (`JAVA_25`), and `MANIFEST.MF`.
3. Launched `./gradlew runServer` in an isolated temporary directory (`build/compat-26.4/server`, cleaned afterward)
   with `bluemap-5.31-fabric.jar` and Mixin debug verification/export enabled (`-Dmixin.debug.export=true`,
   `-Dmixin.debug.verify=true`). Both `SignBlockEntityInject` and `AbstractBlockInject` applied cleanly; inspecting
   the exported `SignBlockEntity` and `BlockBehaviour` bytecode confirmed all three sign callbacks (`HEAD`/`TAIL`
   on `updateSignText`, `RETURN` on `updateText`) and `affectNeighborsAfterRemoval` (`HEAD`) injected as expected.
   The server stopped at the Minecraft EULA check without starting a world.
4. Live gameplay checks (placing/editing/dyeing/breaking signs in-game, `/bluemap reload`, chunk-load reconciliation,
   and persistence across a world restart) remain manual acceptance checks.
