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


# Skybound SMP Season 2, v2.66

## Performance
- Gun animations from NTGL now only update for guns that are actually on screen, and leftover data from dead entities is cleaned up. Big FPS gain around many armed players and mobs.
- Sandevistan no longer costs FPS while it is not active.
- New toggle in Video Settings to switch the Create Ice Cream graphics preset between Performance and Balanced.
- Fewer lighting updates from lights on moving contraptions.
- Dynamic lights now use the fastest update mode.

## Fixes
- Copycat Casing no longer makes the blocks behind it disappear.

## Changes
- Liquid Hydrogen thrusters are stronger (thrust 2.3x to 3.0x), it now beats kerosene.
- Standing in Liquid Hydrogen freezes you, faster than powder snow. Leather armour still protects you from the damage.
- Heavy Water mixing now uses an iron nugget instead of an Ender Pearl.
- Loconautics blocks and items now have dye colour tags.


# Skybound SMP Season 2, v2.65

Added:
- Copycat Casing (Skybound Extras): encase shafts and give them the look of any block.
- Heavy Water.
- Liquid Hydrogen has its own textures and bucket, and more thrust.
- Chromatic Compound, Shadow Steel and Refined Radiance are craftable again.
- Create Submarine floaters can be picked up with sneak and wrench.

Removed:
- Easy NPC. Station NPCs and their shops are gone.
- FTB Quests. The quest book is gone.
- Biomancy, Biofactory, Hemodynamics, Cluttered, Voxelized Furniture, Januszowo Clothes, Saros Road Signs, Display Delight, Droingo's Harpoons, Sticky Wheels, CC Graphics, Local Expanders, Create Blueprinted, AeroEngine, Sable Scale, Space Compat. Their blocks and items are gone from the world.

Better FPS:
- Added Vanillin, Create IceCream, GeckoLib Better FPS, PartiCull and Create Tick Control.
- Removed Create FPS Optimizer, Create Better FPS, Saturn, Noisium, ZFastNoise, AI Improvements, SSRD, Irisveil and Colorwheel.


# Skybound SMP Season 2, v2.64

Added:
- Create: Step Up, mechanical legs for Create Aeronautics builds. Its items are not craftable yet.
- Liquid Hydrogen: freeze TFMG hydrogen in a steel vat with freezers and burn it in thrusters.
- Steel vats can split water into hydrogen and oxygen, and freeze oxygen into thruster oxidizer.
- High Skies gas cells now accept TFMG hydrogen.

Fixes:
- Fixed Quantum Tuner cooldowns (Chromeware).
- Fixed cyber arms with TACZ guns (Chromeware).
- Fixed some Create Food, Addictives and Create Teleporters recipes failing to load.
- Fixed the undyed Industrial Cogwheel not being dyeable (Create: Dreams and Desires).
- Some gameplay blocks that could not be broken can now be mined.

Changes:
- Chromeware updated to 1.2.1.
- Sable Watch updated to 1.2.1.


# Skybound SMP Season 2, v2.63

Added:
- Create: Loconautics, Create trains now run on Sable ships.

Fixes:
- Fixed Vista TVs crashing the game when playing a video (WaterMedia 3.0.1).
- Video playback on Vista TVs loads in the background again with the new WaterMedia, no freeze when the first TV starts.
- Fixed server stutter when Sable ships move near unloaded chunks.
- Less server lag from Create: Tracks vehicles and Hose Pulleys.
- Chat names and prefixes cost less server time.


# Skybound SMP Season 2, v2.62

Added:
- Kerria, faster animated textures (client).
- Jasione, less memory churn and fewer lag spikes from garbage collection.
- Create: Smart Bounds, Create machines skip rendering when they are off screen (client).

Removed:
- Uncharted Seas, Create: Integrated Farming and SN Assets. Their blocks and items are gone from the world.
- Glaidens Vista Improvements (client).

Fixes:
- Fixed missing depth on the Create Lanterns flight aura and Lodestone effects shown on Vista TVs.

Changes:
- The Fishing Net from Create: Integrated Farming now comes with Skybound Extras and works the same, also on Sable ships. Nets placed before are gone, craft new ones with the same recipe.
- Create machines hidden behind walls no longer run their animations on your screen, and Create: Tracks suspension updates less often far away, for better FPS.
- Stack Upgrade Tier 1 can be crafted again.
- Weavers Paradise cosplays and the player plushie are now crafted instead of found in chests. Rename a plushie with a rename token to change its skin.
- The Simulated Rubies Chunk Loader is back in JEI and craftable, placing it is still restricted.
- The Create: Gadgets and Gizmos Smart Vault is no longer available.


# Skybound SMP Season 2, v2.61

Removed:
- Trackwork, Let It Walk, Let It Walk Remote and Create: Construction Site. Their blocks and items are gone from the world.

---
Older versions: see changelog_archive.md in the pack repo.
