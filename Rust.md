Check out the [General Overview](https://github.com/ViliamVadocz/Hivemind/wiki/General-Overview) first, since this gets into more detail.

## DroneAgent

You will need a class that inherits from `DroneAgent` and specifies some class attributes. It should look like this:

```python
class Drone(DroneAgent):
    # Path to the hivemind file.
    hive_path = __file__
    # Bots with the same key will be part of the same hivemind.
    hive_key = 'super_unique_key_please_change_this'
    # Name of your hivemind that shows up in the console.
    hive_name = 'My Rust Hivemind'
```

The `hive_path` is not the path to the executable, but rather the `SubprocessHivemind`.

## SubprocessHivemind

The job of the `SubprocessHivemind` is to collect the bot indices and start the process. All that needs to be done from your end is to inherit from it and specify a path to the executable using `exec_path` like this:

```python
from pathlib import Path

class MyOwnRustHivemind(SubprocessHivemind):
    # Path to the executable.
    exec_path = str(
        Path(__file__).parent.parent / 'target' / 'debug' / 'example.exe')
```

Unfortunately, I haven't figured out how to accept relative paths, so you have to get the path something like this. I think that is because the process gets launched from a method that is from `rlbot.agents.hivemind.subprocess_hivemind` and relative paths seem to be relative from there. 

## The actual Rust part

If you have made a Rust bot before, the framework is very similar:

```rust
use std::error::Error;

fn main() -> Result<(), Box<dyn Error>> {
    rlbot::run_hive(MyHivemind { drone_indices: vec![] })
}

struct MyHivemind {
    drone_indices: Vec<usize>
}

impl rlbot::Hivemind for MyHivemind {
    fn set_drone_indices(&mut self, indices: Vec<usize>) {
        self.drone_indices = indices;
    }

    fn tick(&mut self, packet: &rlbot::GameTickPacket) -> Vec<(usize, rlbot::ControllerState)> {
        let mut inputs: Vec<(usize, rlbot::ControllerState)> = vec![];
        for &index in self.drone_indices.iter() {
            inputs.push(
                (
                    index,
                    rlbot::ControllerState {
                        throttle: 1.0,
                        steer: 1.0,
                        ..Default::default()
                    }
                )
            );
        }
        inputs
    }
}
```

Important differences from the normal Rust bot framework:

- `run_hive` instead of `run_bot`. It also expects a struct which implements the `Hivemind` trait.
- instead of `set_player_index` there is `set_drone_indices` which gives you a `Vec<usize>`.
- `tick` expects a return of `Vec<(usize, ControllerState)>` instead of just one `ControllerState`. Each tuple represents an input and the index of the bot it should be given to.

Otherwise it is pretty much the same as a normal Rust bot. For more info on those, check out the [rlbot-rust documentation](https://docs.rs/rlbot/0.5.0/rlbot/). It is a bit old though, so a safer bet might be to ask on the RLBot Discord.