# Menu bar 
## File
| Action | Shortcut | Function | 
|  ---   |   ---    |    ---   |
| **Save Project** | `Ctrl+Shift+S` | Saves project|
| **New Project** | `Ctrl+Shift+N` | [New Project popup](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/wiki/Mod-Development#new-mod-popup) |
| **Open From Existing** | `Ctrl+O` | [Open Existing Project popup](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/wiki/Mod-Development#open-from-existing) |
| **Open From File** | `Ctrl+Shift+O` | [Open Project From File popup](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/wiki/Mod-Development#open-from-file)|
| **New File** | `Ctrl+N` | [New File popup]() |
| **New Folder** | `Ctrl+M` | [New Folder popup]() |
| **Save File** | `Ctrl+S` | Saves active file |
| **Open Decompiler** | None | [Decompiler Info]() |
| **Exit** | `Ctrl+Q` | Quits project|
## Edit 
| Action | Shortcut | Function |
|---|---|---|
| **Undo** | `Ctrl+Z` | Typical Undo |
| **Redo** | `Ctrl+Y` | Typical Redo |
| **Copy** | `Ctrl+C` | Typical Copy |
| **Cut** | `Ctrl+X` | Typical Cut |
| **Paste** | `Ctrl+V` | Typical Paste |
| **Select All** | `Ctrl+A` | Typical Select All |
| **Find** | `Ctrl+F` | Finds occurrences of provided text in open tab |
| **Replace** | `Ctrl+H` | Allows you to replace occurrences of given text with different text |
| **Go To Line** | `Ctrl+G` | Goes to line : column |
| **Go To Definition** | `F12`, `Ctrl+Left Mouse Button` | Goes to definition. If the definition is not in your project, the file will be decompiled and added as another tab. <br> Find more information about decompiling [here]() |
## Mod
| Action | Shortcut | Function |
|---|---|---|
| **Configure Mod** | `Ctrl+Alt` | [Configure Mod popup](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/wiki/Mod-Development#configure-mod-popup) |
| **Create Harmony Patch** | `Ctrl+Alt+H` | [Create Harmony Patch popup](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/wiki/Mod-Development#harmony-patches) |
| **Create Config Item** | `Ctrl+Alt+C` | [Create Config Item popup](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/wiki/Mod-Development#config-items) |
| **Create Keybind** | `Ctrl+Alt+K` | [Create Keybind popup](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/wiki/Mod-Development#keybinds) |
## Build
| Action | Shortcut | Function |
|---|---|---|
| **Build And Install** | `Ctrl+B` | [Build and install mod]() |
| **Quick Build** | `Ctrl+Shift+B` | [Quick Build](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/wiki/Mod-Development#quick-build) |
| **Create Mod Files** | None | [Create Mod Files](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/wiki/Mod-Development#create-mod-files) |
| **Revert Csproj file** | None | [Revert Csproj file](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/wiki/Mod-Development#revert-csproj-file) |
## Settings
| Action | Shortcut | Function |
|---|---|---|
| **Settings** | `Ctrl+,` | [Settings Window]() |
| **Reload Visuals** | None | Reloads the theme |
## Help
| Action | Shortcut | Function |
|---|---|---|
| **Documentation** | `F1` | Opens the wiki |
| **About** | None | Goes to the Github Repo |

---

# Using the File Tree
## Context Menu
| Action | Function |
|  ---   |   ---    |
| New File | [New File popup]() |
| New Folder | [New Folder popup]() |
| Rename | Renames selected item |
| Open In Explorer | Opens selected item in explorer |
| Delete | Deletes selected item |

## Appearance
* Can be hidden via settings
* You can also resize the tree using the resizer located between it and the code editor

## Shortcuts
| Shortcut | Function |
|  ---   |   ---    |
| `Middle Mouse Button` | Opens file in new tab |

---

# Using Tabs
## How they work
* Each tab has its own data containing information about the file and it's contents. 
* There can only be one of every file open at a time. But I acknowledge that would be inconvenient in a split tab setting, so when split tab is added, I'll be sure to work on a linked tab system where there is a central tab containing the information about the file, then a linked tab will still appear as a tab, but everything is routed to that other tab. This will hopefully prevent syncing problems. No clue if it will actually work tho.

### Decompiled Tabs
* ***See [Decompiled Tabs]()***

## Shortcuts
| Shortcut | Function |
|  ---   |   ---    |
| `Ctrl+W` | Close Open Tab |
| `Ctrl+Shift+T` | Reopen last closed tab |
| `Middle Mouse Button` over tab | Close tab |

---

# Decompiling

## The Decompiler
* **Path:** `File > Open Decompiler`
* The Decompiler will decompile every file related to Isle Goblin
* I plan for some improvements to be added, such as searching, filtering, and maybe docking in the code editor.

## Decompiled Tabs
* Decompiled tabs can be opened by `F12`, `Ctrl+Left Mouse Button` over a symbol, or `Edit > Go To Definition`
* Decompiled tabs will contain a `@` at the beginning of the tab and have no file extension (e.g. `.cs`)
* There will also be a tooltip when you hover over a decompiled tab containing information about the source, the assembly, and the MVID