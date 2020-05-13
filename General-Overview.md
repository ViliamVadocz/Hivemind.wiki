A quick explanation of what you will need to make your own hivemind.

## Ingredients

- a bot configuration file
- an appearance configuration file

For Python and Rust:
- a dummy `DroneAgent` to request a `BotHelperProcess`
- a subclass of `BotHelperProcess` (e.g. `PythonHivemind` or `SubprocessHivemind`)
- your bot logic (for Python this is inside the `PythonHivemind`, for Rust this is in an executable)

For Java or Kotlin:
- an `ExecutableWithSocketAgent` with a custom port
- a class that implements `Hivemind` with your bot logic
- An instance of a `HivemindManager` and a `HiveSocketServer`


## Bot configuration file

The bot configuration file ends in `.cfg` and will look something like this:

```
[Locations]
# Path to loadout config. Can use relative path from here.
looks_config = ./appearance.cfg

# Path to python file. Can use relative path from here.
python_file = ./hive.py

# Name of the bot in-game
name = Drone
```

The official config documentation is [here](https://github.com/RLBot/RLBot/wiki/Config-File-Documentation).

`python_file` points to the file with your class that inherits from `DroneAgent` (or `ExecutableWithSocketAgent` for Java and Kotlin).

Java and Kotlin will have an extra parameter that looks something like this: 

```
[Bot Parameters]
java_executable_path = ../RLBotJavaHivemindTemplate/bin/RLBotJavaHivemindTemplate.bat
```

See the example repositories for guidance.

## Appearance file

Official documentation: [The RLBot wiki](https://github.com/RLBot/RLBot/wiki/Bot-Customization) for more info.

## Dummy DroneAgent

RLBot needs an agent to request the hivemind (subclass of `BotHelperRequest`). `DroneAgent` inherits from `BaseIndependentAgent` and does just that. I abstracted away all the hassle of making a request. All you need now is just to subclass it like this:

```python
from pathlib import Path

class Drone(DroneAgent):
    # Path to the hivemind file.
    hive_path = str(Path(__file__).parent / 'hive.py')
    # Bots with the same key will be part of the same hivemind.
    hive_key = 'my_unique_hivemind_key'
    # Name of your hivemind that shows up in the console.
    hive_name = 'Example Hivemind'
```

- `hive_path` points towards the main hivemind file containing a `SubprocessHivemind` subclass. This can be the same file that the `DroneAgent` is in, in which case you can just do: `hive_path = __file__`.
- `hive_key` matches up agents with the same key into one hivemind. Your key should be unique so that when two hiveminds meet there is no confusion over who should control which bots.
- `hive_name` determines the name that shows up in the console when you use the `self.logger`. This is probably only relevant if you use Python. ![console](https://user-images.githubusercontent.com/26529068/74608400-e306ee00-50e0-11ea-9eec-024f98344577.png)

## BotHelperProcess - The Hivemind

A `BotHelperProcess` gets requested by the `DroneAgent`s and it is created with the key you give it if one does not already exist with that key. From there, depending on the subclass you are using, different things will happen.

- `PythonHivemind`:
The drone indices are collected and after a small bit of setup, the `initialize_hive` method gets called. Afterwards the hivemind enters an infinite loop where it keeps checking for packet updates and then calls the `get_outputs` method. Look at the Python page for more information.

- `SubprocessHivemind`:
It collects the drone indices and then launches the process that is found on the `exec_path` attribute with several arguments including the drone indices. The Rust framework takes it from there. Check out the Rust page for more information.

## HivemindManager

This section only applies to Java and Kotlin.

The `HivemindManager` acts in a similar way to the `BotManager`. It registers new bots and adds them to the drones a hivemind has under its control. You would do something like this to create it (this code would be in the location that your `java_executable_path` points to):

```java
HivemindManager hivemindManager = new HivemindManager(MyHivemind::new);
int port = PortReader.readPortFromArgs(args).orElseGet(() -> {
    System.out.println("Could not read port from args, using default!");
    return DEFAULT_PORT;
});

HiveSocketServer server = new HiveSocketServer(port, hivemindManager);
new Thread(server::start).start();
```

See the Java and Kotlin page for more information.

## The Bot Logic

Check out the specific language pages for templates and explanations, since each language differs.