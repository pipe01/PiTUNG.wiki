This is the most basic mod possible:
```C#
using PiTung_Bootstrap;
using System;
using UnityEngine;

public class MyMod : Mod
{
    public override string ModName => "Your mod name goes here";
    public override string ModAuthor => "your name";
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
    
    [Postfix(typeof(BehaviorManager), "Awake")]
    public static void BehaviorManagerAwake(BehaviorManager __instance)
    {
        ModUtilities.Log("Hello debug!");
    }
}
```