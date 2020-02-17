# Python Hivemind

Check out the [General Overview](https://github.com/ViliamVadocz/Hivemind/wiki/General-Overview) first, since this gets into more detail.

## DroneAgent

You will need a class that inherits from `DroneAgent` and specifies some class attributes. It should looks like this:

```python
class Drone(DroneAgent):
    # Relative path to the hivemind file.
    hive_path = './some/relative/path.py'
    # Bots with the same key will be part of the same hivemind.
    hive_key = 'super_unique_key_please_change_this'
    # Name of your hivemind that shows up in the console.
    hive_name = 'My Python Hivemind'
```

Since you are using python you do not need to specify the `exec_path`.

## PythonHivemind

This is where all your bot logic goes. The `PythonHivemind` is a subclass of `BotHelperProcess`. Here's a basic template for what a your python hivemind should look like:

```python
class MyVeryOwnHivemind(PythonHivemind):

    def initialize_hive(self, packet: GameTickPacket) -> None:
        pass

    def get_outputs(self, packet: GameTickPacket) -> Dict[int, PlayerInput]:
        return {index: PlayerInput() for index in self.drone_indices}
```

You will notice that is not unlike a standard Python bot. Instead of `initialize_agent` and `get_output` methods we have `initialize_hive` and `get_outputs` methods.

The `initialize_hive` method is for any code that you want to run before any `get_outputs` calls. It differs from `initialize_agent` in that you also get access to the packet. This is done because it is convenient to have when initialising objects. I recommend you use the method for initialising objects for each of your drones, the ball, and other cars.

`get_outputs` gets called every time a new packet arrives (Does not use a rate limiter). It differs from `get_output` in the expected return. Since `get_output` only determines the controls for one car, it only returns a single controller state. A hivemind controls more bots, so we use a dictionary, where the keys are drone indices, and the values are `PlayerInput`s. `PlayerInput` is basically the same as `SimpleControllerState` for our use case.

**`self.drone_indices` is a set of bot indices which your hivemind controls.**

## Wrapped methods

Normally, a `BotHelperProcess` would have to use `GameInterface` methods to access things like ball prediction or rendering. These methods have been wrapped similar to normal Python bot methods.

Without wrapper:

```python
# In initialisation step:
self.ball_prediction = BallPrediction()
# In main loop:
self.game_interface.update_ball_prediction(self.ball_prediction)
```

With wrapper:

```python
self.ball_prediction = self.get_ball_prediction_struct
```

This makes it almost identical to normal Python bots.

# Behind the Scenes

Here's some explanation of how it all works.

TODO