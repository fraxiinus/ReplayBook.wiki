Having a problem that is not described here? Check the `logs` folder were you saved ReplayBook for any error logs. Create a new [issue](https://github.com/fraxiinus/ReplayBook/issues) or message the [Discord server](https://discord.gg/c33Rc5J).

# Index
* [Trying to play a replay causes a Bugsplat](#trying-to-play-a-replay-causes-a-bugsplat)
* [ReplayBook will not open](#replayBook-will-not-open)
* [ReplayBook is not saving settings](#replayBook-is-not-saving-settings)
* [Playing replays crashes with missing stub.dll](#playing-replays-crashes-with-missing-stub.dll)

## Trying to play a replay causes a Bugsplat
Check that you have the locale set correctly for your League of Legends executable. By default, ReplayBook uses the locale you selected during the setup process. If you game is in a different locale, you need to tell ReplayBook by going to the settings (Gear icon) -> Executables -> Edit your executable under `Register Executables` and change the `Locale` value to your language.

## ReplayBook will not open
Go to where you saved ReplayBook and delete the `cache` folder. If that doesn't work try deleting `appsettings.json` and `executablesettings.json`. You will lose your settings, but it may fix the problem.

## ReplayBook is not saving settings
Check if the ReplayBook folder is read-only. ReplayBook needs to be able to create and edit files in that folder in order to save its settings.

## Playing replays crashes with missing stub.dll
In order to play replays, ReplayBook needs the entire League of Legends installation, not just `League of Legends.exe`. To make sure your installation is complete, you can try re-installing the game, or downloading someone else's backup.