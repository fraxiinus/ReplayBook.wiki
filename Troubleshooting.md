Still having problems, or have a problem that is not described here? Check the `logs` folder were you saved ReplayBook for any error logs. Create a new [discussion](https://github.com/fraxiinus/ReplayBook/discussions/new) or message the [Discord server](https://discord.gg/c33Rc5J).

**Index**

- [Play button disabled, cannot play this replay or unsupported](#play-button-disabled-cannot-play-this-replay-or-unsupported)
- [ReplayBook says unsupported, even though patch seems to be loaded](#replaybook-says-unsupported-even-though-patch-seems-to-be-loaded)
- [ReplayBook does not load any replays](#replaybook-does-not-load-any-replays)
- [ReplayBook is not saving settings](#replaybook-is-not-saving-settings)
- [ReplayBook will not open](#replaybook-will-not-open)
- [Playing replays causes a Bugsplat](#playing-replays-causes-a-bugsplat)
- [Playing replays crashes with missing stub.dll](#playing-replays-crashes-with-missing-stubdll)
- [Playing replays crashes with critical error](#playing-replays-crashes-with-critical-error)
- [League of Legends "Failed to open replay. The game will now exit." error](#league-of-legends-failed-to-open-replay-the-game-will-now-exit-error)

## Play button disabled, cannot play this replay or unsupported

![Can not play replay](images/troubleshooting/5_can_not_play_replay.png)
![Unsupported replay](images/troubleshooting/7_unsupported_replay.png)

Make sure you have registered your installation(s) of League of Legends with ReplayBook. **In order to play a replay from an old patch, you need a copy of that exact patch on your computer.** If you do not have a backup, try looking for a download online, or from someone you know.

1. Go to settings (gear icon) -> Executables -> `Add` button under `Executable Source Folders`.
2. Select the folder you store your League of Legends installation(s).
3. Lastly, press the `Scan Folders for Executables` button and your executables should be registered with ReplayBook.

![Add executable folder](images/troubleshooting/6_add_executable_folder.png)

If the scan folder does not work, you can try manually registering your executable in the `Registered Executables` section below.

## ReplayBook says unsupported, even though patch seems to be loaded

Make sure you actually have the patch! ReplayBook names executables by the patch number, but the name does not update if the game updates! The left value is the executable name, while the value on the right is the patch version.

![Patch name screenshot](images/troubleshooting/9_patch_name.png)

## ReplayBook does not load any replays

Add your replay folder to ReplayBook by going to settings (gear icon) -> Replays -> `Add` button under `Replay Source Folders`. Close the settings window and ReplayBook will search your newly added folder.

![Add Replay Source Folder](images/troubleshooting/0_add_replay_source_folder.png)

## ReplayBook is not saving settings

Check if the ReplayBook folder is read-only. ReplayBook needs to be able to create and edit files in that folder in order to save its settings.

![Folder Read Only](images/troubleshooting/1_folder_read_only.png)

## ReplayBook will not open

Go to where you saved ReplayBook and delete the `cache` folder. If that doesn't work try deleting `appsettings.json` and `executablesettings.json`. You will lose your settings, but it may fix the problem.

![Delete temporary files](images/troubleshooting/2_delete_temporary.png)

## Playing replays causes a Bugsplat

Check that you have the locale set correctly for your League of Legends executable. By default, ReplayBook uses the locale you selected during the setup process. If you game is in a different locale, you need to tell ReplayBook by going to the settings (Gear icon) -> Executables -> Edit your executable under `Register Executables` and change the `Locale` value to your language.
If you downloaded a backup from replays.xyz, change the locale to 'EnglishUS en_US'

![Change Executable Locale](images/troubleshooting/3_change_executable_locale.png)

## Playing replays crashes with missing stub.dll

In order to play replays, ReplayBook needs the entire League of Legends installation, not just `League of Legends.exe`. To make sure your installation is complete, you can try re-installing the game, or downloading someone else's backup.

![Missing Executable Files](images/troubleshooting/4_missing_executable_files.png)

## Playing replays crashes with critical error

Double check the League of Legends executable you are using. This error is caused by problems with League of Legends, perhaps a missing file.

If you downloaded a backup from replays.xyz, try extracting it again. If that doesn't work, try downloading it again.

![League Error screenshot](images/troubleshooting/8_league_error.png)

## League of Legends "Failed to open replay. The game will now exit." error

Check the following:

1. Does your Windows username have accent marks (for example: â, ê, ô) or any other special characters?  
If you do, you will need to rename your Windows user folder, or create a new user that does not have any accent marks in the name.
2. Is the replay file corrupted? Try giving it to someone else and see if they can play it successfully.
3. Is the League of Legends installation incomplete? Try using a backup from replays.xyz and see if it works.
