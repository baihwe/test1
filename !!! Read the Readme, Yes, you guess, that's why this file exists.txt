https://www.nexusmods.com/skyrimspecialedition/mods/39113

This preset is fully customizable through the ENB GUI.
Each shader has its own menu and can be tweaked.
Adjust brightness to your taste in the enbeffect.fx.
Strenght of the DoF effect in the enbdepthoffield.fx - Far blur curve and Bokeh shape max size. You can also use ready-made presets, they can be found in the "ADDONS" folder.
Sharpening can be tweaked in the enbeffectpostpass.fx. You can also turn on Luma Sharpening there.
Bloom strength in the enbbloom.fx - "CC: Out white".
You can change the LUT palette in the enbeffect.fx or create your own.



-----------------------------------------------------------------------------------------



!!!!!The Letterbox effect is on by default - You can turn it off, just open the ENB GUI and adjust the Letterbox in the enbeffectpostpass.fx. Why is it on. One simple reason. The detail shadows in ENB are screen space effect, you can just see them appear and disappear frequently, especially at the top and bottom of the screen. !!!!!



-----------------------------------------------------------------------------------------



INSTALLATION:


- Download latest public ENB binaries - http://enbdev.com/download_mod_tesskyrimse.htm, choose the latest version and find a black arrow at the bottom of the page :).
- Copy d3d11.dll and decompiler_46e.dll and paste into your Skyrim SE folder.
- Download and unpack my preset.
- Copy and paste my files from "! Obsidian Weathers ..." into your Skyrim SE main directory.

-----------------------------------------------------------------------------------------

- !!! next steps are required for this version to work properly !!!

!!!Hard requirements!!!

- First. Download and install "Obsidian Weathers and Seasons" - https://www.nexusmods.com/skyrimspecialedition/mods/12125
- Next. Download and install "Enhanced Volumetric Lighting and Shadows" (EVLaS) - https://www.nexusmods.com/skyrimspecialedition/mods/63725, and optional file "EVLaS Skyrim Underside" (if you are not using DynDOLOD).
- Install "SSE Engine Fixes (skse64 plugin)" - https://www.nexusmods.com/skyrimspecialedition/mods/17230. The newer version fixes a bug with loading saves (those from interiors), which has been in the game for 10 years!
- You must install "Skyrim Particle Patch for ENB, SE version" - http://enbseries.enbdev.com/forum/viewtopic.php?f=6&t=1499. Many meshes from the game aren't prepared for ENB. Remember to deactivate or delete "Particle Patch for ENB SSE.esp" file (it's not necessary when you use "ENB Helper SE"), but keep the resources (meshes, textures) installed with this mod.
- Install "Water for ENB" - https://www.nexusmods.com/skyrimspecialedition/mods/37956, "Shades of Skyrim" version with "Darker LOD" option. All water settings have been set specifically for this mod. 
- install "Embers XD" - https://www.nexusmods.com/skyrimspecialedition/mods/37085. Choose the "Orange flames", "Optimized version" and "Disabled Red Glow" and "Reduced Yellow Glow".
- Install all required files from "Rudy ENB Obsidian Weathers ADDONS and REQUiRED Files FOMOD" (Main files section on my mod page).



!!!Soft requirements!!!

- Install "Less Distracting Blowing Snow Effects for ENB Particle Patch" - https://www.nexusmods.com/skyrimspecialedition/mods/36198
- Install "Bright Waterfall Fix for ENB" - https://www.nexusmods.com/skyrimspecialedition/mods/37085. Choose "Water for ENB Particle Patch" and "DynDOLOD Bright LOD Waterfall Fix", if you are using DynDOLOD. There is a darker snow texture in ""Water for ENB Particle Patch" called "fxsnowsoftsub.dds". Replace it later with a defult version from my FOMOD. It's no longer needed because there is snow control in ENB.
- Choose what you need from the "Options" category and "Night eye Version" from "Rudy ENB Obsidian Weathers ADDONS and REQUiRED Files FOMOD". The cloud textures are rather required for this preset to look properly. I think the 2K version will be good enough.


-----------------------------------------------------------------------------------------

- My preset is designed for vanilla cloud textures, that's why I prepared two cloud texture packs, 4K and 2K to choose from. Source is great "Project Clarity" by IconicDeath, textures are AI enlarged and hand tweaked by me.

-----------------------------------------------------------------------------------------


Turn off in game options:

- Screen Space Ambient Occlusion
- Snow Shader
- Lens Flare

A few important things:

- Make sure that DisableFakeLights=true in the "enblocal.ini" file.

- You need to use in-game volumetric rays. Many fog effects and "DVLaSS" mod requires them, make sure that in SkyrimPrefs.ini, "bVolumetricLightingEnable" is set to "1"
- You need to use in-game volumetric rays in the interiors. Make sure that in Skyrim.ini, "bVolumetricLightingDisableInterior" is set to "0"
- You need in-game DoF, "ENB underwater" effect requires it, even if game DoF disabled in the enblocal.ini file.

- Just make sure that in SkyrimPrefs.ini and Skyrim.ini, these lines look exactly like this:

SkyrimPrefs.ini:

[Display]
bSAO_CS_Enable=0
bSAOEnable=0
bEnableImprovedSnow=0
bVolumetricLightingEnable=1
bUse64bitsHDRRenderTarget=1
bDrawLandShadows=1
fGamma=1.0000
iNumSplits=2

[Imagespace]
bDoDepthOfField=1
bLensFlare=0

Skyrim.ini:

[Display]
bVolumetricLightingDisableInterior=0
bEnableSnowRimLighting=0

----------------------------------------------------------

Use BethINI for the ini tweaks - https://www.nexusmods.com/skyrimspecialedition/mods/4875

----------------------------------------------------------



----------------------------------------------------------


Hot Keys in my enblocal.ini :

shift+F12 - disable/eneble effects
shift+Enter - ENB GUI
shift+F7 - DOF on/off
Insert - screenshot - saved in the game folder


----------------------------------------------------------



----------------------------------------------------------


All credits goes to :


- Boris Vorontsov
- JawZ
- Marty McFly
- Tapioks
- MaxG3D
- Kingeric1992
- Jjensson
- Adyss
- Phinix
- Bethesda
- THE SANDVICH MAKER
- lazy4466
- True Draconis
- LonelyKitsuune
- IconicDeath
- isoku
- lKocMoHaBTl
- JonnyWang13
- Mangaclub
- Doodlezoid
- InstantKor
- foreverphoenix
- pamposzek



Sorry for my english, it's not my native language.