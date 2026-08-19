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
