# Setting up the environment
An AurieSharp mod isn't created by editing game files directly.<br/>
Instead, you create mods using dedicated development environments. AurieSharp only officially supports [Visual Studio](https://visualstudio.microsoft.com/) as the IDE for developing managed mods.

# Creating the project
1. Open Visual Studio.
2. Create a solution with a *Class Library* project.
3. Target .NET 9 - you may need to [download the SDK](https://dotnet.microsoft.com/en-us/download/dotnet/9.0).
4. Reference the ``AurieSharpInterop`` library - [downloadable here](https://github.com/AurieFramework/AurieSharp/releases/).

# Adding code
Next up, we have to add the barebones code required for a mod to run.<br/>
You should have a file created by default. Remove all the code inside of it, and paste the following code inside:
```cs
using AurieSharpInterop;
using YYTKInterop;

namespace ProjectName
{
    internal static class ClassName
    {
        /// <summary>
        /// The mod entrypoint. Called once when the mod is being loaded.
        /// </summary>
        /// <param name="Module">
        /// A unique opaque structure describing the loaded mod.
        /// </param>
        /// <returns>
        /// A status value representing if the method succeeded or not.<br/>
        /// If a mod fails loading, it is promptly unloaded.
        /// </returns>
        public static AurieStatus InitializeMod(AurieManagedModule Module)
        {
            Framework.Print("Hello, world!");
            return AurieStatus.Success;
        }

        /// <summary>
        /// The mod unload routine. Called when a mod is unloaded or hot-reloaded.
        /// </summary>
        /// <param name="Module">
        /// A unique opaque structure describing the loaded mod.
        /// Is the same as the one passed to InitializeMod.
        /// </param>
        public static void UnloadMod(AurieManagedModule Module)
        {
            Framework.Print("Goodbye, world!");
        }
    }
}
```
Here's a quick breakdown of what the code's doing, in-case you're not familiar with C#:
1. ``using XYZ;`` - makes classes available in your code without needing to explicitely name them. See [The using directive](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/using-directive).
2. ``namespace ProjectName`` - creates a dedicated scope for your mod. See [The namespace keyword](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/namespace).
3. ``internal static class ClassName`` - creates your mod's class. You can name the class anything, so long as it contains a public ``InitializeMod`` and ``UnloadMod`` method.
4. ``public static AurieStatus InitializeMod(AurieManagedModule Module)`` - the method called by AurieSharp once your mod gets loaded into the game.
5. ``public static void UnloadMod(AurieManagedModule Module)`` - the method called by AurieSharp when your mod is unloaded or before it is hot-reloaded.

# Loading your mod
To load your mod, you have to first [build the project](https://learn.microsoft.com/en-us/visualstudio/ide/building-and-cleaning-projects-and-solutions-in-visual-studio?view=vs-2022). This produces a ``.dll`` file, which the modloader can then process and load into the game.

After building your project, Visual Studio will output the path to the newly generated file. See the image for more details<br/>
<img width="100%" align="center" height="100%" alt="obrazek" src="https://github.com/user-attachments/assets/62f286ac-8884-47c2-8e1c-fb0d3e36bb15" />

To make the modloader see your mod, you have to place this DLL file inside the ``Managed`` folder inside the ``mods`` directory. If you've got AurieSharp already installed, this folder should already exist and have ``AurieSharpManaged.dll`` placed inside.

After that, launching your game should output the ``Hello, world!`` message into the Aurie Framework console window.<br/>
**Congratulations, you've made your first managed mod!**



