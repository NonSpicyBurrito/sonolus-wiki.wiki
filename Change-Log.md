Change Log
===

0.5.8
---

* Added importing collection with files.
* Added configurable combo color for All Perfect/Full Combo/Pass/Fail.


0.5.7
---

* Added configurable UI visibility.
* Added configurable UI animation for combo and judgment.
* Added judgment error.
* Added configurable judgment colors.
* Added configurable judgment error colors.
* Added bold combo number and show zero combo.
* Fixed alpha not working for combo and judgment.
* Fixed incorrect Miss values on accuracy graph.


0.5.6
---

* Added accuracy scoring.
* Added configurable metrics: arcade score, accuracy score, life, perfect rate, and error heatmap.
* Added accuracy graph and details in result screen.
* Improved in game UI font and coloring.
* Fixed error and memory leak.


0.5.5
---

* Added background configuration: blur and mask.
* Added pressing back button on Android triggers in-app backing.


0.5.4
---

* Added app update check.
* Added transform capability to skin.
* Improved loading progress bar.
* Fixed level and server audio offset causing **PlayScheduled** to desync.
* Fixed level and server audio offset not taking into account level speed.


0.5.3
---

* Increased engine version number.
* Added update collection item.
* Added infinite pagination support.
* Added anti-aliasing value to Level Data block.
* Added **terminate** callback.
* Added **HasSkinSprite**, **HasEffectClip**, and **HasParticleEffect**.
* Added offsets section in level configuration.
* Added engine configuration.
* Improved level configuration.
* Changed memory blocks to memorize initial values after **preprocess** callback.
* Changed **Switch**, **SwithWithDefault**, **SwitchInteger**, and **SwitchIntegerWithDefault** to return executed branch.
* Changed bucket index in Level Input block to start at 0th, with initial value -1.
* Removed vertical align in Level UI block.
* Fixed saving collection items to another collection.
* Fixed **PlayScheduled** may desync due to large offsets.


0.5.2
---

* Added deleting/ordering items in collections.
* Added confirmation to various actions.
* Added manage repository and cache.
* Improved FPS counter accuracy.
* Fixed critical issues with iOS build.
* Fixed missing debug menu features.


0.5.1 (1)
---

* Fixed critical issues with iOS build.
* Fixed issue with configurations sometimes not saving.

Known issues:
- Missing cache and repository control.
- Missing debug mode pause menu features.


0.5.1
---

* Added collection (favorite/offline mode)
* Added performance and judgment graph detail pages.
* Added skin/background/SFX/particle/engine info pages.

Known issues:
- Missing cache and repository control.
- Missing debug mode pause menu features.


0.5.0
---

* Complete rewrite.
* Improved UI/UX.
* Added themes.
* Added level info.
* Added the ability to use resources from other servers.
* Added FPS counter to debug mode.

Known issues:
- Missing cache and repository control.
- Missing skin, background, effect, particle, and engine info page.
- Missing graph details page.
- Missing debug mode pause menu features.


0.4.8
---

* Added tutorial.
* Fixed inconsistent rendering order using CPU particle system.
* Fixed UI rotation not resetting.


0.4.7
---

* Added debug mode in Settings which enables debug tools in pause menu.
* Added **IsDebug**, **DebugPause**, and **DebugLog** functions.
* Fixed incorrect default values in Settings.
* Fixed score precision issue.


0.4.6
---

* Added life system.
* Added score and life system customization using **Level Score**, **Level Life**, and **Archetype Life** blocks.
* Added Fail/Pass/Full Combo/All Perfect animation in result screen.
* Moved bucket windows to **Level Bucket** block.
* Normalized maximum score to 1,000,000.


0.4.5
---

* Added **DrawCurvedL**, **DrawCurvedR**, **DrawCurvedLR**, **DrawCurvedB**, **DrawCurvedT**, and **DrawCurvedBT**.
* Added pause menu with control and snapshot.
* Changed to use GPU particle system by default.
* Disabled "Preserve BGM pitch" mixer when audio is a natural speed.
* Fixed particle effect flickering.


0.4.4 (2)
---

* Fixed **DestroyParticleEffect** not working in the same frame as the particle being spawned.


0.4.4 (1)
---

* Fixed **shouldSpawn** using incorrect entity index.


0.4.4
---

* Added preparation system.
* Fixed touch input vw.
* Fixed **MoveParticleEffect** not working in CPU particle system.


0.4.3
---

* Added preserve bgm pitch and option.
* Added graphics quality to Level Data block.
* Fixed touch input starting position and starting velocity.


0.4.2
---

* Added graphics quality option.
* Added safe area protection for notched devices and option to disable it.
* Added CPU based particle system and option to disable it.
* Improved particle system performance by changing particle rendering to affine transformation.
* Fixed particle effect occasional flickering.


0.4.1
---

* Added particle system.
* Added backup API server.
* Fixed inconsistent input processing.
* Fixed too many characters crashing input fields.


0.4.0
---

* Performance improvement with multithreading and Burst.
* Fixed error when effect doesn't have clips.
* Fixed various UI issues.


0.3.8
---

* Updated logo and icon.
* Added preventing device going to sleep during gameplay.
* Added OutIn variations of easing functions.
* Added backup API server support.


0.3.7
---

* Added **Random** and **RandomInteger** functions
* Fixed various UI issues.


0.3.6
---

* Added **Switch** and related functions.
* Added **fit** to backgrounds.
* Improved gameplay UI graphics.
* Moved search and refresh buttons to center.
* Moved first time settings popup to after title screen.
* Fixed performance issue on some Android devices.
* Fixed memory leak when browsing levels.
* Fixed various UI issues.


0.3.5
---

* Added scriptable UI.
* Added score bar UI.
* Added FC and AP color to combo text.
* Added performance and judgment charts.
* Added safe area protection.
* Added update check.
* Added automatic settings popup when playing for the first time.
* Removed automatic offset using **#OFFSET** level option.
* Fixed language list items not being destroyed properly.


0.3.4
---

* Added level author.
* Added localization.
* Added **standard** specification to level options.
* Added **PlayScheduled** function.
* Improved download caching.
* Fixed list loading logic.
* Fixed effect title and subtitle display.


0.3.3.0
---

* Reworked UI.
* Added search.
* Added song preview.
* Improved engine performance.
* Fixed home indicator on iOS.


0.3.2.1
---

* Fixed app crashing due to long gameplay.
* Fixed audio buffer underrun on some iOS devices.
* Fixed tap sound effect still plays at 0 volume.
* Added locking screen orientation during gameplay.
* Added ability to skip rest of the song once level has finished.


0.3.2.0
---

* Rewrote game engine core.
* Fixed **Sign** function.
* Added **GetShifted** and **SetShifted** function.
* Added easing functions.
* Fixed audio buffer underrun on some Android devices.


0.3.1.0
---

* Reworked UI.
* Added caching.
* Fixed memory leak.


0.3.0.1
---

* Fixed crashing issue on iOS.
* Fixed score not resetting on restart.


0.3.0.0
---

* Fixed **Draw** and **Play** not working in some callbacks.
* Added interpolation option to skins.
* Added special **#SPEED** option to level.
* Added percentage display to final stats.
* Added **While** function.
* Added restart.


0.2.0.0
---

* Removed input activations and terminations. Input logic should now be done by engine itself using **touch** callback.
* Changed **touch** callback to be called sequentially.
* Changed **touch** callback Temporary Data.
* Added execution order for sequential callbacks.
* Added Entity Shared Memory, Entity Shared Memory Array, and Temporary Memory blocks.
* Added minimum time distance argument to **Play** function.
* Added global audio and input offset, and are injected into Level Data block.
* Fixed **RemapClamped** function.


0.1.0.1
---

* Initial release.