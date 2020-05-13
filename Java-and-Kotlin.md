Check out the [General Overview](https://github.com/ViliamVadocz/Hivemind/wiki/General-Overview) first, since this gets into more detail.

## Creating a hive

When creating a Java/Kotlin hivemind it is recommended to start from the [Java hivemind template](https://github.com/NicEastvillage/RLBotJavaHivemindTemplate). It is very similar to a normal Java bot. The main differences are, that you instead create a class implementing the `Hivemind` interface. Then create a `HivemindManager` that creates your hivemind. And then you open a `HivemindSocketServer`. It will look a bit like this:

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

## Rendering

Since a hivemind is not a `Bot`, it cannot use the `BotLoopRenderer`. Instead you should use `NamedRenderer` which are also explained on the [JavaExampleBot wiki](https://github.com/RLBot/RLBotJavaExample/wiki/Rendering). You could for isntance make a renderer using your hivemind's name and use that as your default renderer. Remember to start and finish the render packets.

