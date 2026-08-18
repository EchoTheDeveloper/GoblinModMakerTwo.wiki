# Installing GMM, BepInEx, and GoblinManager
1. To get started, install the latest version of Goblin Mod Maker [here](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/releases/)
2. After downloading the zip file, unzip it and open `GMMLauncher.exe`.
3. On open you should get a popup asking if you would like to install or reinstall (if you already have it installed in Isle Goblin folder) [BepInEx](https://github.com/bepinex/bepinex)
4. After that you should get a popup asking to install or update GoblinManager. If you do not get the popup it is most likely because you already have GoblinManager installed and on the latest version. ***If neither popup showed up, you can go into Settings and force install BepInEx and GoblinManager***

# Updating GMM, BepInEx, and GoblinManager
Not yet added https://trello.com/c/6xVKzg68/54-create-an-update-service-to-check-for-and-update. Until then you have to do it the old fashioned way which means deleting the old GMM and finding the latest one on Github releases and installing that. If you do that please be careful to not delete the Mods folder, just drag and drop the mods folder from the old GMM into the new one. Along with that, if you have any custom themes or have modified existing ones, you should migrate those aswell. The update service will eventually take care of all of this

# Creating your first mod
1. *See [Creating a New Mod](https://github.com/EchoTheDeveloper/GoblinModMakerTwo/wiki/Mod-Development#creating-a-new-mod) to get started*
2. When the code editor opens, you'll be greeted by your mod, which will only contain one file. This is the main file of your project and is where your mod connects to GoblinManager. 
3. *See [Using The Code Editor](Using-The-Code-Editor) to learn about how to use the code editor*.
4. *Also see [Using GoblinManager]() to learn about Goblin Manager in your mod*
5. The main file with have the following logic.
### Main File Template Snippet Explaination

* `[BepInDependency("GoblinManager", BepInDependency.DependencyFlags.HardDependency)]` This requires that Goblin Manager be installed for the plugin to run
* `[BepInPlugin("gmm.Test", "Test", "1.0.0")]` This is the information of your Mod. It is used in the Goblin Manager UI. It also allows other mods to reference your mod via the GUID (the 1st argument). For example, the line above uses the GUID of Goblin Manager, "GoblinManager," to place a dependency on it.
* `[ModDescription("This is the test mod")]` Description of your mod used in Goblin Manager UI
* `public class Test : Mod` Establishes your main mod file's class, which inherits the [Mod]() class from Goblin Manager
* `public override void OnModLoaded(AssetBundle bundle)` This method is executed on mod loaded. It is useful for checking if your mod was successfully loaded.

<details> <summary>Full Snippet</summary>
<pre lang="csharp">
[BepInDependency("GoblinManager", BepInDependency.DependencyFlags.HardDependency)]
[BepInPlugin("gmm.Test", "Test", "1.0.0")]
[ModDescription("This is the test mod")]
public class Test : Mod
{
    public override void OnModLoaded(AssetBundle bundle)
    {
        Debug.Log("Test Loaded");
    }

    private void Awake()
    {
        Harmony.CreateAndPatchAll(typeof(Test));
    }
}
</pre>
</details>
