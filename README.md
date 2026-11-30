# Apple and Ash: Windows downloads

**Apple and Ash** (working title: *Escape!*) is a fantasy adventure that starts with an escape from a dark
dungeon and grows into a living world with villages, seasons, quests, crafting and more. It can be played in
English or German.

This repository only hosts the **Windows builds** for testers. The game itself is developed in a separate,
private repository.

## Download

**[Escape-Windows.zip](https://github.com/devilbane/apple-and-ash-releases/releases/download/windows/Escape-Windows.zip)**
(always the newest build; the release is called "windows").

1. Download `Escape-Windows.zip` and unpack it anywhere (not inside the zip viewer).
2. Start **`Escape.exe`**. This is the launcher: it checks for a newer version, downloads it with a progress
   bar and starts the game with **Play** (or Enter).
3. From then on the launcher keeps the game up to date by itself. Without an internet connection the
   installed version starts.

Saved games live in `%APPDATA%\Godot\app_userdata\Escape!` and are never touched by updates.

### Windows SmartScreen

The builds are not code-signed, so Windows may show "Windows protected your PC". Click **More info**, then
**Run anyway**. This only appears the first time.

## Reporting bugs

Please open an issue here and describe what happened and what you were doing. If the game crashed or
misbehaved, attach the log file `godot.log`:

1. Press `Win + R`, paste `%APPDATA%\Godot\app_userdata\Escape!\logs` and press Enter.
2. Attach `godot.log` (the newest one) to the issue. Crash dumps (`*.dmp`) from the game folder help too.

## Credits

Game design, code and art by Devilbane, built with the [Godot Engine](https://godotengine.org/) (MIT license).
Music and further credits are listed in the game under **Credits**.
