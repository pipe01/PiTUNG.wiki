# Creating a simple mod

## Requirements
* [Visual Studio 2017](https://www.visualstudio.com) (older versions may or may not work)

## Preparation

First, make you already have a PiTUNG binary. If you don't, see [this wiki page](Getting-a-PiTUNG-binary).

## Setting up Visual Studio

Open Visual Studio and create a new .NET Framework library project.

Once the project is loaded, open the project properties and set the target .NET framework version to **v3.5**.
Then, add these references to the project: `Assembly-CSharp.dll`, `PiTung Bootstrap.dll`, and (optionally) `0Harmony.dll`. All of these can be found in the output folder of your PiTUNG build.

```C#
using PiTung_Bootstrap;
using PiTung_Bootstrap.Console;
using System;
using UnityEngine;

public class MyMod : Mod
{
    public override string Name => "Your mod name goes here";
    public override string Author => "your name";
    public override string PackageName => "me.name.ModName"
    public override Version ModVersion => new Version(1, 0, 0);

    protected override KeyCode[] ModKeys => new[] { KeyCode.O };

    private static bool Pressed;

    public override void OnKeyDown(KeyCode keyCode)
    {
        Pressed = true;
    }
    
    public override void OnGUI()
    {
        ModUtilities.Graphics.DrawText("Hello world!", new Vector2(5, 5), Color.green);

        if (Pressed)
            ModUtilities.Graphics.DrawText("You pressed O", new Vector2(5, 15), Color.green);
    }
}

[Target(typeof(BehaviorManager)]
public static class BehaviorManagerPatch
{
    [PatchMethod]
    static void Awake(BehaviorManager __instance)
    {
        IGConsole.Log("Hello debug!");
    }
}
```