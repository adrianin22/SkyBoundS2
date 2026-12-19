# Skybound SMP Season 2, v2.85

Added:
- Create Plastics (polymer pellets, filament, 3D printed figurines, dyed pipes and furniture).
- Create: Frogport Reworked (more configurable and reliable Frogports).
- Create: Horns n Whistles (bells, horns and foghorns for trains and Aeronautics vehicles).
- Skybound Statue, statues of players built from blocks.
- Ok Zoomer, a zoom key (client).
- Growth Factory Light: place them in a line, wire one end, and they grow crops up to 15 blocks below.

Removed:
- Aero Cockpit, it cost a lot of frame time. Its blocks and items are gone from the world.
- Create Springs, Create Clothes, Style and Threads, Deco Illuminated and Chapters. Their blocks and items are gone from the world.
- Bathymetry (client).
- Railways Untold.
- Let It Walk Propulsion Fix, it crashed the world. Walkers in Jet mode push against thrusters again.

Fixes:
- Fixed RAM slowly filling up after changing dimensions several times.
- Fixed holding a Suit Yourself hat blanking the inventory, JEI and titles, the hat now shows as a plain item in slots and in your hand.
- Fixed trains derailing on wide curves at speed.

Changes:
- Updated 49 mods, among them Create Engines, Create Train Parts, Supplementaries, Collective, Sound Physics, Simple Voice Chat and Discord Chat.
- Malahit Monitors can now be placed horizontally, on floors and ceilings.
- Growth Lamps now use 480 W at 240 V (was 120 W) and grow faster with higher voltage, up to 233 V.
- Bulk Haunting Dragon's Breath now has a 12.5% chance to give a Ghast Tear.
- The Potato graphics preset now also turns off shaders, sound physics and many heavy particle and light effects, Default brings them back.


# Skybound SMP Season 2, v2.84

Added:
- Growth Lamp, speeds up crops in front of it, powered by Electro Energetics and Voltworks wires.

Removed:
- Create: Power Grid. Its blocks and items are gone from the world.

Fixes:
- Fixed a memory leak with oxidized blocks that filled up RAM in long sessions.

Changes:
- The menu for keys shared by several actions now only opens on the keys you choose in Options, Skybound, Choose shared keys. None are chosen by default.


# Skybound SMP Season 2, v2.83

Removed:
- Tizio's Space Project and its AeroShips addon. Their blocks and items are gone from the world.
- AeroPortals, ships can no longer travel through portals.
- Visual Creative Tab Editor.
- Sinytra Connector and Forgified Fabric API (faster startup, less RAM).

Changes:
- AeroCockpit weapons are disabled. The rest of the cockpit parts still work.
- Chromeware skill shards, Data Shard, Body Pod and Identity Scrambler are disabled.
- The Petrol's Parts Redstone Programmer is disabled.
- Suit Yourself and AeroCockpit cannot be used in the build dimension.


# Skybound SMP Season 2, v2.82

Fixes:
- Fixed the Create Big Cannons cast iron recipes.

Changes:
- New mod: Suit Yourself, build a suit out of blocks and wear it.
- New mod: AeroCockpit, cockpit instruments and controls for ships.
- New mods: Create: Station Ahead, Create: Towables and Petrol's Parts.
- New mod: Tizio's Space Project with its AeroShips addon. Space travel is locked for now.
- New block: Slidy Copycat, a copycat that slides like ice.
- Chromeware updated to 1.4.3, with new implants and quickhacks. Their recipes follow the harder server recipes.
- Removed Estrogen, Create Estrogen, PowerChip, Create Station Essentials, Automated Logistics, Gravity Changer, Beat Lamp, Create Underpressure, LittleTiles, Immersive Computing and Create Autonavigation. Their items and blocks are gone.
- Removed WaterMedia (unused video library, 150 MB smaller download).
- Removed WI-Zoom and Inventory Management.
- Updated around 30 mods, including Create Radar, Jade, Quark, Supplementaries, Sophisticated Backpacks, FTB Chunks and FancyMenu.


# Skybound SMP Season 2, v2.81

Fixes:
- Fixed a crash that could close the game after a few minutes or when opening the inventory, caused by Java running out of space for compiled code.
- Steadier FPS in bases with many chests and machines.
- Beacons check their beam less often, which lowers their FPS cost.
- Collision checks near ships do less work.

Changes:
- Far away Create machines update less often on your screen, for steadier FPS in big bases. Nearby machines look the same and production is not affected.
- A beacon beam can take up to 1 second to follow a change.
- New option in the Skybound launcher window, "Use Skybound JVM arguments". It is on by default and it applies the crash fix, so keep it on unless you use your own Java settings.
- If the launcher window asks you to close the launcher and open it again, do it once so the new settings apply.


# Skybound SMP Season 2, v2.80

Removed:
- Create Mechanical Drive. Its blocks and items are gone from the world.
- Create Infinite Railways. Its blocks and items are gone from the world.
- Pantographs and Wires. Its blocks and items are gone from the world.
- Beach Ball can no longer be crafted. Balls you already own stay.

Fixes:
- Fixed a crash when someone near you was morphed into a pig.
- Fixed a duplicated ring when leaving the build plots.
- Fixed new and regenerated chunks not matching the terrain around them (Lithosphere back to 1.8.2).
- Fixed rare freezes caused by the audio driver.
- Fewer stutters when new blocks, items and furniture come into view.
- Chat emoji and images no longer stutter the game while loading.
- Less memory used after changing dimension.
- Lower server memory use when ships and contraptions load and save.
- Screenshots (F2) show the chat line and the Send to chat button again for players with Essential.

Changes:
- Coloured light from Create Lightworks lamps is off by default, a big FPS gain near many lights. Turn it back on in the Lightworks client config.
- Lower game memory use: smaller world map image cache, music streamed instead of loaded whole, lighter mod loading.
- Ender pearls vanish after 30 s in flight or 3 s nearly still (no pearl stasis).
- Walkers and constructs can no longer carry creative or banned blocks.
- Propulsion Liquid Burner recipe uses a Blast Furnace instead of a Blaze Burner.
- New recipe for the Ion Thruster.
- Rockcutting Wheel takes mining enchantments.


# Skybound SMP Season 2, v2.79

Added:
- Copycat Thin Pane, a very thin copycat pane that connects to other thin panes.
- Create Waxed Up, Create Mechanical Drive and High Curve Rails.
- Create Food sandwiches now stack to 64.

Removed:
- Lightspeed: about 450 MB less RAM, the game takes about 15 s longer to start.
- Skyblocks (heavy sky rendering cost). Its blocks are gone from the world.
- Fast Item Frames.

Updated:
- Create Propulsion 2.1: thrust is now shown in pN (ComputerCraft values change too), tilt adapters are deprecated, wings become copycat wings, new RCS thrusters.
- Create Aeronautics, Create High Skies, Loconautics, Gadgets and Gizmos, Create Lanterns, Create Food, Kaleidoscope Cookery, Addictives, Analog Audio.
- Let It Walk 1.0 with Walker Pistons and Walker Convoys.
- Simple Voice Chat, Sound Physics Remastered, JEI, Schematic Checker, Create Sky, Quark, Sophisticated Backpacks, FancyMenu and about 40 more.

Fixes:
- Fewer stutters from the world map and from large particle bursts.
- Smoother frames near many thrusters and while wearing goggles.
- Clouds and other settings you changed are no longer reset by an update.

Changes:
- New installs and updates set the recommended RAM for your PC once per version.


# Skybound SMP Season 2, v2.78

Fixes:
- Fixed the world rendering completely black for some players, only the HUD was visible.


# Skybound SMP Season 2, v2.77

Removed:
- Chunky and ChunkyBorder (client), they did nothing when playing on the server.
- WWPG. PG and CEE devices need couplers again.

Better FPS:
- Much lower RAM usage: about a third fewer block states are loaded into memory.
- Higher FPS while flying and around big builds.
- Ships out of view are no longer rendered.
- For the best performance, turn on Potato mode.

Changes:
- Let It Walk, Walker Pistons and Weighted Copycats can now be used in dimension build plots.
- Let It Walk and Walker Pistons show again in the creative tabs.


# Skybound SMP Season 2, v2.76

Removed:
- Kerria (client), it caused log spam and a world map crash.

Better FPS:
- Clouds are thinner and far clouds are off by default.
- Potato mode now also turns off the sky clouds.

Fixes:
- Fixed the minimap flickering.
- Star Archive rewards now show the € symbol.
- Fleet Beam is now visible from far away.


# Skybound SMP Season 2, v2.75

Removed:
- Create Lighting, LambDynamicLights and Contraption Lights (client, FPS).

Better FPS:
- Photon dynamic lights, shadows and volumetrics off by default.
- Lighter waterfall particles and cheaper ship shading.

Fixes:
- Star Archive unlock sound no longer plays for nearby players, and plays once when several stars unlock together.
- Contract stars in the Star Archive now count your completed contracts.

Changes:
- New "Unlock sound: ON/OFF" button in the Star Archive, next to "Pinned HUD".
- Weighted Copycats are cheaper: the first tier takes 4 iron ingots and a copycat panel (gives 4), each next tier takes 2 of the previous one plus one material.


# Skybound SMP Season 2, v2.74

Removed:
- Distant Horizons is no longer part of the pack (the server stopped sending LODs); if you still have it, deleting it from your mods folder gives a lot of FPS and RAM back.

Better performance:
- Smoother FPS: the garbage collector settings were retuned, far fewer full freezes while flying or near big factories.
- Memory is now set automatically from your PC's RAM, unless you changed it yourself.


# Skybound SMP Season 2, v2.73

Added:
- Wide & Narrow Gauge Bogeys (new train bogey sizes for Create trains).
- Bank Services: player transfers (1% fee), transaction history, team account, weekly orders and loans.
- Star Archive astrolabe: 300 achievements across 6 constellations that pay spurs.
- Pet Corral: penned pets give area buffs. Crafted in the mechanical crafter with andesite alloy, logs and hay.
- Global contracts now have a per team daily cap, so every team gets a share.

Removed:
- 5 unused libraries (CodeChickenLib, SmartBrainLib, AzureLib, Cristel Lib, MaFgLib).

Better performance:
- Much faster game start, roughly half the loading time before the title screen.
- Lower RAM use while loading resources (client).
- The updater now sets tuned garbage collector flags, unless you already picked a different GC.

Changes:
- Create Big Cannons: Going Ballistic updated to 0.3.3, more realistic ballistics.
- Pets reworked: Bee castes, riding and Mega Plush; Mothling, Cogling and Wispkin rebalanced.
- Immersive Furniture updated to 0.5.0.
- Title screen cleaned up.


# Skybound SMP Season 2, v2.72

Added:
- Fleet panel (/fleet or keybind): see your own ships and redstone links, their positions and status (Sable Watch).
- Weighted Copycats: copycat blocks with a fixed ship weight from 8 to 350 kpg.
- What's new screen after each update with the latest changes.
- Skybound Settings button in Options, with the shared key menu and Potato mode toggles.
- Shared key menu: when one key has 2 or more bindings, a radial menu lets you pick the action.
- Server status on the title screen (players online, ping, click to join) and a new loading screen while joining.

Removed:
- Better Biome Blend (client), Sodium already handles biome blending.

Changes:
- Graphics are back to normal by default. Potato performance mode is now only applied when you turn it on in the launch window or in Options, Skybound. Everyone is reset to normal once with this update.
- Potato mode now also caps render distance at 8, switches to Fast graphics, turns off mipmaps, clouds, entity shadows and biome blend, lowers particles and entity distance, and skips ticking entities you cannot see. Turning it off puts your previous settings back.
- The world map keeps fewer regions in memory, which lowers RAM use.
- /commands now lists /fleet.


# Skybound SMP Season 2, v2.71

Added:
- Create: Extra Copycats (new copycat blocks).

Removed:
- Create AeroFreight. Its blocks and items are gone from the world.
- Spanish Cantilevers and Aero Encased Pipe. Their blocks and items are gone from the world.
- Giant Cogwheels. Its blocks and items are gone from the world.

Fixes:
- Fixed singleplayer worlds kicking with "Invalid player data".
- The Tiny Rider now moves with the bee instead of floating still.

Changes:
- Create performance mode (Sodium video settings, Skybound page) and the Create Tick Control Potato profile are now on by default. Applied once, you can change them afterwards.
- Faster startup: Veil shader preparation uses more CPU threads and is cached between launches.
- The launch window has a new "Potato performance mode" toggle.


# Skybound SMP Season 2, v2.70

Fixes:
- Fixed a crash on AMD graphics when the new clouds load.
- Train tracks no longer turn invisible.
- Let It Walk and Walker Pistons items show in JEI again.
- JEI now uses the pack's settings on new installs.

Changes:
- APHE and Canister medium cannon cartridges can now be made.
- HE and APHE rockets are now crafted with packed gunpowder.
- APDS autocannon rounds can no longer be crafted.
- Cerisene can no longer be refined into oil products, napalm or biodiesel.
- Clouds now sit higher, at Y 300.
- Title screen shows the vanilla panorama and Minecraft logo again.
- Audio dependencies for radios install automatically.
- Contract Board rewards lowered, global contracts need much more.


# Skybound SMP Season 2, v2.69

Fixes:
- Fixed a crash on startup (KubeJS TFMG).
- LittleTiles rolled back to the previous build, the newer one crashed the server.


# Skybound SMP Season 2, v2.68

Added:
- Create: Engine Engineer (build your own engines).
- Contract Board, daily personal, global and team delivery contracts that pay spurs.
- Command menu, open /commands for a clickable menu of every command you can use.
- Invisible Block, a solid block you cannot see, for builds.
- Willow and flowering willow wood sets.
- Create Offroad: Narrow Roads (compact wheel mounts for small cars), credits to Novi1i.
- Create: Skys (3D clouds and local storms).
- Create: Oxidation (Create copper machinery now oxidizes, can be waxed and scraped).
- Living Wind, LittleTiles Create compat, Walker Pistons, Create Airspace, Deco Illuminated.
- Pantographs and Wires (with Spanish cantilevers), Linear Engineering, Infinite Railways.
- Giant Cogwheels, Create Lighting, World Wide Power Grid, Schematic Folders (client).
- Lift n Load is back.
- Let It Walk is back with Skybound recipes.
- New pets.
- pctype API on every computer: pctype.get() returns "tablet", "pocket", "turtle" or "computer".

Removed:
- Create: Step Up, replaced by Let It Walk. Its blocks and items are gone from the world.

Fixes:
- Performance and bug fixes for Sable ships, MALAHIT, Tracks+ and CBC Modern Warfare recipes.
- Fixed collisions with distant contraptions.
- Going Ballistic rolled back to 0.3.1, shells fly like before.
- Removed old unused textures and files, smaller download.

Changes:
- Loconautics updated to 0.1.3 (train performance fixes), experimental features enabled (boilers, diesel, industrial fluids, screw link, handbrake).
- 60+ mods updated.
- Recipe and JEI cleanups.


# Skybound SMP Season 2, v2.67

## Fixes
- When Mojang's login servers fail, the disconnect screen now shows a short message instead of a whole web page, and always has a Back to Title Screen button.

---
Older versions: see changelog_archive.md in the pack repo.
