Check out the [General Overview](https://github.com/ViliamVadocz/Hivemind/wiki/General-Overview) first, since this gets into more detail.

## Creating a hive

When creating a Java/Kotlin hivemind it is recommended to start from the [Java hivemind template](https://github.com/NicEastvillage/RLBotJavaHivemindTemplate). It is very similar to a normal Java bot. The main differences are that you instead create a class implementing the `Hivemind` interface. Then create a `HivemindManager` that creates your hivemind. And then you open a `HivemindSocketServer`. It will look a bit like this:

```java
HivemindManager hivemindManager = new HivemindManager(team -> new MyHivemind(team));
HiveSocketServer server = new HiveSocketServer(port, hivemindManager);
server.start();
```

And that's it for initialization.

Your hivemind has to implement two methods. `processInput` and `retire`. `retire` is called when your hivemind shuts down, and here you should clean up any resources you are using. `processInput` is where you hivemind logic goes. Here you receive the `GameTickPacket` as normal, but additionally, and as opposed to python bots, you also receive the bot indices that your hivemind controls. Usually this set of indices stays the same through out the game, but it can change in some scenarios. Therefore you are advised to check if it changes and refresh any relevant if needed, like so:
```java
if (oldIndices.equals(droneIndices)) {
    refreshHive(droneIndices);
}
```
The [Java hivemind template](https://github.com/NicEastvillage/RLBotJavaHivemindTemplate) shows a more involved version of this.

The `processInput` method has to return a mapping of indices to `ControllerState`s describing what each drone should do. How you decide on the `ControllerState`s are up to you.

*Sidenote: When creating a single hivemind, your hive key is "Default". This only matters if you want to use `HivemindManager::getRunningBotIndices(int team, String hiveKey)` to see which indices are registered for a given hive.*

## Multiple hives

In case you want to have multiple hiveminds in the same source code, then that is also possible. To create multiple hives you will need a `HivemindCreator` and the concept of hive keys.

A hive key is a unique string that identifies each hive. You need to create a class that implements the `HivemindCreator` inferface. Your `HivemindCreator` is then tasked creating hiveminds of particular hive keys and also with assigning new bots to hive keys. In the following example, we will imaging a hivemind variant of the Relief family. All the ReliefBots are one hive, all the AdversityBots are another hive, etc. The hive key can in this case be determined by the bot's name:

```java
HivemindManager hivemindManager = new HivemindManager(new HivemindCreator() {
    @Override
    public Hivemind createHivemind(int team, String hiveKey) {
        switch (hiveKey) {
            case "ReliefHive": return new ReliefHive(team);
            case "AdversityHive": return new AdversityHive(team);
            case "AirBudHive": return new AirBudHive(team);
            default: throw new IllegalArgumentException("Unexpected hive key");
        }
    }

    @Override
    public String assignHiveKey(int index, int team, String botName) {
        if (botName.startsWith("ReliefBot")) return "ReliefHive";
        if (botName.startsWith("AdversityBot")) return "AdversityHive";
        if (botName.startsWith("Air Bud")) return "AirBudHive";
        throw new IllegalArgumentException("Unrecognised bot name");
    }
});
HiveSocketServer server = new HiveSocketServer(port, hivemindManager);
server.start();
```

Bots can also be assigned hive keys using other approaches than checking their name. You can be as fancy as you want. For insteance, you could even build a `HivemindCreator` that paired the bots, so that each hive contained exactly one ReliefBot, one AdversityBot, and one Air Bud.

## Rendering

Since a hivemind is not a `Bot`, it cannot use the `BotLoopRenderer`. Instead you should use `NamedRenderer` which is also explained in the [JavaExampleBot wiki](https://github.com/RLBot/RLBotJavaExample/wiki/Rendering). You could, for instance, make a renderer using your hivemind's name and use that as your default renderer. Remember to start and finish the render packets.

