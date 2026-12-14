# Verification

Verified on October 27, 2026 with Unity 6000.3.10f1 on Windows. The Windows x64 standalone build completed successfully. An isolated project copy was used because the original project was open in Unity; the source project and its package manifest remain portable.

The final standalone integration suite passed:

- Ninety simulated seconds in each of Cadet, Courier, and Phantom: jumping, sliding, wall running, and data-cell collection.
- Automatic removal of old course sections; no unbounded section list growth.
- Pause freezes simulation; options returns to pause; resume continues the run.
- Unity UI raycasts and click handlers for the main-menu start action and pause/options navigation.
- Falling ends the run with an off-grid result; obstacle collision ends it with an impact result.
- Named score serialization to PlayerPrefs and rejection of duplicate submissions for one run. Test records were removed from persistent storage after the test.
- All seven menus render. Screenshots in `Screenshots` were visually inspected; slider sizing was corrected before the final build.

The test runner explicitly renders screenshots to a texture because a hidden Windows player can skip its screen back buffer. Normal play uses a screen-overlay Unity UI canvas. The leaderboard screenshot contains a temporary QA record from the test session, not a bundled score.

The test drives the movement simulation and selected UI click handlers programmatically. It does not replace a human keyboard playthrough or listening review of the generated soundtrack. No claim is made that every possible randomized run was exhaustively tested. Modules use the same bounded gaps and compatible landing heights to keep procedural combinations within the tested movement limits.

Build log: `Logs/NeonBuild.log`. Standalone log: `Logs/NeonPlayer.log`. Machine-readable result: `AutomatedTestResult.txt`.
