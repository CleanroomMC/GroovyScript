# Changelog

## v1.6.0 - 2026-12-27

### Feature

- Allow `createBlock` to register without items *[commit by [@Rongmario](https://github.com/Rongmario) in [cca09f4](https://github.com/CleanroomMC/GroovyScript/commit/cca09f4c9d0d4129deb0dd0d3f87f517e7fd4659)]*
    *[Fixes issue #393 by [@NostalgicLorikeet](https://github.com/NostalgicLorikeet)]*

### Bug Fix

- Keep removed registry entries out of the frozen registries *[commit by [@Rongmario](https://github.com/Rongmario) in [9318e10](https://github.com/CleanroomMC/GroovyScript/commit/9318e10bbe4eee928b18a8d2bf49dea294d0403c)]*
- Reserve ids of restored registry entries on reload *[commit by [@Rongmario](https://github.com/Rongmario) in [3b2a5fb](https://github.com/CleanroomMC/GroovyScript/commit/3b2a5fbcdf1ba0a671529da2d67542289386b6d7)]*
    *[Fixes issue #396 by [@NeoRussia](https://github.com/NeoRussia)]*

### Build and Dependencies

- Publish the uberjar as the default artifact *[commit by [@Rongmario](https://github.com/Rongmario) in [b51f5ff](https://github.com/CleanroomMC/GroovyScript/commit/b51f5ff36815b46983359d84eb0fa44583c80a13)]*

### Other

- Update groovy lang version *[PR by [@Dan4oby](https://github.com/Dan4oby) in [#394](https://github.com/CleanroomMC/GroovyScript/pull/394)]*
- Fix Crash due to Invalidated Tables not Updating *[PR by [@IntegerLimit](https://github.com/IntegerLimit) in [#395](https://github.com/CleanroomMC/GroovyScript/pull/395)]*

### First-time Contributors

- **[@CaliforniaDemise](https://github.com/CaliforniaDemise) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.5.0...v1.6.0

## v1.5.0 - 2026-10-29

> [!WARNING]
> This version has breaking changes! More details below.

### Breaking Changes

- Read scripts as UTF-8 regardless of system charset *[commit by [@Rongmario](https://github.com/Rongmario) in [bb8c765](https://github.com/CleanroomMC/GroovyScript/commit/bb8c765a9bb1a43509f249a3986488fc4ebdfe12)]*
  - Scripts are always read as UTF-8. Scripts saved in another encoding, such as ANSI on Windows, must be re-saved as UTF-8.
    *[Fixes issue #349 by [@seferlian](https://github.com/seferlian)]*

### Bug Fix

- Find loot tables not registered in LootTableList *[commit by [@Rongmario](https://github.com/Rongmario) in [5873657](https://github.com/CleanroomMC/GroovyScript/commit/587365711970b4512c1e7fbd021fbd2f3a3adb52)]*
    *[Fixes issue #298 by [@3A70](https://github.com/3A70)]*
- Fix different platforms having different behavior for sorting *[commit by [@WaitingIdly](https://github.com/WaitingIdly) in [bfbb4b6](https://github.com/CleanroomMC/GroovyScript/commit/bfbb4b69b681ad3cd2808729c0886ca1ef666826)]*

### Build and Dependencies

- Move to conventions & make things buildable again *[commit by [@Rongmario](https://github.com/Rongmario) in [df3a2de](https://github.com/CleanroomMC/GroovyScript/commit/df3a2de9025a149035320710f578e4063a380fea)]*

### Other

- Fix ReEntrantTransformerError by avoiding class loading in GroovySecurityManager *[commit by [@DeliciousBread481](https://github.com/DeliciousBread481) in [a6df8b7](https://github.com/CleanroomMC/GroovyScript/commit/a6df8b721b8173a546246387614235970dbb6bdb)]*
- Fix Copy keybind failing in JEI *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#383](https://github.com/CleanroomMC/GroovyScript/pull/383)]*

### First-time Contributors

- **[@DeliciousBread481](https://github.com/DeliciousBread481) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.4.3...v1.5.0

## v1.4.3 - 2026-04-14

### Bug Fix

- Factory Tech issues *[PR by [@Wizzerinus](https://github.com/Wizzerinus) in [#381](https://github.com/CleanroomMC/GroovyScript/pull/381)]*
- Fix biome parser *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#380](https://github.com/CleanroomMC/GroovyScript/pull/380)]*

### Other

- Bump version to 1.4.3 *[commit by [@brachy84](https://github.com/brachy84) in [6a33408](https://github.com/CleanroomMC/GroovyScript/commit/6a3340814ce9527d23c2b88cdfd340b4f146b4c4)]*
- Remove inner classes on delete cache *[commit by [@brachy84](https://github.com/brachy84) in [6e9fabd](https://github.com/CleanroomMC/GroovyScript/commit/6e9fabd6fdad2c2ed79b2252d60d70c3c1438c02)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.4.2...v1.4.3

## v1.4.2 - 2026-04-03

### Bug Fix

- Fix #372 (update immersive technology) *[commit by [@brachy84](https://github.com/brachy84) in [001996a](https://github.com/CleanroomMC/GroovyScript/commit/001996a192b0524e5f572d3d89332215643d36a4), issue by [@Switch-Back18](https://github.com/Switch-Back18)]*
- Fix AspectItemStackExpansion *[commit by [@brachy84](https://github.com/brachy84) in [eecb65d](https://github.com/CleanroomMC/GroovyScript/commit/eecb65d2bc54c40d3e40bc905e033e21e8ec87a6)]*

### Other

- Bump version to 1.4.2 *[commit by [@brachy84](https://github.com/brachy84) in [1033194](https://github.com/CleanroomMC/GroovyScript/commit/103319440578c382f32209eef3def212dc9b1cb0)]*
- Actually update immersive technology *[commit by [@brachy84](https://github.com/brachy84) in [670cedb](https://github.com/CleanroomMC/GroovyScript/commit/670cedb6d604dccc8d8c3cb153c0a46127319789)]*
- Improve AspectHelper *[PR by [@brachy84](https://github.com/brachy84) in [#379](https://github.com/CleanroomMC/GroovyScript/pull/379)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.4.1...v1.4.2

## v1.4.1 - 2026-03-25

### Other

- Bump version to 1.4.1 *[commit by [@brachy84](https://github.com/brachy84) in [76c3d63](https://github.com/CleanroomMC/GroovyScript/commit/76c3d634870b4b3fbd09b01a3de31c5c7efacf95)]*
- Fix compile issues *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#378](https://github.com/CleanroomMC/GroovyScript/pull/378)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.4.0...v1.4.1

## v1.4.0 - 2026-03-15

### Bug Fix

- Fix MetaClassImplMixin *[commit by [@brachy84](https://github.com/brachy84) in [452ab71](https://github.com/CleanroomMC/GroovyScript/commit/452ab71a99be2e65686f0d1c17983914eb24a9dc)]*
- Fix test build versions *[commit by [@brachy84](https://github.com/brachy84) in [3aee977](https://github.com/CleanroomMC/GroovyScript/commit/3aee977b8f06e9432aa48ed7f826eed41489ee66)]*

### Other

- Bump version to 1.4.0 *[commit by [@brachy84](https://github.com/brachy84) in [26ae80d](https://github.com/CleanroomMC/GroovyScript/commit/26ae80d9ba8349d4b97497a29685e0ffe17bca09)]*
- FUCK YOU SPOTLESS FUCK YOU SPOTLESS FUCK YOU SPOTLESS FUCK YOU SPOTLESS *[commit by [@brachy84](https://github.com/brachy84) in [d3cd5f6](https://github.com/CleanroomMC/GroovyScript/commit/d3cd5f6e3f0e6981fa09d2ec8fbebf36d1554b91)]*
- Remove GrabAnnotationTransformation from ast transformations *[commit by [@brachy84](https://github.com/brachy84) in [d37388d](https://github.com/CleanroomMC/GroovyScript/commit/d37388d0827993b741271921eddbf6d3c2d86b87)]*
- Launchwrapper *[commit by [@brachy84](https://github.com/brachy84) in [1cb3ec9](https://github.com/CleanroomMC/GroovyScript/commit/1cb3ec94d57c6cdac980e51c2ff8162395192153)]*
- Add gtceu material modification script *[commit by [@brachy84](https://github.com/brachy84) in [6c83268](https://github.com/CleanroomMC/GroovyScript/commit/6c832685d9b301f2af40879378414cf69b16dbe6)]*
- Update Groovy version *[PR by [@Dan4oby](https://github.com/Dan4oby) in [#375](https://github.com/CleanroomMC/GroovyScript/pull/375)]*
- Fix ItemStack matcher check *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#373](https://github.com/CleanroomMC/GroovyScript/pull/373)]*
- Add registry name shortcut to item stack *[commit by [@brachy84](https://github.com/brachy84) in [6b4fc5a](https://github.com/CleanroomMC/GroovyScript/commit/6b4fc5a6524d3abe7353ff6767334550688d84de)]*
- Auto generate sideOnly config *[commit by [@brachy84](https://github.com/brachy84) in [f0af43b](https://github.com/CleanroomMC/GroovyScript/commit/f0af43b092a7556e68b553b3506aa46ee3597c38)]*
- Log failing scripts and classes *[commit by [@brachy84](https://github.com/brachy84) in [bb54335](https://github.com/CleanroomMC/GroovyScript/commit/bb5433527c085b1bb4c23fc9db2566e3a2a7f8cb)]*

### First-time Contributors

- **[@Dan4oby](https://github.com/Dan4oby) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.3.4...v1.4.0

## v1.3.4 - 2026-01-16

### Other

- Bump version to 1.3.4 *[commit by [@brachy84](https://github.com/brachy84) in [24102bc](https://github.com/CleanroomMC/GroovyScript/commit/24102bce66e7b8cc96403c8559e431ebc610de32)]*
- Enhance Pyrotech compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), CaliforniaDemise in [#366](https://github.com/CleanroomMC/GroovyScript/pull/366)]*
    *[Fixes issue #318 by [@kasa1226](https://github.com/kasa1226)]*
- Prevent scripts referring to itself by simple class name *[commit by [@brachy84](https://github.com/brachy84) in [fa07826](https://github.com/CleanroomMC/GroovyScript/commit/fa07826fa10b786eb1f4cb6036fd53856ae7c430)]*
- Abstract transformer stuff *[commit by [@brachy84](https://github.com/brachy84) in [ca53e76](https://github.com/CleanroomMC/GroovyScript/commit/ca53e76d0473745de56e05b839cb891a15eaf069)]*
- Update buildscript *[commit by [@brachy84](https://github.com/brachy84) in [7085bd3](https://github.com/CleanroomMC/GroovyScript/commit/7085bd3bf8c018b13b81f242860b3539519f91db)]*
- Add LightningCraft compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), Wizzerinus in [#365](https://github.com/CleanroomMC/GroovyScript/pull/365)]*
- Capitalize blockMaterial *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#364](https://github.com/CleanroomMC/GroovyScript/pull/364)]*
- Add the ability to blacklist containers *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#363](https://github.com/CleanroomMC/GroovyScript/pull/363)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.3.3...v1.3.4

## v1.3.3 - 2025-12-17

### Other

- Bump version to 1.3.3 *[commit by [@brachy84](https://github.com/brachy84) in [34ba0c2](https://github.com/CleanroomMC/GroovyScript/commit/34ba0c2ab95db48a4dcbb7d2583bbedc593a7336)]*
- Disable Furnace Logging *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#361](https://github.com/CleanroomMC/GroovyScript/pull/361)]*
- Fix ItemStack Matcher *[PR by [@IntegerLimit](https://github.com/IntegerLimit) in [#362](https://github.com/CleanroomMC/GroovyScript/pull/362)]*
- Use the field *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#359](https://github.com/CleanroomMC/GroovyScript/pull/359)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.3.2...v1.3.3

## v1.3.2 - 2025-12-10

### Bug Fix

- Fix animator *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#358](https://github.com/CleanroomMC/GroovyScript/pull/358)]*
- Fix groovy failing on client only imports *[commit by [@brachy84](https://github.com/brachy84) in [2b08f85](https://github.com/CleanroomMC/GroovyScript/commit/2b08f851c1d1c3191b17ec259b3bef9c7d8d9a1b)]*

### Other

- Bump version to 1.3.2 *[commit by [@brachy84](https://github.com/brachy84) in [d330fe0](https://github.com/CleanroomMC/GroovyScript/commit/d330fe06fab53cd5b9797850cc20b41745892f13)]*
- Enhance docgen for overriding default logic *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#357](https://github.com/CleanroomMC/GroovyScript/pull/357)]*
- Fix and improve copy keybind *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#355](https://github.com/CleanroomMC/GroovyScript/pull/355)]*
- Reload JEIless *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#351](https://github.com/CleanroomMC/GroovyScript/pull/351)]*
- Allow numbers in pack id *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#350](https://github.com/CleanroomMC/GroovyScript/pull/350)]*
- Import IIngredient *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#352](https://github.com/CleanroomMC/GroovyScript/pull/352)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.3.1...v1.3.2

## v1.3.1 - 2025-10-10

### Other

- Bump version to 1.3.1 *[commit by [@brachy84](https://github.com/brachy84) in [bb3db16](https://github.com/CleanroomMC/GroovyScript/commit/bb3db16727c76c675d7b3ed10665a033445eaf37)]*
- Spotless *[commit by [@brachy84](https://github.com/brachy84) in [f207929](https://github.com/CleanroomMC/GroovyScript/commit/f2079293a84e05a1f66a618500ab995e23d047ba)]*
- Dont copy created lists for stream *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#345](https://github.com/CleanroomMC/GroovyScript/pull/345)]*
- Material Info Parser and doc fixes *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#346](https://github.com/CleanroomMC/GroovyScript/pull/346)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.3.0...v1.3.1

## v1.3.0 - 2025-10-09

### Feature

- ProjectE EMC Mapper *[PR by [@Amai-ICE](https://github.com/Amai-ICE), Ponzu-IKA in [#341](https://github.com/CleanroomMC/GroovyScript/pull/341)]*

### Bug Fix

- Fix mod version updating in gha *[commit by [@brachy84](https://github.com/brachy84) in [991fed6](https://github.com/CleanroomMC/GroovyScript/commit/991fed6f7deb196a051f73498383e26f13e1cde6)]*
- Fix mod version parsing in gha *[commit by [@brachy84](https://github.com/brachy84) in [145147f](https://github.com/CleanroomMC/GroovyScript/commit/145147fd4fe6e6617d89a0636ae02b6fababb6da)]*
- Fix #328 *[commit by [@brachy84](https://github.com/brachy84) in [aea7f91](https://github.com/CleanroomMC/GroovyScript/commit/aea7f91b21a872c4c82e59c654cde14441a8ee1a), issue by [@ghost](https://github.com/ghost)]*

### Other

- Bump version to 1.3.0 *[commit by [@brachy84](https://github.com/brachy84) in [9da7d46](https://github.com/CleanroomMC/GroovyScript/commit/9da7d4610978a32900a0917ac3245a49cd4bdd9d)]*
- Spotless *[commit by [@brachy84](https://github.com/brachy84) in [5e6fb08](https://github.com/CleanroomMC/GroovyScript/commit/5e6fb08de7b448445a691674840e133e5beb0951)]*
- Object Mapper Inverter *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#339](https://github.com/CleanroomMC/GroovyScript/pull/339)]*
- Filter Completions from Object Mappers *[PR by [@IntegerLimit](https://github.com/IntegerLimit), brachy84 in [#334](https://github.com/CleanroomMC/GroovyScript/pull/334)]*
- Update build and publish gha *[commit by [@brachy84](https://github.com/brachy84) in [f1e2cf7](https://github.com/CleanroomMC/GroovyScript/commit/f1e2cf7d2f285f0fed70fe1692ae5f29ffda81e0)]*
- Enhance Keybindings *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#340](https://github.com/CleanroomMC/GroovyScript/pull/340)]*
- Update Buildscript *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#343](https://github.com/CleanroomMC/GroovyScript/pull/343)]*
- Its called blockmaterial buddy *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#342](https://github.com/CleanroomMC/GroovyScript/pull/342)]*
- Add Bewitchment compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), mcadventurecity in [#307](https://github.com/CleanroomMC/GroovyScript/pull/307)]*
- Enhanced Furnace Compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#331](https://github.com/CleanroomMC/GroovyScript/pull/331)]*
- Backwards compat for classes property *[PR by [@brachy84](https://github.com/brachy84) in [#338](https://github.com/CleanroomMC/GroovyScript/pull/338)]*
- Add Erebus compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#316](https://github.com/CleanroomMC/GroovyScript/pull/316)]*
- Note Chisel Carving bug for registry replacement *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#325](https://github.com/CleanroomMC/GroovyScript/pull/325)]*
- Add Armor Plus compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#315](https://github.com/CleanroomMC/GroovyScript/pull/315)]*
- Improve VanillaModule design *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#324](https://github.com/CleanroomMC/GroovyScript/pull/324)]*
- Check if cache exists before cleaning *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#326](https://github.com/CleanroomMC/GroovyScript/pull/326)]*
- Run command on status bar click *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#327](https://github.com/CleanroomMC/GroovyScript/pull/327)]*
- Split login event to have inventory be lower priority *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#332](https://github.com/CleanroomMC/GroovyScript/pull/332)]*
- Better With Using Custom Ingredient Classes *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#335](https://github.com/CleanroomMC/GroovyScript/pull/335)]*
- Note steam fallback *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#337](https://github.com/CleanroomMC/GroovyScript/pull/337)]*
- Add Groovy call operator to log *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#323](https://github.com/CleanroomMC/GroovyScript/pull/323)]*
- Infusion Crafting name usage *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#319](https://github.com/CleanroomMC/GroovyScript/pull/319)]*

### First-time Contributors

- **[@Amai-ICE](https://github.com/Amai-ICE) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.2.5...v1.3.0

## v1.2.5 - 2025-06-25

### Feature

- Add author field to RunConfig *[PR by Xikaro in [#313](https://github.com/CleanroomMC/GroovyScript/pull/313)]*

### Bug Fix

- Fix reflection for MetaBeanProperty *[commit by [@brachy84](https://github.com/brachy84) in [1ad2df4](https://github.com/CleanroomMC/GroovyScript/commit/1ad2df4317c77a05c41d1e16a5be8d8ec4929e6b)]*

### Other

- Bump version to 1.2.5 *[commit by [@brachy84](https://github.com/brachy84) in [b12ed5f](https://github.com/CleanroomMC/GroovyScript/commit/b12ed5f69acc362c6cb89599890de54b9e070813)]*
- Add FutureMC Composter compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#308](https://github.com/CleanroomMC/GroovyScript/pull/308)]*
- Make arcane world compat work with rotn *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#311](https://github.com/CleanroomMC/GroovyScript/pull/311)]*
- Spotmore *[commit by [@brachy84](https://github.com/brachy84) in [b3ab0a0](https://github.com/CleanroomMC/GroovyScript/commit/b3ab0a065a0f346abd2280e5095b2f4cd94cdb68)]*
- Pack authors can be a list *[commit by [@brachy84](https://github.com/brachy84) in [928e7f4](https://github.com/CleanroomMC/GroovyScript/commit/928e7f48c2075e2f5cee338c7c83854e1c4315e3)]*
- Debug Stick example script *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#314](https://github.com/CleanroomMC/GroovyScript/pull/314)]*
- Comment out test starting items *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#309](https://github.com/CleanroomMC/GroovyScript/pull/309)]*
- Ore Ingredient Changes *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#310](https://github.com/CleanroomMC/GroovyScript/pull/310)]*
- Improve Creative Tab code *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#317](https://github.com/CleanroomMC/GroovyScript/pull/317)]*
- Fix GS Info Item Copying Formatting Characters *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#312](https://github.com/CleanroomMC/GroovyScript/pull/312)]*
- Add back follow links *[commit by [@brachy84](https://github.com/brachy84) in [591acf2](https://github.com/CleanroomMC/GroovyScript/commit/591acf2df41820e2497b28b1030bd4566ab5d20c)]*
- Log error if script path contains illegal characters *[commit by [@brachy84](https://github.com/brachy84) in [7e302f9](https://github.com/CleanroomMC/GroovyScript/commit/7e302f9ac6b91fb37768e377be55d39427389172)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.2.4...v1.2.5

## v1.2.4 - 2025-05-11

### Other

- Bump version to 1.2.4 *[commit by [@brachy84](https://github.com/brachy84) in [24c892b](https://github.com/CleanroomMC/GroovyScript/commit/24c892b2a452674cf6d03f24ba05a8cdf362a526)]*
- Waiting pls run spotless in your prs *[commit by [@brachy84](https://github.com/brachy84) in [cba3ff9](https://github.com/CleanroomMC/GroovyScript/commit/cba3ff90376c19e9aab3cef50478d383dbb4af9c)]*
- Fix Java 24 incompatibility *[PR by [@brachy84](https://github.com/brachy84) in [#306](https://github.com/CleanroomMC/GroovyScript/pull/306)]*
- Document Vanilla Registries *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#300](https://github.com/CleanroomMC/GroovyScript/pull/300)]*
- Spotless *[commit by [@brachy84](https://github.com/brachy84) in [f99bbea](https://github.com/CleanroomMC/GroovyScript/commit/f99bbea8b8bb6ccd6563411144fa5816e090c49d)]*
- Add Factory Tech compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#272](https://github.com/CleanroomMC/GroovyScript/pull/272)]*
- Fix info command copying formatting *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#305](https://github.com/CleanroomMC/GroovyScript/pull/305)]*
- Adjust getMaxItemInput in missing places, fix examples *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#303](https://github.com/CleanroomMC/GroovyScript/pull/303)]*
- Document via Descriptor and adjust Recipe Builder *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#302](https://github.com/CleanroomMC/GroovyScript/pull/302)]*
- Add multi-value aspect input to ARB *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#301](https://github.com/CleanroomMC/GroovyScript/pull/301)]*
- Add reflection helpers as metaclass expansion *[PR by [@brachy84](https://github.com/brachy84) in [#295](https://github.com/CleanroomMC/GroovyScript/pull/295)]*
- Require extended crafting nomi *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#304](https://github.com/CleanroomMC/GroovyScript/pull/304)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.2.3...v1.2.4

## v1.2.3 - 2025-04-02

### Other

- Bump version to 1.2.3 *[commit by [@brachy84](https://github.com/brachy84) in [ea71642](https://github.com/CleanroomMC/GroovyScript/commit/ea71642b8113b6d6372c0b0c4698250f98755679)]*
- Reload fix *[PR by [@brachy84](https://github.com/brachy84) in [#294](https://github.com/CleanroomMC/GroovyScript/pull/294)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.2.2...v1.2.3

## v1.2.2 - 2025-03-21

### Bug Fix

- Fix *[commit by [@brachy84](https://github.com/brachy84) in [2307d44](https://github.com/CleanroomMC/GroovyScript/commit/2307d444604095da852ad17dbf58351ab3618d21)]*

### Other

- Bump version to 1.2.2 *[commit by [@brachy84](https://github.com/brachy84) in [3881890](https://github.com/CleanroomMC/GroovyScript/commit/38818900c8036fb1010ceeb7f49ef3df8c1797e6)]*
- Fix GroovyScript crashing on servers *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#293](https://github.com/CleanroomMC/GroovyScript/pull/293)]*
- Minor fixes for documentation *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#291](https://github.com/CleanroomMC/GroovyScript/pull/291)]*
- Inject at the tail instead of prior to pop *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#290](https://github.com/CleanroomMC/GroovyScript/pull/290)]*
- I am going insane *[commit by [@brachy84](https://github.com/brachy84) in [4f17126](https://github.com/CleanroomMC/GroovyScript/commit/4f17126f453deb3f93a435d89f59ded7542a1856)]*
- F u *[commit by [@brachy84](https://github.com/brachy84) in [e29b13f](https://github.com/CleanroomMC/GroovyScript/commit/e29b13fa0e843685cfa23decd6784e7657eb647d)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.2.1...v1.2.2

## v1.2.1 - 2025-03-17

### Bug Fix

- Fix external compat not adding fields as properties & search in superclasses *[commit by [@brachy84](https://github.com/brachy84) in [9ba2db8](https://github.com/CleanroomMC/GroovyScript/commit/9ba2db8658110a22b2f30e86db29fab393ada96c)]*
- Fix texture binder crash *[commit by [@brachy84](https://github.com/brachy84) in [a3caac9](https://github.com/CleanroomMC/GroovyScript/commit/a3caac93e55de59ae84969a6aee6bf313777e797)]*
- Fix ls memory leak *[commit by [@brachy84](https://github.com/brachy84) in [a97bd4b](https://github.com/CleanroomMC/GroovyScript/commit/a97bd4ba345931aab7473571dd27c1ed86163c40)]*

### Other

- Bump version to 1.2.1 *[commit by [@brachy84](https://github.com/brachy84) in [d1c3ed6](https://github.com/CleanroomMC/GroovyScript/commit/d1c3ed63f256b8bd21bba2bb634470b3910dcc15)]*
- Add compat to cf dep list from the last year (grr) *[commit by [@brachy84](https://github.com/brachy84) in [dcc0daa](https://github.com/CleanroomMC/GroovyScript/commit/dcc0daa2f7b3e7dc9984d88d922e57d9ff8dede8)]*
- Mapper backend refactor and texture deco improvements *[PR by [@brachy84](https://github.com/brachy84) in [#280](https://github.com/CleanroomMC/GroovyScript/pull/280)]*
- Fallback property container for all installed mods *[PR by [@brachy84](https://github.com/brachy84) in [#289](https://github.com/CleanroomMC/GroovyScript/pull/289)]*
- Add Better With Addons compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#271](https://github.com/CleanroomMC/GroovyScript/pull/271)]*
- SPoTlEsS aPpLy *[commit by [@brachy84](https://github.com/brachy84) in [c82e996](https://github.com/CleanroomMC/GroovyScript/commit/c82e996f3305b1aec9e797911a4c52e1500ecf4a)]*
- Add Betweelands compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#285](https://github.com/CleanroomMC/GroovyScript/pull/285)]*
- Add Additional Enchanted Miner compat *[PR by [@code-onigiri](https://github.com/code-onigiri), Waiting Idlyaddfixfixremove WorkbenchPlusRecipe.javamiss, Waiting Idly in [#282](https://github.com/CleanroomMC/GroovyScript/pull/282)]*
- Add Blood Arsenal compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#284](https://github.com/CleanroomMC/GroovyScript/pull/284)]*
- Add Arcane World compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#278](https://github.com/CleanroomMC/GroovyScript/pull/278)]*
- Properly obf interface methods (probably) *[commit by [@brachy84](https://github.com/brachy84) in [46a3f2c](https://github.com/CleanroomMC/GroovyScript/commit/46a3f2c4396a0987e6d0235179f0dbdfc2e1ffb7)]*
- Display error screen when java version is > 21 *[commit by [@brachy84](https://github.com/brachy84) in [3f096ff](https://github.com/CleanroomMC/GroovyScript/commit/3f096ff50fd09fb73f0014aeea877a8984400179)]*
- Fix item transforms *[PR by [@brachy84](https://github.com/brachy84) in [#281](https://github.com/CleanroomMC/GroovyScript/pull/281)]*
- Fix some IDE warnings *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#273](https://github.com/CleanroomMC/GroovyScript/pull/273)]*
- Add Default GameRules *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#279](https://github.com/CleanroomMC/GroovyScript/pull/279)]*
- Disable cache via jvm arg *[commit by [@brachy84](https://github.com/brachy84) in [c9eb5d9](https://github.com/CleanroomMC/GroovyScript/commit/c9eb5d9d4124f7fe5609121eec3befdc30aaf590)]*
- Add Silent's Gems compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#276](https://github.com/CleanroomMC/GroovyScript/pull/276)]*
- Commands helper *[PR by [@brachy84](https://github.com/brachy84) in [#269](https://github.com/CleanroomMC/GroovyScript/pull/269)]*
- Improve exception logging and catching during closures *[commit by [@brachy84](https://github.com/brachy84) in [c2bfd4b](https://github.com/CleanroomMC/GroovyScript/commit/c2bfd4bb1b753b3378f86f92ba4a4d7cce3e091b)]*
- Check that the inventory is `InventoryCraftResult` *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#274](https://github.com/CleanroomMC/GroovyScript/pull/274)]*
- Auto init classes *[commit by [@brachy84](https://github.com/brachy84) in [2341ccc](https://github.com/CleanroomMC/GroovyScript/commit/2341cccff2cc6b1c5d081d6a82c2391f5fa0e73d)]*
- Use fastutil in FileContentsTracker *[commit by [@brachy84](https://github.com/brachy84) in [2e10dbb](https://github.com/CleanroomMC/GroovyScript/commit/2e10dbb1da8599cd48e40ca7b041a40c71c22796)]*
- Run workflows with java 21 *[commit by [@brachy84](https://github.com/brachy84) in [98d88ea](https://github.com/CleanroomMC/GroovyScript/commit/98d88ead6d3e83ee0287a424b302a9df12982f2e)]*
- Spotless *[commit by [@brachy84](https://github.com/brachy84) in [e897474](https://github.com/CleanroomMC/GroovyScript/commit/e8974745868978f937262454ccda7e2913cacaca)]*
- StyleConstant creation *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#259](https://github.com/CleanroomMC/GroovyScript/pull/259)]*
- Add Ice And Fire compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#258](https://github.com/CleanroomMC/GroovyScript/pull/258)]*
- Add JEI Category Sorting functionality *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#257](https://github.com/CleanroomMC/GroovyScript/pull/257)]*
- Fix file sorting when previously matched *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#261](https://github.com/CleanroomMC/GroovyScript/pull/261)]*
- Log failing plugin class *[commit by [@brachy84](https://github.com/brachy84) in [668102b](https://github.com/CleanroomMC/GroovyScript/commit/668102b6584f67e53d2b7668a2d16fc3a3598036)]*
- Add Random Things compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#253](https://github.com/CleanroomMC/GroovyScript/pull/253)]*
- Add Horse Power compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#251](https://github.com/CleanroomMC/GroovyScript/pull/251)]*
- Spotless Creation *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#246](https://github.com/CleanroomMC/GroovyScript/pull/246)]*

### First-time Contributors

- **[@code-onigiri](https://github.com/code-onigiri) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.2.0-hotfix1...v1.2.1

## v1.2.0-hotfix1 - 2024-10-06

### Bug Fix

- Fix mod compat *[commit by [@brachy84](https://github.com/brachy84) in [883efac](https://github.com/CleanroomMC/GroovyScript/commit/883efac14222b38bb28f8614106ea7e0ecfaf215)]*

### Other

- Bump version to 1.2.0-hotfix1 *[commit by [@brachy84](https://github.com/brachy84) in [93bc702](https://github.com/CleanroomMC/GroovyScript/commit/93bc702d339567f6c435c109cfa7c93836bc0024)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.2.0...v1.2.0-hotfix1

## v1.2.0 - 2024-10-06

### Bug Fix

- Fix log msg *[commit by [@brachy84](https://github.com/brachy84) in [88e2054](https://github.com/CleanroomMC/GroovyScript/commit/88e2054338982e5df4707dda280f11f46f08d4ca)]*
- Fix crafting recipe complaining about fluid stack size *[commit by [@brachy84](https://github.com/brachy84) in [d4047b4](https://github.com/CleanroomMC/GroovyScript/commit/d4047b41c1797a3e1a10f44e2c52bdb01d571847)]*
- Fix script cache not working *[commit by [@brachy84](https://github.com/brachy84) in [a0b95a0](https://github.com/CleanroomMC/GroovyScript/commit/a0b95a0c5d3239c1f9ffae18f668a2b6dfca1532)]*
- Fix event listener *[commit by [@brachy84](https://github.com/brachy84) in [0874204](https://github.com/CleanroomMC/GroovyScript/commit/087420432d3c12dc17bf543e778e5778b86cac5f)]*
- Fix infusion type info handler being incorrect *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#244](https://github.com/CleanroomMC/GroovyScript/pull/244)]*
- Fix odd validate calls *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#241](https://github.com/CleanroomMC/GroovyScript/pull/241)]*
- Fix singleton aspect, change texture, make example *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#231](https://github.com/CleanroomMC/GroovyScript/pull/231)]*

### Other

- Bump version to 1.2.0 *[commit by [@brachy84](https://github.com/brachy84) in [026502e](https://github.com/CleanroomMC/GroovyScript/commit/026502e94966e2342746ef75d8c158da55b36ca5)]*
- Add missing aa lang key *[commit by [@brachy84](https://github.com/brachy84) in [0940b7d](https://github.com/CleanroomMC/GroovyScript/commit/0940b7d359e86c9cfe86098d18f7da63c186714e)]*
- Add Magneticraft compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#255](https://github.com/CleanroomMC/GroovyScript/pull/255)]*
- Publish vsc extension update *[commit by [@brachy84](https://github.com/brachy84) in [c9ee6a9](https://github.com/CleanroomMC/GroovyScript/commit/c9ee6a908658cca4acf6ccd8d8c18adf1f0229e3)]*
- Only start language server on client side *[commit by [@brachy84](https://github.com/brachy84) in [d6027b2](https://github.com/CleanroomMC/GroovyScript/commit/d6027b257528a1cbafddca58fd29607388db4713)]*
- Update vsc extension readme *[commit by [@brachy84](https://github.com/brachy84) in [f63ea4e](https://github.com/CleanroomMC/GroovyScript/commit/f63ea4e155ee317e7fb436033d9fadd69cf4fabf)]*
- Add Future MC compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#254](https://github.com/CleanroomMC/GroovyScript/pull/254)]*
- Config for method removal via asm *[PR by [@brachy84](https://github.com/brachy84) in [#239](https://github.com/CleanroomMC/GroovyScript/pull/239)]*
- Increase script cache version *[commit by [@brachy84](https://github.com/brachy84) in [145c9a3](https://github.com/CleanroomMC/GroovyScript/commit/145c9a3ea3389270c4ece1f528a4058a31f23fff)]*
- Add clean log command *[commit by [@brachy84](https://github.com/brachy84) in [9e6f64c](https://github.com/CleanroomMC/GroovyScript/commit/9e6f64c8dbb18a0aefd8407bf41bbc23998b6ed1)]*
- Constraints on input stack size for recipe builder *[PR by [@Wizzerinus](https://github.com/Wizzerinus) in [#222](https://github.com/CleanroomMC/GroovyScript/pull/222)]*
- Remove deprecated stuff for 1.2 *[PR by [@brachy84](https://github.com/brachy84) in [#250](https://github.com/CleanroomMC/GroovyScript/pull/250)]*
- Starmetal replacement blockstate *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#252](https://github.com/CleanroomMC/GroovyScript/pull/252)]*
- Language Server fixes and improvements *[PR by [@brachy84](https://github.com/brachy84) in [#235](https://github.com/CleanroomMC/GroovyScript/pull/235)]*
- Add Botania Tweaks compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#248](https://github.com/CleanroomMC/GroovyScript/pull/248)]*
- More defaultValues for Object Mappers *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#249](https://github.com/CleanroomMC/GroovyScript/pull/249)]*
- Convert a handful of javax annotations to jetbrains *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#245](https://github.com/CleanroomMC/GroovyScript/pull/245)]*
- Make the Comp annotation easier to use *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#236](https://github.com/CleanroomMC/GroovyScript/pull/236)]*
- Fix AA Oil Gen fluidInput method doing other things *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#243](https://github.com/CleanroomMC/GroovyScript/pull/243)]*
- Boilerplate Registry for Lists *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#234](https://github.com/CleanroomMC/GroovyScript/pull/234)]*
- Cant download, wont use *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#242](https://github.com/CleanroomMC/GroovyScript/pull/242)]*
- Add PyroTech Oven and Kiln compat *[PR by [@lnewtium](https://github.com/lnewtium), Waiting Idly in [#219](https://github.com/CleanroomMC/GroovyScript/pull/219)]*
- Add Tech Reborn compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#177](https://github.com/CleanroomMC/GroovyScript/pull/177)]*
- Add (partial?) Advanced Rocketry compatibility *[PR by [@Wizzerinus](https://github.com/Wizzerinus) in [#189](https://github.com/CleanroomMC/GroovyScript/pull/189)]*
- Fix loading cached inner classes *[PR by [@brachy84](https://github.com/brachy84) in [#230](https://github.com/CleanroomMC/GroovyScript/pull/230)]*
- Check group exists before setting sound or variations *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#237](https://github.com/CleanroomMC/GroovyScript/pull/237)]*
- Add Immersive Technology compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#199](https://github.com/CleanroomMC/GroovyScript/pull/199)]*
- Make analysing chamber correctly remove outputs *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#224](https://github.com/CleanroomMC/GroovyScript/pull/224)]*
- Remove the blacklist of the registry package *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#232](https://github.com/CleanroomMC/GroovyScript/pull/232)]*
- Pass event as delegate and not as parameter when event class is passed in listen method *[commit by [@brachy84](https://github.com/brachy84) in [dfcf525](https://github.com/CleanroomMC/GroovyScript/commit/dfcf5255e25a1e1644fa53117c32c758db3d00ca)]*
- InvokerHelperVisitor visit the frame *[PR by [@Ecdcaeb](https://github.com/Ecdcaeb) in [#225](https://github.com/CleanroomMC/GroovyScript/pull/225)]*

### First-time Contributors

- **[@lnewtium](https://github.com/lnewtium) made their first contribution!**
- **[@Ecdcaeb](https://github.com/Ecdcaeb) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.1.3...v1.2.0

## v1.1.3 - 2024-08-16

### Bug Fix

- Fix some addition methods being documented as removal *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#217](https://github.com/CleanroomMC/GroovyScript/pull/217)]*
- Fix mekanism sawmill npe *[commit by [@brachy84](https://github.com/brachy84) in [e90b149](https://github.com/CleanroomMC/GroovyScript/commit/e90b14952c66cd93088d63304f18553e9a78c315)]*
- Fix drive case error 2 *[commit by [@brachy84](https://github.com/brachy84) in [ef52fc7](https://github.com/CleanroomMC/GroovyScript/commit/ef52fc7c22535b2a31ee191fb6eedecff3fa79d9)]*
- Fix multiple punctuation marks *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#208](https://github.com/CleanroomMC/GroovyScript/pull/208)]*

### Other

- Bump version to 1.1.3 *[commit by [@brachy84](https://github.com/brachy84) in [1c859cd](https://github.com/CleanroomMC/GroovyScript/commit/1c859cd077181d45e649887878b25a82dd933654)]*
- Crl fixes and more *[PR by [@brachy84](https://github.com/brachy84) in [#220](https://github.com/CleanroomMC/GroovyScript/pull/220)]*
    *[Fixes issue #215 by [@EdwinYoungSteve](https://github.com/EdwinYoungSteve)]*
- Resolve Symbolic Links in Groovy Folder in Debug Mode *[PR by [@IntegerLimit](https://github.com/IntegerLimit) in [#210](https://github.com/CleanroomMC/GroovyScript/pull/210)]*
- Convert all Records to Classes *[PR by [@IntegerLimit](https://github.com/IntegerLimit) in [#221](https://github.com/CleanroomMC/GroovyScript/pull/221)]*
- Improve the recipe function *[PR by [@juraj-hrivnak](https://github.com/juraj-hrivnak) in [#218](https://github.com/CleanroomMC/GroovyScript/pull/218)]*
- Spongeforge compat, closes #216 *[commit by [@brachy84](https://github.com/brachy84) in [d54fc82](https://github.com/CleanroomMC/GroovyScript/commit/d54fc82d9261dd8287232a64c561faf141615d56), issue by [@MisterNorwood](https://github.com/MisterNorwood)]*
- Try fix drive case error *[commit by [@brachy84](https://github.com/brachy84) in [2e85379](https://github.com/CleanroomMC/GroovyScript/commit/2e85379bbea233d18158609ce0d12fe4a3e4c7c7)]*
- Remove erroring jei category import from example *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#214](https://github.com/CleanroomMC/GroovyScript/pull/214)]*
- Check if cyclic content is enabled for registry *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#209](https://github.com/CleanroomMC/GroovyScript/pull/209)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.1.2...v1.1.3

## v1.1.2 - 2024-07-24

### Bug Fix

- Fix build *[commit by [@brachy84](https://github.com/brachy84) in [856a1d8](https://github.com/CleanroomMC/GroovyScript/commit/856a1d87c416d1385a699fd34cb217f8b770a3c3)]*
- Fix lsp uri parsing *[commit by [@brachy84](https://github.com/brachy84) in [6bd82e7](https://github.com/CleanroomMC/GroovyScript/commit/6bd82e7d23efb72d8036b868a57b1d6259da0b99)]*
- Fix TileEntityPistonMixin conflict with UT *[commit by [@brachy84](https://github.com/brachy84) in [764d560](https://github.com/CleanroomMC/GroovyScript/commit/764d5602193905335c0eb83318dd573a3745da02)]*
- Fix workflows *[commit by [@brachy84](https://github.com/brachy84) in [c088e34](https://github.com/CleanroomMC/GroovyScript/commit/c088e34e62f3d63694beacd7dd899816c301ec3f)]*

### Other

- Bump version to 1.1.2 *[commit by [@brachy84](https://github.com/brachy84) in [6f49410](https://github.com/CleanroomMC/GroovyScript/commit/6f4941015e69177206a4ff8fe9eb5559900f7ac3)]*
- Add JEI Categories and related improvements *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#201](https://github.com/CleanroomMC/GroovyScript/pull/201)]*
- Create recipes using a RecipeBuilder in more situations *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#202](https://github.com/CleanroomMC/GroovyScript/pull/202)]*
- Increase cache version *[commit by [@brachy84](https://github.com/brachy84) in [e8a7443](https://github.com/CleanroomMC/GroovyScript/commit/e8a7443c5a1a56cc01bbd12883b489792b0f0179)]*
- Properly inject package *[commit by [@brachy84](https://github.com/brachy84) in [84a8e0c](https://github.com/CleanroomMC/GroovyScript/commit/84a8e0cdcfe133a1f878fa5fa468cc8cdc304669)]*
- Update buildscript *[commit by [@brachy84](https://github.com/brachy84) in [d94e3f4](https://github.com/CleanroomMC/GroovyScript/commit/d94e3f4164c3f58638de275e57a5913fc931a443)]*
- Only apply source hackery in dev *[commit by [@brachy84](https://github.com/brachy84) in [c929c7e](https://github.com/CleanroomMC/GroovyScript/commit/c929c7e1eb80177399551c5d17ac993732180c07)]*
- Update wiki link *[commit by [@brachy84](https://github.com/brachy84) in [7db8288](https://github.com/CleanroomMC/GroovyScript/commit/7db82880fea5cf9138ec0923f7ebfceb3c889645)]*
- Run test build workflow only on master *[commit by [@brachy84](https://github.com/brachy84) in [8e452e9](https://github.com/CleanroomMC/GroovyScript/commit/8e452e9283ca23ff8a72a6ea400b1c5964faef69)]*
- Move minecraft block to addon.gradle & fix dev error *[commit by [@brachy84](https://github.com/brachy84) in [69a32a9](https://github.com/CleanroomMC/GroovyScript/commit/69a32a97adf734c08d7b438d9797d688da7be3ed)]*
- Minor Documentation Fixes *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#206](https://github.com/CleanroomMC/GroovyScript/pull/206)]*
- Improve hand command functionality *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#186](https://github.com/CleanroomMC/GroovyScript/pull/186)]*
- Add Botanic Additions compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#200](https://github.com/CleanroomMC/GroovyScript/pull/200)]*
- Add Extra Botany compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#198](https://github.com/CleanroomMC/GroovyScript/pull/198)]*
- Add Primal Tech compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#197](https://github.com/CleanroomMC/GroovyScript/pull/197)]*
- Add Cyclic compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#194](https://github.com/CleanroomMC/GroovyScript/pull/194)]*
- Add Mystical Agriculture compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#193](https://github.com/CleanroomMC/GroovyScript/pull/193)]*
- Add Atum 2 compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#192](https://github.com/CleanroomMC/GroovyScript/pull/192)]*
- Fix value already present error *[PR by [@juraj-hrivnak](https://github.com/juraj-hrivnak) in [#203](https://github.com/CleanroomMC/GroovyScript/pull/203)]*
- Add mixin to OreIngredient to get the oredict name *[PR by [@juraj-hrivnak](https://github.com/juraj-hrivnak) in [#204](https://github.com/CleanroomMC/GroovyScript/pull/204)]*
- Fix Edge Case Running Status of Sandbox *[PR by [@IntegerLimit](https://github.com/IntegerLimit) in [#205](https://github.com/CleanroomMC/GroovyScript/pull/205)]*
- Add The Aurorian compatibility *[PR by [@Wizzerinus](https://github.com/Wizzerinus) in [#183](https://github.com/CleanroomMC/GroovyScript/pull/183)]*
- Remove usage of deprecated functionality in gh actions *[commit by [@brachy84](https://github.com/brachy84) in [d525f94](https://github.com/CleanroomMC/GroovyScript/commit/d525f948c3d31c5867a7979ff27d8a5b9cb584ed)]*
- Update gh actions *[commit by [@brachy84](https://github.com/brachy84) in [89ceafa](https://github.com/CleanroomMC/GroovyScript/commit/89ceafa28af7adaee6b0664fefa550751f9c0ee4)]*
- Resolve #195 *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#196](https://github.com/CleanroomMC/GroovyScript/pull/196), issue by [@Wizzerinus](https://github.com/Wizzerinus)]*
- Resolve #190 *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#191](https://github.com/CleanroomMC/GroovyScript/pull/191), issue by [@Wizzerinus](https://github.com/Wizzerinus)]*
- Blacklist additional methods *[commit by [@brachy84](https://github.com/brachy84) in [fa48e29](https://github.com/CleanroomMC/GroovyScript/commit/fa48e29ff79eae02231a91662dca1c0efa932cd8)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.1.1...v1.1.2

## v1.1.1 - 2024-07-06

### Bug Fix

- Fix bindings not found in classes *[commit by [@brachy84](https://github.com/brachy84) in [cb3191d](https://github.com/CleanroomMC/GroovyScript/commit/cb3191d0572a481aa9e5ccf95eeaa8968b9f84c7)]*
- Fix typo *[commit by [@brachy84](https://github.com/brachy84) in [4891763](https://github.com/CleanroomMC/GroovyScript/commit/4891763a65eb45899ac623a509dbb7cf2fadd8f8)]*
- Fix botania lexicon not being added *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#184](https://github.com/CleanroomMC/GroovyScript/pull/184)]*
- Fix #182 (fluid consumption chance for fluid to item recipe) *[commit by [@brachy84](https://github.com/brachy84) in [d43f8e1](https://github.com/CleanroomMC/GroovyScript/commit/d43f8e12ae8e2174faa12734ff09e1d5d573c08f), issue by [@EdwinYoungSteve](https://github.com/EdwinYoungSteve)]*
- Fix crash with class scripts *[commit by [@brachy84](https://github.com/brachy84) in [75fe7de](https://github.com/CleanroomMC/GroovyScript/commit/75fe7def6ee34473cfebc742f9232e5c4eb4f20d)]*

### Other

- Bump version to 1.1.1 *[commit by [@brachy84](https://github.com/brachy84) in [9f32217](https://github.com/CleanroomMC/GroovyScript/commit/9f32217b9725a29034b8fb91195b5930117068a1)]*
- Cleanup ItemStackMixin & add transformer helpers *[commit by [@brachy84](https://github.com/brachy84) in [6d63e46](https://github.com/CleanroomMC/GroovyScript/commit/6d63e460a585186b5c84844e1bdad5791320a8c1)]*
- Change from mixin GuiScreen to listen to ClientChatEvent *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#187](https://github.com/CleanroomMC/GroovyScript/pull/187)]*
- Add Immersive Petroleum compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#171](https://github.com/CleanroomMC/GroovyScript/pull/171)]*
- Add PneumaticCraft: Repressurized compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#162](https://github.com/CleanroomMC/GroovyScript/pull/162)]*
- Format & update ec4 & prodigytech compat *[commit by [@brachy84](https://github.com/brachy84) in [2288d65](https://github.com/CleanroomMC/GroovyScript/commit/2288d65f5e6a4fd1009e84fa46dec1b5b45d119d)]*
- Add EssentialCraft 4 compatibility *[PR by [@Wizzerinus](https://github.com/Wizzerinus) in [#176](https://github.com/CleanroomMC/GroovyScript/pull/176)]*
- Add ProdigyTech compatibility *[PR by [@Wizzerinus](https://github.com/Wizzerinus) in [#173](https://github.com/CleanroomMC/GroovyScript/pull/173)]*
- No arg mapper returns default value *[commit by [@brachy84](https://github.com/brachy84) in [54af456](https://github.com/CleanroomMC/GroovyScript/commit/54af45600c3172068ad22e495c047325da11eb9b)]*
- Add ProjectE compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#163](https://github.com/CleanroomMC/GroovyScript/pull/163)]*
- Add allowedSoils for Flower Generation *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#185](https://github.com/CleanroomMC/GroovyScript/pull/185)]*
- Adjust script preRun method *[commit by [@brachy84](https://github.com/brachy84) in [f44b4d9](https://github.com/CleanroomMC/GroovyScript/commit/f44b4d9080cd12e63cbe4e59dbe561345ad828b5)]*
- Add load stage field to ScriptRunEvent *[commit by [@brachy84](https://github.com/brachy84) in [38e2045](https://github.com/CleanroomMC/GroovyScript/commit/38e20457d1d7e3bfe84f045cc107470e4582459f)]*
- Make load stage an enum *[commit by [@brachy84](https://github.com/brachy84) in [c3cf81f](https://github.com/CleanroomMC/GroovyScript/commit/c3cf81ffc43df01c39ce9804de1058c9578ecf39)]*
- Change MetaClassImpl asm to mixin & fix binding not found in class scripts *[commit by [@brachy84](https://github.com/brachy84) in [7ec7ebc](https://github.com/CleanroomMC/GroovyScript/commit/7ec7ebc4c3cb2edf6aa63850ad77ec9e1f0642ec)]*

### First-time Contributors

- **[@Wizzerinus](https://github.com/Wizzerinus) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.1.0-hotfix1...v1.1.1

## v1.1.0-hotfix1 - 2024-06-17

### Bug Fix

- Fix backwards compat *[commit by [@brachy84](https://github.com/brachy84) in [790001b](https://github.com/CleanroomMC/GroovyScript/commit/790001beb4a65b1c34cf3388e286f7a81e620322)]*

### Other

- Bump version to 1.1.0-hotfix1 *[commit by [@brachy84](https://github.com/brachy84) in [ccdfe2e](https://github.com/CleanroomMC/GroovyScript/commit/ccdfe2e5cfbe01ca041e3bbab282c9f91ab3a7be)]*
- Update buildscript *[commit by [@brachy84](https://github.com/brachy84) in [1543901](https://github.com/CleanroomMC/GroovyScript/commit/1543901305d47f7de211010b5bfdae9b7b61e03a)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.1.0...v1.1.0-hotfix1

## v1.1.0 - 2024-06-16

### Bug Fix

- Fix #166 *[commit by [@brachy84](https://github.com/brachy84) in [2a2675e](https://github.com/CleanroomMC/GroovyScript/commit/2a2675e6f7cc2a0a92d8f7359024807324cb326d), issue by [@zfms4188](https://github.com/zfms4188)]*

### Other

- Bump version to 1.1.0 *[commit by [@brachy84](https://github.com/brachy84) in [8b14b61](https://github.com/CleanroomMC/GroovyScript/commit/8b14b61115e5923a4cb00dec8f76cc471877cb3b)]*
- Fix for ls not suggesting items from supers and interaces *[PR by [@zznty](https://github.com/zznty) in [#180](https://github.com/CleanroomMC/GroovyScript/pull/180)]*
- Minor Cleanup of IDE warnings, also small bugfixes *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#179](https://github.com/CleanroomMC/GroovyScript/pull/179)]*
- Add LazyAE2 compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#168](https://github.com/CleanroomMC/GroovyScript/pull/168)]*
- Immersive Engineering Crusher Recipe Secondary Output *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#169](https://github.com/CleanroomMC/GroovyScript/pull/169)]*
    *[Fixes issue #167 by [@Invadermonky](https://github.com/Invadermonky)]*
- Add Industrial Foregoing compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#159](https://github.com/CleanroomMC/GroovyScript/pull/159)]*
- More validation of documenting annotations *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#165](https://github.com/CleanroomMC/GroovyScript/pull/165)]*
- Stuff *[PR by [@brachy84](https://github.com/brachy84) in [#178](https://github.com/CleanroomMC/GroovyScript/pull/178)]*
- GameObjectHandler enhancement *[PR by [@brachy84](https://github.com/brachy84) in [#156](https://github.com/CleanroomMC/GroovyScript/pull/156)]*

### First-time Contributors

- **[@zznty](https://github.com/zznty) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.0.2...v1.1.0

## v1.0.2 - 2024-06-09

### Bug Fix

- Fix server crash with creative tabs goh *[commit by [@brachy84](https://github.com/brachy84) in [9f793ff](https://github.com/CleanroomMC/GroovyScript/commit/9f793ffa7d9ec64e7e66b1cc39a00a99c042347f)]*
- Fix mekanism custom infusion texture *[commit by [@brachy84](https://github.com/brachy84) in [a6b5138](https://github.com/CleanroomMC/GroovyScript/commit/a6b5138c8f029800ae886e0f8a7160ebcf49d961)]*
- Fix GroovyFile closures *[commit by [@brachy84](https://github.com/brachy84) in [bc14da0](https://github.com/CleanroomMC/GroovyScript/commit/bc14da02d840e1833b41e851689f3d0169d6dd6e)]*

### Other

- Bump version to 1.0.2 *[commit by [@brachy84](https://github.com/brachy84) in [99f3c60](https://github.com/CleanroomMC/GroovyScript/commit/99f3c608552d7467ba5660001d01b702cbe966ea)]*
- Tinkers' Construct Documentation *[PR by [@Testure](https://github.com/Testure) in [#157](https://github.com/CleanroomMC/GroovyScript/pull/157)]*
- Update groovy to 4.0.21 *[commit by [@brachy84](https://github.com/brachy84) in [448435f](https://github.com/CleanroomMC/GroovyScript/commit/448435f930e0f50e7b1791265f17fedfca748ce9)]*
- Rename te mode goh to compactorMode *[commit by [@brachy84](https://github.com/brachy84) in [ec4b87b](https://github.com/CleanroomMC/GroovyScript/commit/ec4b87b7e42eb1b1a7f41be02ea69e85b989b57b)]*
- Add Thermal Expansion compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#152](https://github.com/CleanroomMC/GroovyScript/pull/152)]*
- Make MethodDescription#description check for a global fallback *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#158](https://github.com/CleanroomMC/GroovyScript/pull/158)]*
- Sort correctly *[commit by [@brachy84](https://github.com/brachy84) in [4475130](https://github.com/CleanroomMC/GroovyScript/commit/4475130229f84b95a11ee2e3a709975f12f8ccc6)]*
- Shorten dependencies and make it cleaner *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#154](https://github.com/CleanroomMC/GroovyScript/pull/154)]*
- Add Nature's Aura compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#147](https://github.com/CleanroomMC/GroovyScript/pull/147)]*
- Add Rustic compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#146](https://github.com/CleanroomMC/GroovyScript/pull/146)]*
- Create AbstractCraftingRecipeBuilder *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#155](https://github.com/CleanroomMC/GroovyScript/pull/155)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.0.1...v1.0.2

## v1.0.1 - 2024-03-29

### Bug Fix

- Fix example *[commit by [@brachy84](https://github.com/brachy84) in [4e3427f](https://github.com/CleanroomMC/GroovyScript/commit/4e3427f54d8d206a953faa1c55438ba762375b60)]*
- Fix up docgen for new compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#148](https://github.com/CleanroomMC/GroovyScript/pull/148)]*
- Fix error when groovy path contains space *[commit by [@brachy84](https://github.com/brachy84) in [f77ebee](https://github.com/CleanroomMC/GroovyScript/commit/f77ebeeb81c92c85add4f61452e07f4c89a61d38)]*

### Other

- Bump version to 1.0.1 *[commit by [@brachy84](https://github.com/brachy84) in [5bfc21d](https://github.com/CleanroomMC/GroovyScript/commit/5bfc21d125cb7cd1848abb12d9ac684959d47d62)]*
- Closure improvements *[PR by [@brachy84](https://github.com/brachy84) in [#151](https://github.com/CleanroomMC/GroovyScript/pull/151)]*
- File blocking refactor *[PR by [@brachy84](https://github.com/brachy84) in [#150](https://github.com/CleanroomMC/GroovyScript/pull/150)]*
- Skill issue *[commit by [@brachy84](https://github.com/brachy84) in [3317873](https://github.com/CleanroomMC/GroovyScript/commit/3317873645cf2f6ae994ee5c6704235ba6211653)]*
- Update wiki link *[commit by [@brachy84](https://github.com/brachy84) in [e76d301](https://github.com/CleanroomMC/GroovyScript/commit/e76d301afe38b9201784404a273ce93001cfe34b)]*
- Arcane archives *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#145](https://github.com/CleanroomMC/GroovyScript/pull/145)]*
- More event listener overloads *[commit by [@brachy84](https://github.com/brachy84) in [0069733](https://github.com/CleanroomMC/GroovyScript/commit/00697331f81309de53a27aafda0d3ae07cda7b55)]*
- Remove deprecated methods *[commit by [@brachy84](https://github.com/brachy84) in [d8ed58a](https://github.com/CleanroomMC/GroovyScript/commit/d8ed58a70e3cd60fd8981993a63968ba79a36d25)]*
- External compat fixes *[commit by [@brachy84](https://github.com/brachy84) in [7861398](https://github.com/CleanroomMC/GroovyScript/commit/78613985f00c97cacd002f8d0f2a509d2f56697a)]*
- File blocking fixes *[commit by [@brachy84](https://github.com/brachy84) in [b539843](https://github.com/CleanroomMC/GroovyScript/commit/b5398435f8c33e9e67aea483d4267120d198f801)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v1.0.0...v1.0.1

## v1.0.0 - 2024-03-25

> [!IMPORTANT]
> This is a new major version (v0.x → v1.x).

### Bug Fix

- Fix logging script running *[commit by [@brachy84](https://github.com/brachy84) in [0917c7d](https://github.com/CleanroomMC/GroovyScript/commit/0917c7d8b9bba2760b7f07fd7e3c3b1046dbb99a)]*
- Fix script source name *[commit by [@brachy84](https://github.com/brachy84) in [dc447f9](https://github.com/CleanroomMC/GroovyScript/commit/dc447f9bcedffbe8fdcc7371d1a94fc31b333468)]*
- Fix CME when removing all for Inscriber and Grinder *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#143](https://github.com/CleanroomMC/GroovyScript/pull/143)]*
- Fix ccl issue *[commit by [@brachy84](https://github.com/brachy84) in [99f2615](https://github.com/CleanroomMC/GroovyScript/commit/99f2615eb0a1b126b9dc36f9f9e26ff8a86f3797)]*
- Fix weird roots crash when roots is not installed *[commit by [@brachy84](https://github.com/brachy84) in [2025e7b](https://github.com/CleanroomMC/GroovyScript/commit/2025e7b0678f6896901b7bdf766273ae8cd40ca3)]*
- Fix *[commit by [@brachy84](https://github.com/brachy84) in [bdbdd02](https://github.com/CleanroomMC/GroovyScript/commit/bdbdd021f82961782a2829fd9d0f68f7ea980fc0)]*

### Other

- Bump version to 1.0.0 *[commit by [@brachy84](https://github.com/brachy84) in [34fdf12](https://github.com/CleanroomMC/GroovyScript/commit/34fdf12f5f70d2fb6ce7d519b71169c582c74b87)]*
- Redirect file ctor *[commit by [@brachy84](https://github.com/brachy84) in [3a24a12](https://github.com/CleanroomMC/GroovyScript/commit/3a24a12be16bda803d237da54136ccb73981f753)]*
- Create NamedRegistry, move some logic to be INamed-based *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#144](https://github.com/CleanroomMC/GroovyScript/pull/144)]*
- Block file access outside instance dir *[PR by [@brachy84](https://github.com/brachy84) in [#141](https://github.com/CleanroomMC/GroovyScript/pull/141)]*
- Add Draconicevolution energy core block compat *[PR by [@brachy84](https://github.com/brachy84), Co-authored-by: Waiting Idly

reviews & config, Waiting Idly in [#135](https://github.com/CleanroomMC/GroovyScript/pull/135)]*
- Better JEI compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#142](https://github.com/CleanroomMC/GroovyScript/pull/142)]*
- Add Extra Utilities 2 compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#129](https://github.com/CleanroomMC/GroovyScript/pull/129)]*
- Add Calculator compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#134](https://github.com/CleanroomMC/GroovyScript/pull/134)]*
- Add VitePress generation option, set as default *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#140](https://github.com/CleanroomMC/GroovyScript/pull/140)]*
- Cache compiled scripts *[PR by [@brachy84](https://github.com/brachy84) in [#137](https://github.com/CleanroomMC/GroovyScript/pull/137)]*
- Language Server & VSC extension *[PR by [@brachy84](https://github.com/brachy84) in [#139](https://github.com/CleanroomMC/GroovyScript/pull/139)]*
- Update examples scripts *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#138](https://github.com/CleanroomMC/GroovyScript/pull/138)]*
- Add Alchemistry compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#133](https://github.com/CleanroomMC/GroovyScript/pull/133)]*
- Add Better With Mods compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#131](https://github.com/CleanroomMC/GroovyScript/pull/131)]*
- Aether Legacy Support *[PR by [@mcadventurecity](https://github.com/mcadventurecity) in [#126](https://github.com/CleanroomMC/GroovyScript/pull/126)]*
- /grs *[commit by [@brachy84](https://github.com/brachy84) in [af72dac](https://github.com/CleanroomMC/GroovyScript/commit/af72dac6c19d956192100be2b52b4173dfc0d5fc)]*

### First-time Contributors

- **[@mcadventurecity](https://github.com/mcadventurecity) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.8.0...v1.0.0

## v0.8.0 - 2024-02-19

### Bug Fix

- Fix errors not printing on login *[commit by [@brachy84](https://github.com/brachy84) in [111431d](https://github.com/CleanroomMC/GroovyScript/commit/111431d5c4519e483a6c79ea618c4f40caba0515)]*
- Fix examples folder *[commit by [@brachy84](https://github.com/brachy84) in [ee08c88](https://github.com/CleanroomMC/GroovyScript/commit/ee08c880fbe5d607a343a8ced805d512285ed520)]*
- Fix log level typo *[commit by [@brachy84](https://github.com/brachy84) in [32f8137](https://github.com/CleanroomMC/GroovyScript/commit/32f81378e3bb46d358dc850ed17151b76ed01244)]*
- Fix modrinth release 2 *[commit by [@brachy84](https://github.com/brachy84) in [1faf1e8](https://github.com/CleanroomMC/GroovyScript/commit/1faf1e8d6d9ed8fb66e4b7e6c5a8d2708353b10c)]*
- Fix modrinth release *[commit by [@brachy84](https://github.com/brachy84) in [aa307d7](https://github.com/CleanroomMC/GroovyScript/commit/aa307d70391b44ef7da99aafd1b455b0ec123535)]*

### Other

- Bump version to 0.8.0 *[commit by [@brachy84](https://github.com/brachy84) in [d6c562b](https://github.com/CleanroomMC/GroovyScript/commit/d6c562b3ea4290cf3614109e07d4d0fcb0160037)]*
- Format curse deps *[commit by [@brachy84](https://github.com/brachy84) in [f3d139e](https://github.com/CleanroomMC/GroovyScript/commit/f3d139ee37a66bd211553f845b956e089b1c1011)]*
- Obeying Intellij's linter thingy *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#128](https://github.com/CleanroomMC/GroovyScript/pull/128)]*
- Add isEnabled to IScriptReloadable, clarifying some NPE errors *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#127](https://github.com/CleanroomMC/GroovyScript/pull/127)]*
    *[Fixes issue #125 by [@MasterEnderman](https://github.com/MasterEnderman)]*
- Add Pyrotech support *[PR by [@Supernoobv](https://github.com/Supernoobv) in [#122](https://github.com/CleanroomMC/GroovyScript/pull/122)]*
- Make crafting use wrapper *[commit by [@brachy84](https://github.com/brachy84) in [7b66813](https://github.com/CleanroomMC/GroovyScript/commit/7b66813c2e3c8b2fe0db5638b1bb5f98c51edce2)]*
- Wrapper helper for forge registries *[commit by [@brachy84](https://github.com/brachy84) in [85c9194](https://github.com/CleanroomMC/GroovyScript/commit/85c91943c821173c5b1dccbc274992f99f49cae2)]*
- Integrated Documentation *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#97](https://github.com/CleanroomMC/GroovyScript/pull/97)]*
- Clean up *[commit by [@brachy84](https://github.com/brachy84) in [92687f6](https://github.com/CleanroomMC/GroovyScript/commit/92687f689ba9cd0c5a79e702264086697f850755)]*
- Fix GS Reload Resetting Hidden HEI Ingredients *[PR by [@IntegerLimit](https://github.com/IntegerLimit) in [#121](https://github.com/CleanroomMC/GroovyScript/pull/121)]*
- Support other file endings *[commit by [@brachy84](https://github.com/brachy84) in [dc875b7](https://github.com/CleanroomMC/GroovyScript/commit/dc875b76ed8aae2476d9edf9e8640b34ca1c2c7c)]*
- Logging line numbers when in debug mode *[PR by [@Rongmario](https://github.com/Rongmario) in [#117](https://github.com/CleanroomMC/GroovyScript/pull/117)]*
- Add item translation key to /gs hand *[commit by [@brachy84](https://github.com/brachy84) in [cc83386](https://github.com/CleanroomMC/GroovyScript/commit/cc8338684574eadbf4b6b6ee5ba3d955762f6020)]*
- Add api method to register events manually *[commit by [@brachy84](https://github.com/brachy84) in [52d66d1](https://github.com/CleanroomMC/GroovyScript/commit/52d66d10588682a2781fbc84b306eaeabe9ebf62)]*
- Try cursed comparison operators and fix in operator *[commit by [@brachy84](https://github.com/brachy84) in [1b299a9](https://github.com/CleanroomMC/GroovyScript/commit/1b299a939290d267bd329cd465734a8d2fc16dc6)]*
- Create zh_cn.lang *[PR by [@mczph](https://github.com/mczph) in [#113](https://github.com/CleanroomMC/GroovyScript/pull/113)]*
- Set compiler configuration's source encoding to UTF-8 explicitly *[PR by [@Rongmario](https://github.com/Rongmario) in [#116](https://github.com/CleanroomMC/GroovyScript/pull/116)]*
- Fixes #84 + Fixes #110 *[PR by [@Rongmario](https://github.com/Rongmario) in [#111](https://github.com/CleanroomMC/GroovyScript/pull/111), issue by [@ferreiraalex](https://github.com/ferreiraalex), [@Biviho](https://github.com/Biviho)]*
- Get enderio & codechickenlib from gtceu maven *[commit by [@brachy84](https://github.com/brachy84) in [7f0ef0e](https://github.com/CleanroomMC/GroovyScript/commit/7f0ef0e3b9ff211806b65921f7611d6c3b9454f2)]*
- Update buildscript *[commit by [@brachy84](https://github.com/brachy84) in [1e8f0a6](https://github.com/CleanroomMC/GroovyScript/commit/1e8f0a6d466a91ff024272e2dd4e7574a09b6c1a)]*
- :skull: *[commit by [@brachy84](https://github.com/brachy84) in [6abe687](https://github.com/CleanroomMC/GroovyScript/commit/6abe68774b9532d1857bd3942f90ab8d915c3e8f)]*

### First-time Contributors

- **[@Supernoobv](https://github.com/Supernoobv) made their first contribution!**
- **[@mczph](https://github.com/mczph) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.7.3...v0.8.0

## v0.7.3 - 2023-12-29

### Bug Fix

- Fix stuff *[commit by [@brachy84](https://github.com/brachy84) in [d385479](https://github.com/CleanroomMC/GroovyScript/commit/d385479851144d15eae344482ec16f7174e82929)]*
- Fix exception logging *[commit by [@brachy84](https://github.com/brachy84) in [5d30f2b](https://github.com/CleanroomMC/GroovyScript/commit/5d30f2b2e4c1de8ae933a548f1b0fa9749b2672e)]*

### Testing

- Test better dep parsing *[commit by [@brachy84](https://github.com/brachy84) in [26ee5f1](https://github.com/CleanroomMC/GroovyScript/commit/26ee5f150a0d173f89a3eacb56db3351a5ce31a6)]*

### Other

- Bump version to 0.7.3 *[commit by [@brachy84](https://github.com/brachy84) in [decc137](https://github.com/CleanroomMC/GroovyScript/commit/decc137579f3617a819476b9c5e14a97712edefd)]*
- Migrate to gtceu buildscripts *[commit by [@brachy84](https://github.com/brachy84) in [04258b2](https://github.com/CleanroomMC/GroovyScript/commit/04258b226dc1a7dd6cf2f90f14b2ad1bf437f419)]*
- Allow overriding of mod containers *[commit by [@brachy84](https://github.com/brachy84) in [e00b08c](https://github.com/CleanroomMC/GroovyScript/commit/e00b08c003c9d789c9ee9e14ba5a9f5f791447d7)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.7.2...v0.7.3

## v0.7.2 - 2023-12-16

### Bug Fix

- Fix file name *[commit by [@brachy84](https://github.com/brachy84) in [313d9f5](https://github.com/CleanroomMC/GroovyScript/commit/313d9f559fdb5792aef93dddbbb6229778532f68)]*
- Fix npe for unknown reasons *[commit by [@brachy84](https://github.com/brachy84) in [0bdccde](https://github.com/CleanroomMC/GroovyScript/commit/0bdccdea76fde6b77797d31a470b1df46f24a2c9)]*
- Fix changelog fetching *[commit by [@brachy84](https://github.com/brachy84) in [df8f1fc](https://github.com/CleanroomMC/GroovyScript/commit/df8f1fc34a66c10ffadf43837114adbc45da8954)]*

### Other

- Bump version to 0.7.2 *[commit by [@brachy84](https://github.com/brachy84) in [30d6b56](https://github.com/CleanroomMC/GroovyScript/commit/30d6b56cb46b9a68505253891356f03b92cd1314)]*
- Fix potential NPE from null EntityPlayer passed through CraftingInfo *[PR by [@Rongmario](https://github.com/Rongmario) in [#108](https://github.com/CleanroomMC/GroovyScript/pull/108)]*
- Fix the reload from crashing when JEI isn't in the environment *[PR by [@Rongmario](https://github.com/Rongmario) in [#107](https://github.com/CleanroomMC/GroovyScript/pull/107)]*
- Fixes #104 *[PR by [@Rongmario](https://github.com/Rongmario) in [#106](https://github.com/CleanroomMC/GroovyScript/pull/106), issue by [@Saereth](https://github.com/Saereth)]*
- Handle groovy's uncaught exceptions and throwables accordingly *[PR by [@Rongmario](https://github.com/Rongmario) in [#105](https://github.com/CleanroomMC/GroovyScript/pull/105)]*
- Remove ut dep declaration *[commit by [@brachy84](https://github.com/brachy84) in [15b6b48](https://github.com/CleanroomMC/GroovyScript/commit/15b6b4822b420844a6d1cf3890418733858d00a4)]*
- Check if recipe with name exists *[commit by [@brachy84](https://github.com/brachy84) in [fe40e46](https://github.com/CleanroomMC/GroovyScript/commit/fe40e46df038923e61a09a563d3ac181b004ef93)]*
- Try publishing *[commit by [@brachy84](https://github.com/brachy84) in [38093e3](https://github.com/CleanroomMC/GroovyScript/commit/38093e3439f1c224a17a96c3079f49faf8b0836d)]*
- Try fix link *[commit by [@brachy84](https://github.com/brachy84) in [808bc20](https://github.com/CleanroomMC/GroovyScript/commit/808bc20a2116dd587ee69e01739b2488ae78d427)]*
- Maybe this time? *[commit by [@brachy84](https://github.com/brachy84) in [dc868b2](https://github.com/CleanroomMC/GroovyScript/commit/dc868b29753d31c74f905d8bae9d369c6f8f5ca7)]*
- This time it will work for sure *[commit by [@brachy84](https://github.com/brachy84) in [208ace0](https://github.com/CleanroomMC/GroovyScript/commit/208ace0ace40e10ba5959a32d89ffe0d1580134d)]*
- Try fix gha 2 *[commit by [@brachy84](https://github.com/brachy84) in [798456a](https://github.com/CleanroomMC/GroovyScript/commit/798456a5f07bfd0999257c2d601a8d76085ff7cb)]*
- Try fix gha *[commit by [@brachy84](https://github.com/brachy84) in [25ca63e](https://github.com/CleanroomMC/GroovyScript/commit/25ca63e177a335a6ed09a7ab45f72b918507ae01)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.7.1...v0.7.2

## v0.7.1 - 2023-12-08

### Bug Fix

- Fix path *[commit by [@brachy84](https://github.com/brachy84) in [39eb0e8](https://github.com/CleanroomMC/GroovyScript/commit/39eb0e8a378418995c51d017b9250b37cf09dd11)]*
- Fix botania crash *[commit by [@brachy84](https://github.com/brachy84) in [7af7b05](https://github.com/CleanroomMC/GroovyScript/commit/7af7b056831dadf93353ec6fdc9f2b7894deb67b)]*
- Fix server startup crashes *[commit by [@brachy84](https://github.com/brachy84) in [d7ba5a8](https://github.com/CleanroomMC/GroovyScript/commit/d7ba5a8ccf0fa01e6dc9bdeece17d3e429bb3f32)]*

### Other

- Bump version to 0.7.1 *[commit by [@brachy84](https://github.com/brachy84) in [0852d75](https://github.com/CleanroomMC/GroovyScript/commit/0852d759bfb70c12402ca97d72af40939e53b89f)]*
- Try new gha *[commit by [@brachy84](https://github.com/brachy84) in [0c3aaf1](https://github.com/CleanroomMC/GroovyScript/commit/0c3aaf1cfa8dea90f8f4b915033e718b32869a36)]*
- Lootscript fixes *[PR by [@brachy84](https://github.com/brachy84) in [#103](https://github.com/CleanroomMC/GroovyScript/pull/103)]*
- Set active mod container to the script mod during script running *[commit by [@brachy84](https://github.com/brachy84) in [6592983](https://github.com/CleanroomMC/GroovyScript/commit/6592983be2bbbab916fd80e9d8e08b1ed7be1572)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.7.0...v0.7.1

## v0.7.0 - 2023-11-27

### Bug Fix

- Fix check syntax *[commit by [@brachy84](https://github.com/brachy84) in [71367c5](https://github.com/CleanroomMC/GroovyScript/commit/71367c57a31ce1be550209cebe995d32de5cb4f8)]*

### Refactor

- Refactor bracket handler to game object handler *[commit by [@brachy84](https://github.com/brachy84) in [9e44a6b](https://github.com/CleanroomMC/GroovyScript/commit/9e44a6bb2a98da39fd906be2f850c8af5883aec2)]*

### Other

- Bump version to 0.7.0 *[commit by [@brachy84](https://github.com/brachy84) in [968944c](https://github.com/CleanroomMC/GroovyScript/commit/968944c3f3eab6e349733ac609151c78dc23af15)]*
- Packmode *[PR by [@brachy84](https://github.com/brachy84) in [#98](https://github.com/CleanroomMC/GroovyScript/pull/98)]*
- Lootscript *[PR by [@Wong-Innovations](https://github.com/Wong-Innovations) in [#95](https://github.com/CleanroomMC/GroovyScript/pull/95)]*
- Fluids *[PR by [@brachy84](https://github.com/brachy84) in [#94](https://github.com/CleanroomMC/GroovyScript/pull/94)]*
- Catch listener exceptions *[PR by [@brachy84](https://github.com/brachy84) in [#92](https://github.com/CleanroomMC/GroovyScript/pull/92)]*
- External compat rewrite *[PR by [@brachy84](https://github.com/brachy84) in [#93](https://github.com/CleanroomMC/GroovyScript/pull/93)]*
- Remove ic2 maven *[commit by [@brachy84](https://github.com/brachy84) in [4d07749](https://github.com/CleanroomMC/GroovyScript/commit/4d077499f05dd81c8a8cf53d1d8d87a3dce02d99)]*
- Add warning screen *[commit by [@brachy84](https://github.com/brachy84) in [59b8a19](https://github.com/CleanroomMC/GroovyScript/commit/59b8a19cd1fd9e64c83677066bc98a753779ff74)]*
- Remove deprecated energy recipe builder *[commit by [@brachy84](https://github.com/brachy84) in [e3422e2](https://github.com/CleanroomMC/GroovyScript/commit/e3422e2f6e3046ff816e5f89e8d1c562bcbfe611)]*
- Start tic examples *[commit by [@brachy84](https://github.com/brachy84) in [3ab0ea5](https://github.com/CleanroomMC/GroovyScript/commit/3ab0ea5b7cc223362687d298525c2bc762cc5564)]*
- Use Forestry via CurseMaven instead *[commit by [@Rongmario](https://github.com/Rongmario) in [d5c76c0](https://github.com/CleanroomMC/GroovyScript/commit/d5c76c0234703c6dd8b354d27e97141c142f04e4)]*
- Register biome and villager profession bracket handlers *[PR by [@jbredwards](https://github.com/jbredwards) in [#88](https://github.com/CleanroomMC/GroovyScript/pull/88)]*

### First-time Contributors

- **[@jbredwards](https://github.com/jbredwards) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.6.4...v0.7.0

## v0.6.4 - 2023-09-12

### Bug Fix

- Fix crash *[commit by [@brachy84](https://github.com/brachy84) in [64a6559](https://github.com/CleanroomMC/GroovyScript/commit/64a655952a70436fe0d5a2e64abd2372b3c3aa68)]*

### Other

- Bump version to 0.6.4 *[commit by [@brachy84](https://github.com/brachy84) in [72505ad](https://github.com/CleanroomMC/GroovyScript/commit/72505ad31ee5f1ec4a5d81bc333ca3a5909c942b)]*
- Java8 mixin is still needed *[commit by [@brachy84](https://github.com/brachy84) in [14b36a0](https://github.com/CleanroomMC/GroovyScript/commit/14b36a068cbe0068e6a6bf86a51fba47f0347c94)]*
- Make entity mixin an accessor *[commit by [@brachy84](https://github.com/brachy84) in [2a16eb9](https://github.com/CleanroomMC/GroovyScript/commit/2a16eb9f4f41a555b9b5bdd5595aab10f6c55762)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.6.3...v0.6.4

## v0.6.3 - 2023-09-01

### Other

- Bump version to 0.6.3 *[commit by [@brachy84](https://github.com/brachy84) in [b2502fd](https://github.com/CleanroomMC/GroovyScript/commit/b2502fd96948b511a8ad35aa6a4aac8b6feff304)]*
- Preprocessors *[PR by [@brachy84](https://github.com/brachy84) in [#86](https://github.com/CleanroomMC/GroovyScript/pull/86)]*
- In world crafting *[PR by [@brachy84](https://github.com/brachy84) in [#83](https://github.com/CleanroomMC/GroovyScript/pull/83)]*
- Make side annotations work in scripts *[commit by [@brachy84](https://github.com/brachy84) in [e3e24ff](https://github.com/CleanroomMC/GroovyScript/commit/e3e24ff0a12020c2905a92e1ecf87d5d8249752d)]*
- Fixes #85 *[commit by [@Rongmario](https://github.com/Rongmario) in [28cc496](https://github.com/CleanroomMC/GroovyScript/commit/28cc496bfcf667f171af94ecbb3996037fe4d602), issue by [@AmalaNever](https://github.com/AmalaNever)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.6.2...v0.6.3

## v0.6.2 - 2023-08-19

### Bug Fix

- Fix mixin issue *[commit by [@brachy84](https://github.com/brachy84) in [3a85e00](https://github.com/CleanroomMC/GroovyScript/commit/3a85e00c111dd00cbe9d43644da54e039c1c92d8)]*

### Other

- Bump version to 0.6.2 *[commit by [@brachy84](https://github.com/brachy84) in [d0e2050](https://github.com/CleanroomMC/GroovyScript/commit/d0e205033f155d9532195e575a68e36ae111af83)]*
- Upgrade groovy 4.0.8 -> 4.0.13 again *[commit by [@brachy84](https://github.com/brachy84) in [07370ad](https://github.com/CleanroomMC/GroovyScript/commit/07370add6cce1b14bcdb1c484e01d50f7be0bfc3)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.6.1...v0.6.2

## v0.6.1 - 2023-08-10

### Other

- Bump version to 0.6.1 *[commit by [@brachy84](https://github.com/brachy84) in [0986e52](https://github.com/CleanroomMC/GroovyScript/commit/0986e5267b7a9a7f1e2b3cf197dff1275bf8f877)]*
- Cleanup loot fix *[commit by [@brachy84](https://github.com/brachy84) in [2f65e05](https://github.com/CleanroomMC/GroovyScript/commit/2f65e053118d7fb3980836203115dd73f9c9a6bb)]*
- Downgrade groovy 4.0.13 -> 4.0.8 *[commit by [@brachy84](https://github.com/brachy84) in [a32ba91](https://github.com/CleanroomMC/GroovyScript/commit/a32ba91dc4e849a08610ee4b440dc8ba7799659f)]*
- Try fix loot crash 2 *[commit by [@brachy84](https://github.com/brachy84) in [795115f](https://github.com/CleanroomMC/GroovyScript/commit/795115f44c0185a0359e1a471e721f9e31391f0e)]*
- Try fix loot crash *[commit by [@brachy84](https://github.com/brachy84) in [bf81711](https://github.com/CleanroomMC/GroovyScript/commit/bf817119b76a643ab8971d936dabb3a6d6c7c82a)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.6.0...v0.6.1

## v0.6.0 - 2023-08-07

### Other

- Bump version to 0.6.0 *[commit by [@brachy84](https://github.com/brachy84) in [08c3eb0](https://github.com/CleanroomMC/GroovyScript/commit/08c3eb081fc80e7bfa3c2561bf706057b4784a77)]*
- Change release type input to choice in gha *[commit by [@brachy84](https://github.com/brachy84) in [24aa96c](https://github.com/CleanroomMC/GroovyScript/commit/24aa96c9c6cc640ab256322fcce6cb4e9749b3b9)]*
- Add new deps to auto publish gha *[commit by [@brachy84](https://github.com/brachy84) in [3aba65e](https://github.com/CleanroomMC/GroovyScript/commit/3aba65ed049606c0fab222d3f80fb8f6b69ca689)]*
- Move advancedmortars and avaritia examples *[commit by [@brachy84](https://github.com/brachy84) in [4bc26b0](https://github.com/CleanroomMC/GroovyScript/commit/4bc26b093206c4a3edc01def61a7d9a74ca05912)]*
- Avaritia compat *[PR by [@brachy84](https://github.com/brachy84) in [#68](https://github.com/CleanroomMC/GroovyScript/pull/68)]*
- Apply class transformers to classes loaded by groovy *[PR by [@brachy84](https://github.com/brachy84) in [#80](https://github.com/CleanroomMC/GroovyScript/pull/80)]*
- Add Advanced Mortars compat *[PR by [@juraj-hrivnak](https://github.com/juraj-hrivnak), brachy84 in [#79](https://github.com/CleanroomMC/GroovyScript/pull/79)]*
- Add Integrated Dynamics compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#65](https://github.com/CleanroomMC/GroovyScript/pull/65)]*
- Add AE2 compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#71](https://github.com/CleanroomMC/GroovyScript/pull/71)]*
- Add Woot compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#72](https://github.com/CleanroomMC/GroovyScript/pull/72)]*
- Add Inspirations compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#73](https://github.com/CleanroomMC/GroovyScript/pull/73)]*
- Add Compact Machines compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#74](https://github.com/CleanroomMC/GroovyScript/pull/74)]*
- Extra examples, a small PR with minor changes *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#81](https://github.com/CleanroomMC/GroovyScript/pull/81)]*
- Add a varargs variant for yeeting items in JEI *[PR by [@Testure](https://github.com/Testure) in [#70](https://github.com/CleanroomMC/GroovyScript/pull/70)]*

### First-time Contributors

- **[@juraj-hrivnak](https://github.com/juraj-hrivnak) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.5.2...v0.6.0

## v0.5.2 - 2023-07-10

### Other

- Bump version to 0.5.2 *[commit by [@brachy84](https://github.com/brachy84) in [dfa568c](https://github.com/CleanroomMC/GroovyScript/commit/dfa568ce4d3320f6df7f5ce3aa96cf0578711860)]*
- Update deps *[commit by [@brachy84](https://github.com/brachy84) in [039ba44](https://github.com/CleanroomMC/GroovyScript/commit/039ba449d54667fd125c6103cc762950b8ed4d08)]*
- Define classes per load stage *[commit by [@brachy84](https://github.com/brachy84) in [44a773c](https://github.com/CleanroomMC/GroovyScript/commit/44a773ca6d19a91cbd43fca058481eccb0ab6498)]*
- Api for default imports *[commit by [@brachy84](https://github.com/brachy84) in [a50c51d](https://github.com/CleanroomMC/GroovyScript/commit/a50c51d7056e38587b758cd5e4e99a4d94e32f7b)]*
- Add init load stage *[commit by [@brachy84](https://github.com/brachy84) in [5a63996](https://github.com/CleanroomMC/GroovyScript/commit/5a63996f9b266aaf4eacc93e2ba70eb00ba2cc77)]*
- IsClient etc. works for singleplayer *[commit by [@brachy84](https://github.com/brachy84) in [524f561](https://github.com/CleanroomMC/GroovyScript/commit/524f5617a645a49b6b03012c0c18b8b046d46ab9)]*
- GHA Script *[PR by [@KorewaLidesu](https://github.com/KorewaLidesu) in [#69](https://github.com/CleanroomMC/GroovyScript/pull/69)]*
- Unban almost all of groovy + bonus: fix crash *[commit by [@brachy84](https://github.com/brachy84) in [0663128](https://github.com/CleanroomMC/GroovyScript/commit/06631281957f2ef30290250e653c53a282af54c3)]*

### First-time Contributors

- **[@KorewaLidesu](https://github.com/KorewaLidesu) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.5.1...v0.5.2

## v0.5.1 - 2023-06-26

### Bug Fix

- Fix enderio crash *[commit by [@brachy84](https://github.com/brachy84) in [1102601](https://github.com/CleanroomMC/GroovyScript/commit/1102601c8223f8c4719f25a879d809af3aadafaa)]*

### Other

- Bump version to 0.5.1 *[commit by [@brachy84](https://github.com/brachy84) in [8390e4a](https://github.com/CleanroomMC/GroovyScript/commit/8390e4a2bd8b599856445eef224823164fff0a85)]*
- Fix Roots mistakes *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#66](https://github.com/CleanroomMC/GroovyScript/pull/66)]*
- Add new mod compats to workflow *[commit by [@brachy84](https://github.com/brachy84) in [2a38a11](https://github.com/CleanroomMC/GroovyScript/commit/2a38a115249fd66b1380359ff4486b327f188523)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.5.0...v0.5.1

## v0.5.0 - 2023-06-25

### Bug Fix

- Fix loot mixin error *[commit by [@brachy84](https://github.com/brachy84) in [4b86a07](https://github.com/CleanroomMC/GroovyScript/commit/4b86a073c79605ce2230ceebafcdf1588415dd6d)]*

### Other

- Bump version to 0.5.0 *[commit by [@brachy84](https://github.com/brachy84) in [056e49a](https://github.com/CleanroomMC/GroovyScript/commit/056e49a8702a80d33d032843ed9ffb87fbae7dab)]*
- EvilCraft compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#58](https://github.com/CleanroomMC/GroovyScript/pull/58)]*
- Actually Additions compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#59](https://github.com/CleanroomMC/GroovyScript/pull/59)]*
- Chisel compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#61](https://github.com/CleanroomMC/GroovyScript/pull/61)]*
- Forestry support *[PR by [@Testure](https://github.com/Testure) in [#57](https://github.com/CleanroomMC/GroovyScript/pull/57)]*
- LootScript *[PR by [@Wong-Innovations](https://github.com/Wong-Innovations), brachy84, brachy84 in [#25](https://github.com/CleanroomMC/GroovyScript/pull/25)]*
- Minor Fixes *[PR by [@Testure](https://github.com/Testure) in [#62](https://github.com/CleanroomMC/GroovyScript/pull/62)]*
- Run PostInit scripts on LoadComplete *[PR by [@Testure](https://github.com/Testure) in [#63](https://github.com/CleanroomMC/GroovyScript/pull/63)]*
- Add String based alternatives to builders that use Aspects *[PR by [@Testure](https://github.com/Testure) in [#60](https://github.com/CleanroomMC/GroovyScript/pull/60)]*
- Botania Example Script *[PR by [@Testure](https://github.com/Testure) in [#56](https://github.com/CleanroomMC/GroovyScript/pull/56)]*
- Unban most of groovy. package und ban some shady groovy stuff *[commit by [@brachy84](https://github.com/brachy84) in [2642e92](https://github.com/CleanroomMC/GroovyScript/commit/2642e9207a936f8f7f865cd6c92c1521cda0f3a0)]*
- Add some logging helpers and improve stacktraces *[commit by [@brachy84](https://github.com/brachy84) in [9fdf725](https://github.com/CleanroomMC/GroovyScript/commit/9fdf72519c6435d8c4714f580a3d86201e2ed162)]*
- RFG 1.3.9 => 1.3.16 *[commit by [@Rongmario](https://github.com/Rongmario) in [1badcf4](https://github.com/CleanroomMC/GroovyScript/commit/1badcf49e6331c4c9c8550c0d94c17e9501d0f59)]*
- Blacklist Player internal methods *[commit by [@Rongmario](https://github.com/Rongmario) in [58068e8](https://github.com/CleanroomMC/GroovyScript/commit/58068e8fbe4322cfc8605974d935f4037fc6a979)]*
- Disable javadocs jar for now *[commit by [@Rongmario](https://github.com/Rongmario) in [57e40fd](https://github.com/CleanroomMC/GroovyScript/commit/57e40fdd8d6b29e3fedafbe66d3f42591e09f621)]*
- RFG tags, fix ThaumicJEI running without Thaumcraft *[commit by [@Rongmario](https://github.com/Rongmario) in [fedac69](https://github.com/CleanroomMC/GroovyScript/commit/fedac697cee87dd203a2aa290bb8b9b393104bd9)]*
- Migrate to RFG *[commit by [@Rongmario](https://github.com/Rongmario) in [11bddcd](https://github.com/CleanroomMC/GroovyScript/commit/11bddcd1ae1320ebfc6a480e3572bf1c1f0eda30)]*
- Botania + Roots (and libs) *[commit by [@Rongmario](https://github.com/Rongmario) in [a9f1c48](https://github.com/CleanroomMC/GroovyScript/commit/a9f1c484b65466ef8c1e014a47c5f93e75e90e79)]*
- Disable javadocs jar for now *[commit by [@Rongmario](https://github.com/Rongmario) in [18c6723](https://github.com/CleanroomMC/GroovyScript/commit/18c67232dc58804e1c228b6af491c9526092cd58)]*
- RFG tags, fix ThaumicJEI running without Thaumcraft *[commit by [@Rongmario](https://github.com/Rongmario) in [3de2ea0](https://github.com/CleanroomMC/GroovyScript/commit/3de2ea0fb2bff0f100af1f5e1d2a62b5e6cae64e)]*
- Migrate to RFG *[commit by [@Rongmario](https://github.com/Rongmario) in [aff9183](https://github.com/CleanroomMC/GroovyScript/commit/aff91831aa33cfbfa79b9ee2d75e8a7c3f47a6ff)]*
- Copy stacks *[commit by [@Rongmario](https://github.com/Rongmario) in [f9c5ac7](https://github.com/CleanroomMC/GroovyScript/commit/f9c5ac700364f41db7caab8dbcfac32e3415a4d0)]*
- Allow player starting items to be reloadable *[commit by [@Rongmario](https://github.com/Rongmario) in [c649694](https://github.com/CleanroomMC/GroovyScript/commit/c649694aaca81f22b276b87a972e7d3e6661a9e9)]*
- It ain't clean, but it still is cleaner than before *[commit by [@Rongmario](https://github.com/Rongmario) in [7a4d096](https://github.com/CleanroomMC/GroovyScript/commit/7a4d0966a3951dcb0bb3910c462a4b2c4ba90495)]*
- Allow closures for setting item rarities *[commit by [@Rongmario](https://github.com/Rongmario) in [88e2f45](https://github.com/CleanroomMC/GroovyScript/commit/88e2f45fcc375e503f5f8ce2d090e7577e537282)]*
- Item rarities *[commit by [@Rongmario](https://github.com/Rongmario) in [b318574](https://github.com/CleanroomMC/GroovyScript/commit/b318574f431d05b378c111c4ce4b5fc7f3bd6cc1)]*
- TextFormatting bracket handler *[commit by [@Rongmario](https://github.com/Rongmario) in [70df3bb](https://github.com/CleanroomMC/GroovyScript/commit/70df3bbdf828dbd9c12d300c39ad03da89acaf77)]*
- Stop firing AspectRegistryEvents *[commit by [@Rongmario](https://github.com/Rongmario) in [a1d5214](https://github.com/CleanroomMC/GroovyScript/commit/a1d52147b82dae2b1fa0460b1ae903032d462010)]*
- GetOreWeightNether for OrechidIgnem's removeByOutput *[commit by [@Rongmario](https://github.com/Rongmario) in [f457ced](https://github.com/CleanroomMC/GroovyScript/commit/f457ced37ca631bf977bb5069352c5981f992dde)]*
- Fix crafting page crash *[commit by [@Testure](https://github.com/Testure) in [ac36f57](https://github.com/CleanroomMC/GroovyScript/commit/ac36f57b11678962d91b89d2484484714e2d722e)]*
- Manually provide class for mini flower *[commit by [@Testure](https://github.com/Testure) in [6c2d122](https://github.com/CleanroomMC/GroovyScript/commit/6c2d122058bd33f9db94cf486e9bb15bbc68d2be)]*
- Use string for orechid recipe *[commit by [@Testure](https://github.com/Testure) in [7c715a9](https://github.com/CleanroomMC/GroovyScript/commit/7c715a95da1992b2f9e4d082840393f20a5b8fc6)]*
- Vazkii pls *[commit by [@Testure](https://github.com/Testure) in [9627691](https://github.com/CleanroomMC/GroovyScript/commit/9627691df84333ead254d349d5a3c61b9b268178)]*
- Allow changing entry knowledge type *[commit by [@Testure](https://github.com/Testure) in [c5ac25e](https://github.com/CleanroomMC/GroovyScript/commit/c5ac25ee9c95d9cdbfc92f0aa9cc49640d02be1b)]*
- Update gradle.properties *[commit by [@Testure](https://github.com/Testure) in [9e08b4d](https://github.com/CleanroomMC/GroovyScript/commit/9e08b4d2dfbe8e2972aaa68293ed2537714f5341)]*
- Initial support *[commit by [@Testure](https://github.com/Testure) in [ec5ddef](https://github.com/CleanroomMC/GroovyScript/commit/ec5ddefd7ef24576cc6fca63314387392fdbb56c)]*
- Remap false *[commit by [@WaitingIdly](https://github.com/WaitingIdly) in [3a91319](https://github.com/CleanroomMC/GroovyScript/commit/3a913192f8fb7cf485a56f75746b9edc554727f3)]*
- Consolidate recipe name into AbstractRecipeBuilder *[commit by [@WaitingIdly](https://github.com/WaitingIdly) in [ad1cd82](https://github.com/CleanroomMC/GroovyScript/commit/ad1cd829e32cbb553db6da8fa9f63db3137215cf)]*
- Disable debug_roots *[commit by [@WaitingIdly](https://github.com/WaitingIdly) in [3fd9ea8](https://github.com/CleanroomMC/GroovyScript/commit/3fd9ea829ea3f9d8aaf02410cc042edd92a75a17)]*
- Add compat examples *[commit by [@WaitingIdly](https://github.com/WaitingIdly) in [87fc39c](https://github.com/CleanroomMC/GroovyScript/commit/87fc39ce22bb409358fc7d5c949ba47f908b42e0)]*
- Implement compat *[commit by [@WaitingIdly](https://github.com/WaitingIdly) in [adbc862](https://github.com/CleanroomMC/GroovyScript/commit/adbc862c2a08c850ee2513f125c719989cc22382)]*
- Add a ResourceLocation bracket handler *[commit by [@WaitingIdly](https://github.com/WaitingIdly) in [90513ca](https://github.com/CleanroomMC/GroovyScript/commit/90513ca73cb6c54ea65f575c65b88b6f624dc57e)]*
- Add mods to build.gradle again *[commit by [@WaitingIdly](https://github.com/WaitingIdly) in [fa6dc38](https://github.com/CleanroomMC/GroovyScript/commit/fa6dc38e19d84bd0a2d5bc733c0cde577a3a2ef3)]*
- Add mods to build.gradle *[commit by [@WaitingIdly](https://github.com/WaitingIdly) in [58edd99](https://github.com/CleanroomMC/GroovyScript/commit/58edd997854d21c100baf022f218e9c3a250e7b3)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.4.6...v0.5.0

## v0.4.6 - 2023-04-12

### Bug Fix

- Fix tc arcane crafting not working *[commit by [@brachy84](https://github.com/brachy84) in [6995eb7](https://github.com/CleanroomMC/GroovyScript/commit/6995eb79d3296022b29490ed1f3631ca54392b3d)]*
- Fix ore dict ingredients not returning their container item *[commit by [@brachy84](https://github.com/brachy84) in [69e2b4a](https://github.com/CleanroomMC/GroovyScript/commit/69e2b4af6b43733c40968babc7d8450344d1e1b3)]*
- Fix crash when trying to reload on server *[commit by [@brachy84](https://github.com/brachy84) in [5f62ef4](https://github.com/CleanroomMC/GroovyScript/commit/5f62ef46b34dd19d432e092e40d115f9f73cd09b)]*
- Fix mod support being initialized too early *[commit by [@brachy84](https://github.com/brachy84) in [ba9e8c7](https://github.com/CleanroomMC/GroovyScript/commit/ba9e8c77da3eb42b5307113f20ed8ad4d64d380f)]*

### Other

- Bump version to 0.4.6 *[commit by [@brachy84](https://github.com/brachy84) in [627ac18](https://github.com/CleanroomMC/GroovyScript/commit/627ac181f8d586cbc93a4b47daf8436e9fce7eab)]*
- Dont load extendedcrafting in dev *[commit by [@brachy84](https://github.com/brachy84) in [dc8e79f](https://github.com/CleanroomMC/GroovyScript/commit/dc8e79f5cc26ca1809d6ebaa297cefba97fefa60)]*
- Extended Crafting compat *[PR by [@WaitingIdly](https://github.com/WaitingIdly), brachy84 in [#50](https://github.com/CleanroomMC/GroovyScript/pull/50)]*
- Make recipes' names be pack id *[PR by [@IntegerLimit](https://github.com/IntegerLimit) in [#43](https://github.com/CleanroomMC/GroovyScript/pull/43)]*
- Make OreDictWildcardIngredient iterable & add list getters *[commit by [@brachy84](https://github.com/brachy84) in [7185806](https://github.com/CleanroomMC/GroovyScript/commit/7185806e28f5d294068acfcc88a453a9b3095e7c)]*
- :skull: *[commit by [@brachy84](https://github.com/brachy84) in [3a8082a](https://github.com/CleanroomMC/GroovyScript/commit/3a8082ac30edf3f3eec549522b4e7f8ad4b57b19)]*

### First-time Contributors

- **[@IntegerLimit](https://github.com/IntegerLimit) made their first contribution!**

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.4.5...v0.4.6

## v0.4.5 - 2023-03-30

### Bug Fix

- Fix gha 5 (bruh) *[commit by [@brachy84](https://github.com/brachy84) in [63da27a](https://github.com/CleanroomMC/GroovyScript/commit/63da27acb345aa7af3b8af583cf4c185e0254711)]*

### Other

- Bump version to 0.4.5 *[commit by [@brachy84](https://github.com/brachy84) in [6f8cb3a](https://github.com/CleanroomMC/GroovyScript/commit/6f8cb3a8ca0da7630df64317ab9e6a982cac116a)]*
- Check syntax command *[commit by [@brachy84](https://github.com/brachy84) in [fd4a1c5](https://github.com/CleanroomMC/GroovyScript/commit/fd4a1c580b3126241543f3e1c249b54554b95c4d)]*
- Oredict wildcards *[commit by [@brachy84](https://github.com/brachy84) in [16525a8](https://github.com/CleanroomMC/GroovyScript/commit/16525a81cf41379f707b7efc168c886ab2fdbbc4)]*
- Inject mod container dummy for mod compat *[commit by [@brachy84](https://github.com/brachy84) in [48aa5d2](https://github.com/CleanroomMC/GroovyScript/commit/48aa5d23e3a4189d612d3eca1173b762704618b4)]*
- Probably fix ic2-classic crash *[commit by [@brachy84](https://github.com/brachy84) in [a90461c](https://github.com/CleanroomMC/GroovyScript/commit/a90461c5851bda0d1afe3118d4b96b406afca08c)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.4.4...v0.4.5

## v0.4.4 - 2023-03-25

### Bug Fix

- Fix gha 4 *[commit by [@brachy84](https://github.com/brachy84) in [26c0516](https://github.com/CleanroomMC/GroovyScript/commit/26c0516783befc3af27a32d7352e2c1e7a0f6641)]*
- Fix gha 3 *[commit by [@brachy84](https://github.com/brachy84) in [e798bf1](https://github.com/CleanroomMC/GroovyScript/commit/e798bf1b0988f0abedffa2f50158f09c18c9d7a8)]*
- Fix gha 2 *[commit by [@brachy84](https://github.com/brachy84) in [d69243d](https://github.com/CleanroomMC/GroovyScript/commit/d69243dbae366297e5452872fc3725bca3e3abb2)]*
- Fix gha *[commit by [@brachy84](https://github.com/brachy84) in [0681bdf](https://github.com/CleanroomMC/GroovyScript/commit/0681bdf21e0fde0f45285bdf8d5c9d4ab4767ffb)]*
- Fix crafting recipes ignoring nbt condition (bruh) *[commit by [@brachy84](https://github.com/brachy84) in [159bdf6](https://github.com/CleanroomMC/GroovyScript/commit/159bdf65ea9435aea122753b68666f16f58e6116)]*

### Other

- Bump version to 0.4.4 *[commit by [@brachy84](https://github.com/brachy84) in [d6338d9](https://github.com/CleanroomMC/GroovyScript/commit/d6338d9f9a649cd141cdeee751d1ed9bc6d73927)]*
- More nbt matching fix *[commit by [@brachy84](https://github.com/brachy84) in [f82d9df](https://github.com/CleanroomMC/GroovyScript/commit/f82d9df063527b5c58c942d422e680aa726fd54d)]*
- Improve gh action *[commit by [@brachy84](https://github.com/brachy84) in [e1d5eb5](https://github.com/CleanroomMC/GroovyScript/commit/e1d5eb5a2c4c4e9b29f6c59294cf2ba8bb3be663)]*
- Replace mod properties with gradle *[commit by [@brachy84](https://github.com/brachy84) in [189ac7c](https://github.com/CleanroomMC/GroovyScript/commit/189ac7c905c5310c7d2da1cd3044d606698d1af9)]*
- Keep items and blocks sorted *[commit by [@brachy84](https://github.com/brachy84) in [532c860](https://github.com/CleanroomMC/GroovyScript/commit/532c8609c7881a51c17fa8ee0160de9b65712dba)]*
- Try 2 *[commit by [@brachy84](https://github.com/brachy84) in [ac75cc9](https://github.com/CleanroomMC/GroovyScript/commit/ac75cc9f0c35ae0be4bb1ac4e0dece61446ededb)]*
- Try new gh action *[commit by [@brachy84](https://github.com/brachy84) in [f865ef7](https://github.com/CleanroomMC/GroovyScript/commit/f865ef795aaec32dc863749beb8b35d19721d8a3)]*
- Tinkers' Construct support *[PR by [@Testure](https://github.com/Testure) in [#37](https://github.com/CleanroomMC/GroovyScript/pull/37)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.4.3...v0.4.4

## v0.4.3 - 2023-03-24

### Other

- Bump version to 0.4.3 *[commit by [@brachy84](https://github.com/brachy84) in [b9f52a1](https://github.com/CleanroomMC/GroovyScript/commit/b9f52a1450063fa0d92479166f014f34be477acf)]*
- Cool automation test *[commit by [@brachy84](https://github.com/brachy84) in [474fa7a](https://github.com/CleanroomMC/GroovyScript/commit/474fa7a34c1877b4ae262b1d4131c4ad4337ff64)]*

**Full Changelog**: https://github.com/CleanroomMC/GroovyScript/compare/v0.4.2...v0.4.3

## v0.4.2 - 2023-03-22

### Bug Fix

- Fix ic2 exp crash *[commit by [@brachy84](https://github.com/brachy84) in [462991e](https://github.com/CleanroomMC/GroovyScript/commit/462991ec17d9f830a9a10c603fdc08eccc1e697c)]*
- Fix expansion auto mixin methods of super classes *[commit by [@brachy84](https://github.com/brachy84) in [dfdd978](https://github.com/CleanroomMC/GroovyScript/commit/dfdd978140bdfdd5cf884ea8215ae3467d7a9b60)]*
- Fix groovy not running classes that dont extend Object *[commit by [@brachy84](https://github.com/brachy84) in [fc4a750](https://github.com/CleanroomMC/GroovyScript/commit/fc4a750dff7ba29b71ffe8aaf5b757351f1a8cf3)]*
- Fix nbt to string converter for some cases *[commit by [@brachy84](https://github.com/brachy84) in [da03ff2](https://github.com/CleanroomMC/GroovyScript/commit/da03ff29a59d570a3027277231deeff8f6b99e7a)]*
- Fix mixins *[commit by [@brachy84](https://github.com/brachy84) in [de3ad9b](https://github.com/CleanroomMC/GroovyScript/commit/de3ad9bfdae0eba3e74e54ce3b300b80042c9ca6)]*
- Fixes *[commit by [@brachy84](https://github.com/brachy84) in [49e04e4](https://github.com/CleanroomMC/GroovyScript/commit/49e04e4d55aaa27a0f58638516e7611d958c6a33)]*
- Fix crash in non dev *[commit by [@brachy84](https://github.com/brachy84) in [3b344cb](https://github.com/CleanroomMC/GroovyScript/commit/3b344cb12648630ae61592854080ae4fe6e5784a)]*
- Fix asm after moving class *[commit by [@brachy84](https://github.com/brachy84) in [267ecdd](https://github.com/CleanroomMC/GroovyScript/commit/267ecddecb28d7a2bfff25634b1ea7616d923179)]*
- Fix removing preinit event listeners *[commit by [@brachy84](https://github.com/brachy84) in [557363f](https://github.com/CleanroomMC/GroovyScript/commit/557363f0071865c65fd9108339f67ebc7d3b6073)]*
- Fix error logging for removing crafting recipe *[commit by [@brachy84](https://github.com/brachy84) in [7719598](https://github.com/CleanroomMC/GroovyScript/commit/7719598137da970b35bbe8763dc1131b948cebe4)]*
- Fix mirror recipe matching *[commit by [@brachy84](https://github.com/brachy84) in [912be43](https://github.com/CleanroomMC/GroovyScript/commit/912be43a8a657ddff4d6dbc6f825258491c9939b)]*
- Fix reloading *[commit by [@brachy84](https://github.com/brachy84) in [1a0a720](https://github.com/CleanroomMC/GroovyScript/commit/1a0a720ca42305b2dc247c5926a31d74029f6bce)]*
- Fix reload keybind *[commit by [@brachy84](https://github.com/brachy84) in [ef32541](https://github.com/CleanroomMC/GroovyScript/commit/ef32541cc5e543dd32b1e2a2a35cb544213fee89)]*
- Fix server crash *[commit by [@brachy84](https://github.com/brachy84) in [ad10aa2](https://github.com/CleanroomMC/GroovyScript/commit/ad10aa2ae7b01a3e7a245bb01d6e8ace6ec78ebb)]*
- Fix nbt list parsing *[commit by [@brachy84](https://github.com/brachy84) in [b43bdd1](https://github.com/CleanroomMC/GroovyScript/commit/b43bdd1e87bb25f74596fa55b2cd2c1ce7c769c5)]*
- Fix furnace mixin issue *[commit by [@brachy84](https://github.com/brachy84) in [6b287ed](https://github.com/CleanroomMC/GroovyScript/commit/6b287edba3b53107e23d340df527823d055798a0)]*
- Fix stack overflow *[commit by [@brachy84](https://github.com/brachy84) in [67ebcca](https://github.com/CleanroomMC/GroovyScript/commit/67ebccaac1e9b0c24423f8b2427126f81d116d7b)]*
- Fix examples *[commit by [@brachy84](https://github.com/brachy84) in [a55312b](https://github.com/CleanroomMC/GroovyScript/commit/a55312be82292599e665525ec99f1a0ed6dfe032)]*
- Fix mixin error *[commit by [@brachy84](https://github.com/brachy84) in [f6f5334](https://github.com/CleanroomMC/GroovyScript/commit/f6f5334b8250ca0fd1968986937b2eb305590495)]*
- Fix loading dynamic files *[commit by [@brachy84](https://github.com/brachy84) in [bcebe80](https://github.com/CleanroomMC/GroovyScript/commit/bcebe80bd3abfdcaa412d6016bbe7489803731e9)]*
- Fix some /gs hand outputs *[commit by [@brachy84](https://github.com/brachy84) in [c85022d](https://github.com/CleanroomMC/GroovyScript/commit/c85022dcac92024f08e5fa18524847fa7f79407a)]*
- Fix mc complaining about missing annotations *[commit by [@brachy84](https://github.com/brachy84) in [d4dd7f8](https://github.com/CleanroomMC/GroovyScript/commit/d4dd7f8b283382ea7886eb75194977313b9fa3dc)]*
- Fix de mixin refmap *[commit by [@brachy84](https://github.com/brachy84) in [c17fead](https://github.com/CleanroomMC/GroovyScript/commit/c17fead91a3f685fa4aea226810aeccb0ac03501)]*
- Fix mixin incompatibility with bogosorter *[commit by [@brachy84](https://github.com/brachy84) in [db9835e](https://github.com/CleanroomMC/GroovyScript/commit/db9835e0a83d9a6fe589fee5370a4ec3d9e7be96)]*
- Fix GroovyBlacklist annotation for properties *[commit by [@brachy84](https://github.com/brachy84) in [371ed85](https://github.com/CleanroomMC/GroovyScript/commit/371ed85f8d4672026021c8b607d467ecc20796cf)]*
- Fix sag mill & slicensplice recipes not working *[commit by [@brachy84](https://github.com/brachy84) in [2f17361](https://github.com/CleanroomMC/GroovyScript/commit/2f17361cabaafa05a438d5c4ae69126116fbd52e)]*
- Fix forge registry reloading issue *[commit by [@brachy84](https://github.com/brachy84) in [0e2d383](https://github.com/CleanroomMC/GroovyScript/commit/0e2d383e10e4932b0580b4d126949279a26e6c95)]*
- Fix building *[commit by [@brachy84](https://github.com/brachy84) in [6391ac9](https://github.com/CleanroomMC/GroovyScript/commit/6391ac9894eaf55901d64a2533d9e0c737f746e5)]*
- Fix shapeless recipe crash *[commit by [@brachy84](https://github.com/brachy84) in [85bbc65](https://github.com/CleanroomMC/GroovyScript/commit/85bbc6579f6c18d31fb22b6f4e6f81c84d40356f)]*
- Fix jei not showing recipes *[commit by [@brachy84](https://github.com/brachy84) in [517d27f](https://github.com/CleanroomMC/GroovyScript/commit/517d27fc5486c7700ff24d5f83d6ebe8b21cde69)]*

### Other

- I spend 10h fixing this issue. This is what happened! *[commit by [@brachy84](https://github.com/brachy84) in [a02d1ad](https://github.com/CleanroomMC/GroovyScript/commit/a02d1adc52210d690ed2bddd1c90219de7a6a6de)]*
- 0.4.2 *[commit by [@brachy84](https://github.com/brachy84) in [d62ca1e](https://github.com/CleanroomMC/GroovyScript/commit/d62ca1e4c9d9327b427ab0972542c9a3c2974fb0)]*
- Or ingredient *[commit by [@brachy84](https://github.com/brachy84) in [4e6de24](https://github.com/CleanroomMC/GroovyScript/commit/4e6de241985157b1656a104cf6ffbc81cc4b2f31)]*
- Make * and with methods return a new object *[commit by [@brachy84](https://github.com/brachy84) in [113c522](https://github.com/CleanroomMC/GroovyScript/commit/113c522ccdddf9c3372d16593c2f1f71e268f469)]*
- Additional Removal Options *[PR by [@Testure](https://github.com/Testure), brachy84 in [#41](https://github.com/CleanroomMC/GroovyScript/pull/41)]*
- Ugly fix for remapping method nodes *[commit by [@brachy84](https://github.com/brachy84) in [35f1953](https://github.com/CleanroomMC/GroovyScript/commit/35f1953490b3eb96309cbc0190b94f3aec3cbe9e)]*
- 0.4.1 *[commit by [@brachy84](https://github.com/brachy84) in [51944a1](https://github.com/CleanroomMC/GroovyScript/commit/51944a1ea62cef68831551ea67ef1bd639ee2d8c)]*
- Add transformer & matcher to oredict ingredient *[commit by [@brachy84](https://github.com/brachy84) in [698db7a](https://github.com/CleanroomMC/GroovyScript/commit/698db7ab6d99853752dc2485356d8a8bb1ebf65e)]*
- 0.4.0 *[commit by [@brachy84](https://github.com/brachy84) in [61d0c84](https://github.com/CleanroomMC/GroovyScript/commit/61d0c84f911a4443f82d78bb31c7f200eef447a3)]*
- Creative tab helper *[commit by [@brachy84](https://github.com/brachy84) in [ddb9342](https://github.com/CleanroomMC/GroovyScript/commit/ddb9342d4ac4ca39fd00b149cadc9e4b2edb459b)]*
- Fix several warnings about remapping mixins *[PR by [@ALongStringOfNumbers](https://github.com/ALongStringOfNumbers) in [#34](https://github.com/CleanroomMC/GroovyScript/pull/34)]*
- Content (Items & Blocks) *[PR by [@brachy84](https://github.com/brachy84) in [#36](https://github.com/CleanroomMC/GroovyScript/pull/36)]*
- Put script source in log *[commit by [@brachy84](https://github.com/brachy84) in [5dca444](https://github.com/CleanroomMC/GroovyScript/commit/5dca44463608ea703ecd94995a9fc92b721cd792)]*
- Typo *[commit by [@brachy84](https://github.com/brachy84) in [4bdf3d6](https://github.com/CleanroomMC/GroovyScript/commit/4bdf3d663b04f91b68f5985ada07ff5534b8cbb3)]*
- Some closure/matcher/transformer improvements *[commit by [@brachy84](https://github.com/brachy84) in [0765b83](https://github.com/CleanroomMC/GroovyScript/commit/0765b835be2e1acf757124e4c22963a04905a816)]*
- Add some default mc imports *[commit by [@brachy84](https://github.com/brachy84) in [b6b11a3](https://github.com/CleanroomMC/GroovyScript/commit/b6b11a3e7d5f0e49129032954e45f00ee2e59628)]*
- 0.3.1 *[commit by [@brachy84](https://github.com/brachy84) in [a965fa2](https://github.com/CleanroomMC/GroovyScript/commit/a965fa2521a563b716f5f744754b66ffddb52669)]*
- Execute scripts in alphabetical order *[commit by [@brachy84](https://github.com/brachy84) in [a2cc174](https://github.com/CleanroomMC/GroovyScript/commit/a2cc174d5cd527e9d5502e6eed31b9e70f7366f6)]*
- Command for jei categories *[commit by [@brachy84](https://github.com/brachy84) in [7928ff8](https://github.com/CleanroomMC/GroovyScript/commit/7928ff8b327145e06cf89e1830286e91f935b315)]*
- Jei compat *[commit by [@brachy84](https://github.com/brachy84) in [dd6f628](https://github.com/CleanroomMC/GroovyScript/commit/dd6f6283db6feb1d23dc74891a10df3040bcd931)]*
- 0.3.0 *[commit by [@brachy84](https://github.com/brachy84) in [3ffcb8f](https://github.com/CleanroomMC/GroovyScript/commit/3ffcb8f96bb999c18b38620b18315788b5f76875)]*
- Editorconfig test *[commit by [@brachy84](https://github.com/brachy84) in [104328d](https://github.com/CleanroomMC/GroovyScript/commit/104328deb953ee5a107c13c261d4b8ce40503ca6)]*
- Clean up *[commit by [@brachy84](https://github.com/brachy84) in [5119d7b](https://github.com/CleanroomMC/GroovyScript/commit/5119d7ba732cb2cbcfa90855a5fdd71ed9b46633)]*
- The yeetening of the sandbox *[PR by [@brachy84](https://github.com/brachy84) in [#30](https://github.com/CleanroomMC/GroovyScript/pull/30)]*
- Oredict support *[PR by [@brachy84](https://github.com/brachy84), Tech22 in [#31](https://github.com/CleanroomMC/GroovyScript/pull/31)]*
- Fallback ingredients in shaped crafting builder *[commit by [@brachy84](https://github.com/brachy84) in [8233e20](https://github.com/CleanroomMC/GroovyScript/commit/8233e20a5ed24420b6da0ba480340c95c0632c5f)]*
- Initial inventory implementation *[PR by [@Wong-Innovations](https://github.com/Wong-Innovations) in [#26](https://github.com/CleanroomMC/GroovyScript/pull/26)]*
- Multiline logging fix *[PR by [@Wong-Innovations](https://github.com/Wong-Innovations) in [#27](https://github.com/CleanroomMC/GroovyScript/pull/27)]*
- Try fix weird forge registry issues *[commit by [@brachy84](https://github.com/brachy84) in [34bc136](https://github.com/CleanroomMC/GroovyScript/commit/34bc136fbbe3bf162fe68e0cfe7aeac9702c22ba)]*
- Astral Compat *[PR by [@Wong-Innovations](https://github.com/Wong-Innovations) in [#23](https://github.com/CleanroomMC/GroovyScript/pull/23)]*
- Add sandbox_issues.md *[commit by [@brachy84](https://github.com/brachy84) in [05f09d5](https://github.com/CleanroomMC/GroovyScript/commit/05f09d5cb9439896c271e4d17da8db9e21b16421)]*
- No longer use command to copy stuff *[commit by [@brachy84](https://github.com/brachy84) in [f5c86a5](https://github.com/CleanroomMC/GroovyScript/commit/f5c86a54263277ce0d995766df728520ae10b886)]*
- Add block state bracket handler copyable to /gs hand *[commit by [@brachy84](https://github.com/brachy84) in [3adb542](https://github.com/CleanroomMC/GroovyScript/commit/3adb5421c04a307bccd3149b5b3e12b56dfb7376)]*
- Change keybind conditions *[commit by [@brachy84](https://github.com/brachy84) in [a687a84](https://github.com/CleanroomMC/GroovyScript/commit/a687a84e78714fa1ac089d589c73ac96a1d8ffdb)]*
- Add reload keybind *[commit by [@brachy84](https://github.com/brachy84) in [2a54346](https://github.com/CleanroomMC/GroovyScript/commit/2a54346f0fb2eaa7e956407983978fad341fd199)]*
- Move log implementation where it can be used by groovy *[commit by [@brachy84](https://github.com/brachy84) in [5b367e1](https://github.com/CleanroomMC/GroovyScript/commit/5b367e1f5fabba0ddd41d6717b72d4330618f0d4)]*
- Add version to groovy.log *[commit by [@brachy84](https://github.com/brachy84) in [34b0265](https://github.com/CleanroomMC/GroovyScript/commit/34b026540d8de06c5abe3c9366ee87daa0c7c7cd)]*
- 0.1.0 *[commit by [@brachy84](https://github.com/brachy84) in [5ac5a7e](https://github.com/CleanroomMC/GroovyScript/commit/5ac5a7e5386dbe9e748e1e74b5ffe994afc1c4eb)]*
- Modifications to addBackup() behaviour *[PR by [@MinmusxMinmus](https://github.com/MinmusxMinmus), Co-authored-by: brachy84

Update src/main/java/com/cleanroommc/groovyscript/registry/VirtualizedRegistry.java, Co-authored-by: brachy84, brachy84 in [#24](https://github.com/CleanroomMC/GroovyScript/pull/24)]*
- Rename BloodMagicMeteor to just Meteor *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#22](https://github.com/CleanroomMC/GroovyScript/pull/22)]*
- Add blood magic integration *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#21](https://github.com/CleanroomMC/GroovyScript/pull/21)]*
- Replace Resourcelocation params with String *[commit by [@brachy84](https://github.com/brachy84) in [0fe34fb](https://github.com/CleanroomMC/GroovyScript/commit/0fe34fb529e239fc9f7cf0db6064461852f8f7a1)]*
- Generate alias names for thaum *[commit by [@brachy84](https://github.com/brachy84) in [406d2f1](https://github.com/CleanroomMC/GroovyScript/commit/406d2f1e088b696e6f82b67e784dd45fca7b60fe)]*
- Make recipe registry names and aliases auto-generate *[PR by [@WaitingIdly](https://github.com/WaitingIdly) in [#20](https://github.com/CleanroomMC/GroovyScript/pull/20)]*
- Thaumcraft Compat *[PR by [@Wong-Innovations](https://github.com/Wong-Innovations), brachy84, brachy84 in [#18](https://github.com/CleanroomMC/GroovyScript/pull/18)]*
- Im an idiot *[commit by [@brachy84](https://github.com/brachy84) in [c93db2e](https://github.com/CleanroomMC/GroovyScript/commit/c93db2e2f44d524b4a9f552d67525770242bf265)]*
- 0.0.2 *[commit by [@brachy84](https://github.com/brachy84) in [fb55d95](https://github.com/CleanroomMC/GroovyScript/commit/fb55d951c8e79515e9a04481872e0ead8a25cebc)]*
- Rewrite script remapping *[PR by [@brachy84](https://github.com/brachy84) in [#17](https://github.com/CleanroomMC/GroovyScript/pull/17)]*
- Run preInit loader in construction event *[commit by [@brachy84](https://github.com/brachy84) in [c781ee6](https://github.com/CleanroomMC/GroovyScript/commit/c781ee6c3def98f695dbc2066dc089ce35fd49b5)]*
- Change formatting idk *[commit by [@brachy84](https://github.com/brachy84) in [5971ace](https://github.com/CleanroomMC/GroovyScript/commit/5971acef7d12d20c3225f4fefbe6b2e15dbe7731)]*
- Put some mek ingredient helper methods to mek class *[commit by [@brachy84](https://github.com/brachy84) in [4273e2d](https://github.com/CleanroomMC/GroovyScript/commit/4273e2d645b7bb9eb31c7843f1c088efbb0ba066)]*
- Probably fix mek sawmill *[commit by [@brachy84](https://github.com/brachy84) in [36e356f](https://github.com/CleanroomMC/GroovyScript/commit/36e356f6b68e3db75ebd681f5d76cd4274698cd8)]*
- License *[commit by [@brachy84](https://github.com/brachy84) in [dcd3c6a](https://github.com/CleanroomMC/GroovyScript/commit/dcd3c6ac99015f378104860a63f8144f6fbb4579)]*
- 0.0.1 *[commit by [@brachy84](https://github.com/brachy84) in [65e5268](https://github.com/CleanroomMC/GroovyScript/commit/65e52688adc5ac22444eb5aa1bcc121cecdfa30b)]*
- Update mcmod.info *[commit by [@brachy84](https://github.com/brachy84) in [e86e7bf](https://github.com/CleanroomMC/GroovyScript/commit/e86e7bfd4937cbe181e36cc86ce61bc871e43ad1)]*
- Reload run config on reload *[commit by [@brachy84](https://github.com/brachy84) in [2ed3f40](https://github.com/CleanroomMC/GroovyScript/commit/2ed3f40ad00ba709e1156d90b679329a2881e4f7)]*
- Generate default groovy script *[commit by [@brachy84](https://github.com/brachy84) in [565ae6f](https://github.com/CleanroomMC/GroovyScript/commit/565ae6f3e66a902fa482afbe418d42ef3ec905c9)]*
- Yeet string wrapped bracket handler *[commit by [@brachy84](https://github.com/brachy84) in [b5118c7](https://github.com/CleanroomMC/GroovyScript/commit/b5118c743d3a81f6b12ec25ad58183637703b970)]*
- Update README *[commit by [@Rongmario](https://github.com/Rongmario) in [0011d34](https://github.com/CleanroomMC/GroovyScript/commit/0011d34bbf59e573231785a307758da04b2eaa65)]*
- Notify player how long jei takes to reload *[commit by [@brachy84](https://github.com/brachy84) in [e297ace](https://github.com/CleanroomMC/GroovyScript/commit/e297ace975c29674eac9e6afbd49621e057b875e)]*
- Support for Minecraft stuff *[PR by [@brachy84](https://github.com/brachy84) in [#13](https://github.com/CleanroomMC/GroovyScript/pull/13)]*
- Add loader feature & some refactoring *[PR by [@brachy84](https://github.com/brachy84) in [#12](https://github.com/CleanroomMC/GroovyScript/pull/12)]*
- Ic2 support (exp/classic) *[PR by [@ISurrealI](https://github.com/ISurrealI), ISurrealI, brachy84 in [#10](https://github.com/CleanroomMC/GroovyScript/pull/10)]*
- New forge event listener managing structure *[PR by [@Rongmario](https://github.com/Rongmario) in [#11](https://github.com/CleanroomMC/GroovyScript/pull/11)]*
- Make scriptPath private & make running boolean a ThreadLocal *[commit by [@brachy84](https://github.com/brachy84) in [5023530](https://github.com/CleanroomMC/GroovyScript/commit/5023530c58cbf9a5b98a1999d7337e9ae02f856e)]*
- Dont allow reloading on multiplayer (for now) *[commit by [@brachy84](https://github.com/brachy84) in [d1693fc](https://github.com/CleanroomMC/GroovyScript/commit/d1693fc7ab0c77cd5bd50ee8c93fc2f2860cbd0d)]*
- Add block state properties to /gs hand *[commit by [@brachy84](https://github.com/brachy84) in [c958af0](https://github.com/CleanroomMC/GroovyScript/commit/c958af00e07bf64a70b694a1a4f6c51cf6f18336)]*
- Output tile nbt on /gs hand *[commit by [@brachy84](https://github.com/brachy84) in [df0af15](https://github.com/CleanroomMC/GroovyScript/commit/df0af156788ab0bcf0bd6e728f164d4008dc4b66)]*
- Gs hand command *[PR by [@brachy84](https://github.com/brachy84), Tech22 in [#5](https://github.com/CleanroomMC/GroovyScript/pull/5)]*
- Mek examples *[commit by [@brachy84](https://github.com/brachy84) in [7ea27f5](https://github.com/CleanroomMC/GroovyScript/commit/7ea27f5df211da6211f5b27647a0a96d2224c7ec)]*
- Finalize mek machine compat *[commit by [@brachy84](https://github.com/brachy84) in [b8a66e8](https://github.com/CleanroomMC/GroovyScript/commit/b8a66e83eb93e7c32385895386ac953366c37954)]*
- Yeet mek smelter support *[commit by [@brachy84](https://github.com/brachy84) in [780fa37](https://github.com/CleanroomMC/GroovyScript/commit/780fa374a79931106dc2354a5259419137da6833)]*
- Compat for Draconic Evolution and Mekanism *[PR by [@brachy84](https://github.com/brachy84) in [#9](https://github.com/CleanroomMC/GroovyScript/pull/9)]*
- Add examples *[commit by [@brachy84](https://github.com/brachy84) in [892aaaf](https://github.com/CleanroomMC/GroovyScript/commit/892aaafbf8c9c7bb601a191f51cc818716f80e98)]*
- Clean up ie remove methods + logging *[commit by [@brachy84](https://github.com/brachy84) in [e63c99e](https://github.com/CleanroomMC/GroovyScript/commit/e63c99e650ecbf004fb892687ecb7fdf1c192952)]*
- Make groovy map return fast util map *[commit by [@brachy84](https://github.com/brachy84) in [8943c58](https://github.com/CleanroomMC/GroovyScript/commit/8943c58864820fcb03478414f954977c6120dc90)]*
- Move mixin/core stuff to core package *[commit by [@brachy84](https://github.com/brachy84) in [f3f0b0f](https://github.com/CleanroomMC/GroovyScript/commit/f3f0b0f2c9f409f92f74183abc08043586ae49de)]*
- Properly convert input and yeet create methods *[commit by [@brachy84](https://github.com/brachy84) in [0036c20](https://github.com/CleanroomMC/GroovyScript/commit/0036c206ebcc3174307d815f73c2e8b69d954928)]*
- Convenience method *[commit by [@brachy84](https://github.com/brachy84) in [45aca54](https://github.com/CleanroomMC/GroovyScript/commit/45aca542e80e470deacbef82d91f235cf5d00e17)]*
- Simplify remover of every ie recipe stream *[commit by [@brachy84](https://github.com/brachy84) in [475dfac](https://github.com/CleanroomMC/GroovyScript/commit/475dfacc0ad2b7f912fb720b9cac1da9c99b4de3)]*
- Add recipe stream for metal press *[commit by [@brachy84](https://github.com/brachy84) in [7ac061f](https://github.com/CleanroomMC/GroovyScript/commit/7ac061f313f536a2c02e558aa52078915f6e37aa)]*
- Update RecipeStream name for ie compat *[commit by [@brachy84](https://github.com/brachy84) in [efa41a3](https://github.com/CleanroomMC/GroovyScript/commit/efa41a3cdcc95f4810e6c9bc65bc9264a728e40a)]*
- Immersive Engineering Support *[PR by [@ISurrealI](https://github.com/ISurrealI), ISurrealI in [#6](https://github.com/CleanroomMC/GroovyScript/pull/6)]*
- Register bindings once *[commit by [@brachy84](https://github.com/brachy84) in [50ae5d5](https://github.com/CleanroomMC/GroovyScript/commit/50ae5d50183e88d0fe51905583f67ea4caafb281)]*
- Small changes *[commit by [@brachy84](https://github.com/brachy84) in [0dcf11c](https://github.com/CleanroomMC/GroovyScript/commit/0dcf11c86c278ac417d767c810b70fd60726174d)]*
- Remap deobf names of methods and field in scripts *[commit by [@brachy84](https://github.com/brachy84) in [438f325](https://github.com/CleanroomMC/GroovyScript/commit/438f325c4d5c30595e162add493874808063b715)]*
- Some build.gradle clean up *[commit by [@brachy84](https://github.com/brachy84) in [9a4680b](https://github.com/CleanroomMC/GroovyScript/commit/9a4680b366117f21bc79292b6f262a36dc9ee3d3)]*
- Small changes *[commit by [@brachy84](https://github.com/brachy84) in [92691a4](https://github.com/CleanroomMC/GroovyScript/commit/92691a4a4f9a70bdde60bc3e04adfdb43eca4c0f)]*
- Recipe stream prototype *[commit by [@brachy84](https://github.com/brachy84) in [d19a492](https://github.com/CleanroomMC/GroovyScript/commit/d19a492c798cf567af88bffae0b1d106d27504b5)]*
- Thermal crucible support *[commit by [@brachy84](https://github.com/brachy84) in [dbd95a4](https://github.com/CleanroomMC/GroovyScript/commit/dbd95a48c5fb0f2a926c212013db19accc930158)]*
- Update thermal brewer support *[commit by [@brachy84](https://github.com/brachy84) in [93627c4](https://github.com/CleanroomMC/GroovyScript/commit/93627c4083d6ffcaf29945dfc3e756db6ecd905a)]*
- More logging helper *[commit by [@brachy84](https://github.com/brachy84) in [8415244](https://github.com/CleanroomMC/GroovyScript/commit/8415244c495b41ef170830d0d5b6133eaaff2b35)]*
- Some recipe builder changes *[commit by [@brachy84](https://github.com/brachy84) in [26137f5](https://github.com/CleanroomMC/GroovyScript/commit/26137f5b7a8dcdd863f7e6806c1490a6387d7ee6)]*
- Small stuff *[commit by [@brachy84](https://github.com/brachy84) in [c8e7e31](https://github.com/CleanroomMC/GroovyScript/commit/c8e7e31fb22ebf76e2a749d0e5c3531380e90901)]*
- Some javadoc *[commit by [@brachy84](https://github.com/brachy84) in [0b858d2](https://github.com/CleanroomMC/GroovyScript/commit/0b858d2f63339039b18752c569070189febdd977)]*
- More nbt helper and /gs hand *[commit by [@brachy84](https://github.com/brachy84) in [9f262a8](https://github.com/CleanroomMC/GroovyScript/commit/9f262a8b79ac7a5f5c7774752d58e071c9576353)]*
- AddBackup => addScripted typo *[commit by [@Rongmario](https://github.com/Rongmario) in [dc87194](https://github.com/CleanroomMC/GroovyScript/commit/dc87194099b70d80bad71b563b6aa66a04e254f4)]*
- Nbt matching *[PR by [@brachy84](https://github.com/brachy84) in [#4](https://github.com/CleanroomMC/GroovyScript/pull/4)]*
- Reloading Refactor *[PR by [@Rongmario](https://github.com/Rongmario) in [#3](https://github.com/CleanroomMC/GroovyScript/pull/3)]*
- Add missing source info to transformed calls *[commit by [@brachy84](https://github.com/brachy84) in [e566eda](https://github.com/CleanroomMC/GroovyScript/commit/e566edaa1d1887b32f30edc1ed7b6668ae199423)]*
- Use fastutil for interception manager *[commit by [@brachy84](https://github.com/brachy84) in [48c3ae1](https://github.com/CleanroomMC/GroovyScript/commit/48c3ae12b3dcb785ed1ef736dbfd02c89fad93ae)]*
- Thermal brewer recipe builder *[commit by [@brachy84](https://github.com/brachy84) in [0474001](https://github.com/CleanroomMC/GroovyScript/commit/0474001b082d8e6a88f5da4450dfc85497dac12b)]*
- Better exception logging & /gs log & better /gs run output *[commit by [@brachy84](https://github.com/brachy84) in [c25d204](https://github.com/CleanroomMC/GroovyScript/commit/c25d204672ba4e6844ec7370d57ab7f02bf01114)]*
- IRecipeBuilder javadoc & method rename *[commit by [@brachy84](https://github.com/brachy84) in [a639446](https://github.com/CleanroomMC/GroovyScript/commit/a6394467dba6f6d1f7ab19a1706cb5001f685c54)]*
- Recipe validation abstraction *[commit by [@brachy84](https://github.com/brachy84) in [8939485](https://github.com/CleanroomMC/GroovyScript/commit/89394853b8fb4cd2769480fd29ad6679ec77ba9e)]*
- Thermal pulverizer support *[commit by [@brachy84](https://github.com/brachy84) in [020bfb6](https://github.com/CleanroomMC/GroovyScript/commit/020bfb6f11f12e79b133c7dcc59f45879dbb0fec)]*
- Tank filling & draining support *[commit by [@brachy84](https://github.com/brachy84) in [5f746c0](https://github.com/CleanroomMC/GroovyScript/commit/5f746c050dcc98a73a0523e9594689bd075f8864)]*
- Vat support *[commit by [@brachy84](https://github.com/brachy84) in [717f9df](https://github.com/CleanroomMC/GroovyScript/commit/717f9dfcf364dc5631ec5a276f4868d7213af812)]*
- Enchanter support *[commit by [@brachy84](https://github.com/brachy84) in [2234003](https://github.com/CleanroomMC/GroovyScript/commit/22340038b29fdb8201695fd8d228aeb67cdfc9d7)]*
- Enchantment bracket handler *[commit by [@brachy84](https://github.com/brachy84) in [f8b1349](https://github.com/CleanroomMC/GroovyScript/commit/f8b1349ca98693ffa57de01016dea55ae26e2932)]*
- Combustion gen custom fuels & coolants *[commit by [@brachy84](https://github.com/brachy84) in [b991f1d](https://github.com/CleanroomMC/GroovyScript/commit/b991f1d82e447c7b57842ddd1d706411a623ef87)]*
- Ingredient helpers *[commit by [@brachy84](https://github.com/brachy84) in [1df10a3](https://github.com/CleanroomMC/GroovyScript/commit/1df10a3700f94ac743143482399e845364341bc1)]*
- Some fixes *[commit by [@brachy84](https://github.com/brachy84) in [74fe851](https://github.com/CleanroomMC/GroovyScript/commit/74fe8517ebba5ee750d3069110f4be03ec5c1e6a)]*
- Slice n splice support *[commit by [@brachy84](https://github.com/brachy84) in [2bec852](https://github.com/CleanroomMC/GroovyScript/commit/2bec85265c02ee1400cb951b528c20c4ee6c8959)]*
- Only make recipe registry reloadable *[commit by [@brachy84](https://github.com/brachy84) in [55d5456](https://github.com/CleanroomMC/GroovyScript/commit/55d54562b1812c5805e53b09ec1ace93d95c8b56)]*
- Update README *[commit by [@brachy84](https://github.com/brachy84) in [172c5d3](https://github.com/CleanroomMC/GroovyScript/commit/172c5d3ec6751e0627a1ad5d61c6a18d31c0082f)]*
- Upper case machine var names *[commit by [@brachy84](https://github.com/brachy84) in [d9aae07](https://github.com/CleanroomMC/GroovyScript/commit/d9aae0778c3e92a496df43e80e6fb3d021752c51)]*
- Recipe builders for enderio + sagmill support *[commit by [@brachy84](https://github.com/brachy84) in [6d3e3ab](https://github.com/CleanroomMC/GroovyScript/commit/6d3e3ab217f4ef194a1737d99c0a3f201df87c2d)]*
- Start on recipe builders *[commit by [@brachy84](https://github.com/brachy84) in [246ef54](https://github.com/CleanroomMC/GroovyScript/commit/246ef54212a98e2274c1d3bdab19a923e1e57e57)]*
- Move IIngredient *[commit by [@brachy84](https://github.com/brachy84) in [74b5cd3](https://github.com/CleanroomMC/GroovyScript/commit/74b5cd3642257fb939aacf4e788692e6cb9bb798)]*
- Log helper *[commit by [@brachy84](https://github.com/brachy84) in [24ef8b9](https://github.com/CleanroomMC/GroovyScript/commit/24ef8b959a717f1a1900191ee59b141c36d34f85)]*
- Enderio reloadin & alloy smelter + soul binder support *[commit by [@brachy84](https://github.com/brachy84) in [6d8af46](https://github.com/CleanroomMC/GroovyScript/commit/6d8af46fbe163fcb0f994a432161334ef840f407)]*
- Mod support start & mekanism crusher support *[commit by [@brachy84](https://github.com/brachy84) in [9dba8cb](https://github.com/CleanroomMC/GroovyScript/commit/9dba8cb33289aad4da60e0670234dabbc289825c)]*
- Groovy property getter *[commit by [@brachy84](https://github.com/brachy84) in [24f78bd](https://github.com/CleanroomMC/GroovyScript/commit/24f78bd484aaa0d1628c143e1a8e55cb1b3bd579)]*
- Mekanism gas ingredient support *[commit by [@brachy84](https://github.com/brachy84) in [91756cb](https://github.com/CleanroomMC/GroovyScript/commit/91756cb095fb99bf1a231e58c1cf49e94911b5dd)]*
- Reloadable mekanism recipes *[commit by [@brachy84](https://github.com/brachy84) in [d403ffa](https://github.com/CleanroomMC/GroovyScript/commit/d403ffa5d42e7cbcfab4b0be49dd50e82266b36b)]*
- Reloadable registry improvements *[commit by [@brachy84](https://github.com/brachy84) in [cfc3793](https://github.com/CleanroomMC/GroovyScript/commit/cfc37935cf1f7387eadc32018ebe70707df0f270)]*
- Yeet fluid stack wrapper *[commit by [@brachy84](https://github.com/brachy84) in [5bfd451](https://github.com/CleanroomMC/GroovyScript/commit/5bfd45179cd842215b8077552e9610ad74d57745)]*
- Update gitignore *[commit by [@brachy84](https://github.com/brachy84) in [c668e20](https://github.com/CleanroomMC/GroovyScript/commit/c668e2067bb8b0e6404de405d02a6ceaabfa7cdc)]*
- Yeet itemstack wrapper *[commit by [@brachy84](https://github.com/brachy84) in [2133e8d](https://github.com/CleanroomMC/GroovyScript/commit/2133e8df82659d6d840a46a4e78493b1e68c29cf)]*
- Typo in plugin name *[commit by [@Rongmario](https://github.com/Rongmario) in [3a02173](https://github.com/CleanroomMC/GroovyScript/commit/3a02173426ab24e47314ca123cb37bcc9aa08715)]*
- Pack necessary groovy libraries into output jar *[commit by [@Rongmario](https://github.com/Rongmario) in [9cee7f7](https://github.com/CleanroomMC/GroovyScript/commit/9cee7f7ebb3d94e9947b5a2ccea33c038b5b3c9b)]*
- Generate static imported methods for bracket handlers *[commit by [@brachy84](https://github.com/brachy84) in [7f06aa1](https://github.com/CleanroomMC/GroovyScript/commit/7f06aa1cd2049c18d0bfc468b30d0440564233de)]*
- Event improvements *[commit by [@brachy84](https://github.com/brachy84) in [a980d26](https://github.com/CleanroomMC/GroovyScript/commit/a980d264fc067516eaa6ad8ed901259067b8e4f5)]*
- Fluid ingredient, transformer, closure helper *[commit by [@brachy84](https://github.com/brachy84) in [f38e916](https://github.com/CleanroomMC/GroovyScript/commit/f38e916597f195a5d3b789e375015ab2f50dd6df)]*
- Map bracket handlers to strings *[commit by [@brachy84](https://github.com/brachy84) in [d9afe02](https://github.com/CleanroomMC/GroovyScript/commit/d9afe027106913e2aaa4b3c3a67349bb6a1bb89a)]*
- Ore ingredient bracket handler *[commit by [@brachy84](https://github.com/brachy84) in [a30580d](https://github.com/CleanroomMC/GroovyScript/commit/a30580de662b83cf1cbaf2ebdca9c01e49bf47ed)]*
- Bracket handler now requires <> *[commit by [@brachy84](https://github.com/brachy84) in [4484516](https://github.com/CleanroomMC/GroovyScript/commit/4484516f98ef7d685d81f2c763ce7957c140637f)]*
- Shapeless recipes *[commit by [@brachy84](https://github.com/brachy84) in [488413c](https://github.com/CleanroomMC/GroovyScript/commit/488413c66a41a1eed96f359908551b583dbb690f)]*
- Work on some recipe helpers/wrappers *[commit by [@brachy84](https://github.com/brachy84) in [4d46d5e](https://github.com/CleanroomMC/GroovyScript/commit/4d46d5e08fadd223fab35e37567f333c0c48cfb3)]*
- A few more package bans *[commit by [@brachy84](https://github.com/brachy84) in [4b978ad](https://github.com/CleanroomMC/GroovyScript/commit/4b978adef8afbe1d12b3b8d43e2aad8e6d27e9bf)]*
- Blacklist annotation & ban helper *[commit by [@brachy84](https://github.com/brachy84) in [789a9a1](https://github.com/CleanroomMC/GroovyScript/commit/789a9a1f8a1ef155b02cd77e22867258ccf99d6b)]*
- Some minor changes *[commit by [@brachy84](https://github.com/brachy84) in [3c69fc9](https://github.com/CleanroomMC/GroovyScript/commit/3c69fc90a4a8d297dcdc71199e5851ad16392109)]*
- Remove 4 hours of my life *[commit by [@brachy84](https://github.com/brachy84) in [8fdfc39](https://github.com/CleanroomMC/GroovyScript/commit/8fdfc39f2b71011e324e85e458ff257db73fe1fe)]*
- Load classes by an alias name *[commit by [@brachy84](https://github.com/brachy84) in [f83f65d](https://github.com/CleanroomMC/GroovyScript/commit/f83f65dc346ce7fdafc1e40e92a856ca83ec6e28)]*
- Multiply item stack strings *[commit by [@brachy84](https://github.com/brachy84) in [75aa193](https://github.com/CleanroomMC/GroovyScript/commit/75aa1933de1a5ee41911872144457ac1660b0f10)]*
- String -> ingredient & "BracketHandler" *[commit by [@brachy84](https://github.com/brachy84) in [02ab730](https://github.com/CleanroomMC/GroovyScript/commit/02ab730580a0f1ed8b880381c3e011f68543f68c)]*
- Script run event *[commit by [@brachy84](https://github.com/brachy84) in [c0d984a](https://github.com/CleanroomMC/GroovyScript/commit/c0d984aa9f2063364b72d86d0ea26505c19a2bb2)]*
- Reload jei on script re run *[commit by [@brachy84](https://github.com/brachy84) in [a415564](https://github.com/CleanroomMC/GroovyScript/commit/a4155643803c3d6858c75055d8d78dd5847a759b)]*
- Reloadable forge registries *[commit by [@brachy84](https://github.com/brachy84) in [9784157](https://github.com/CleanroomMC/GroovyScript/commit/97841576cbcc7e33920178fe615f752d05d5ebd1)]*
- Network stuff *[commit by [@brachy84](https://github.com/brachy84) in [b449c2b](https://github.com/CleanroomMC/GroovyScript/commit/b449c2b61a3c7807e461a6d1c5590080eb1d8f22)]*
- Event system *[commit by [@brachy84](https://github.com/brachy84) in [3a6d5bd](https://github.com/CleanroomMC/GroovyScript/commit/3a6d5bdec60adbac0ad6161a22c4a78efaee6f35)]*
- Log improvements *[commit by [@brachy84](https://github.com/brachy84) in [d85e509](https://github.com/CleanroomMC/GroovyScript/commit/d85e509ba988f406973761fb952a62afb20c687d)]*
- Use org.kohsuke.groovy because it works *[commit by [@brachy84](https://github.com/brachy84) in [81a4087](https://github.com/CleanroomMC/GroovyScript/commit/81a4087d281c64bf5bccde4a2aacd32dcb2368a1)]*
- Custom logger + file *[commit by [@brachy84](https://github.com/brachy84) in [4c19c4b](https://github.com/CleanroomMC/GroovyScript/commit/4c19c4b23c316ae41fa4fc68854254a0b0efb0e8)]*
- Custom sandbox + constructor & method transformer *[commit by [@brachy84](https://github.com/brachy84) in [cfa583c](https://github.com/CleanroomMC/GroovyScript/commit/cfa583c5f8436cbaede53c193a54b861c2631e9f)]*
- Base *[commit by [@brachy84](https://github.com/brachy84) in [9420da1](https://github.com/CleanroomMC/GroovyScript/commit/9420da111d317b043e61ce77d4ef707b0a5f6ebb)]*
- Initial commit *[commit by [@brachy84](https://github.com/brachy84) in [54cff6b](https://github.com/CleanroomMC/GroovyScript/commit/54cff6be21b4217786d2e2997c7db9fa2c525b5e)]*

### First-time Contributors

- **[@Testure](https://github.com/Testure) made their first contribution!**
- **[@ALongStringOfNumbers](https://github.com/ALongStringOfNumbers) made their first contribution!**
- **[@Wong-Innovations](https://github.com/Wong-Innovations) made their first contribution!**
- **[@MinmusxMinmus](https://github.com/MinmusxMinmus) made their first contribution!**
- **[@Rongmario](https://github.com/Rongmario) made their first contribution!**
- **[@ISurrealI](https://github.com/ISurrealI) made their first contribution!**


