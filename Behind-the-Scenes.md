Some more in-depth explanations for how it all works. This is useful if you want to debug or help me make the code better. Of course, nothing beats just reading the code. The comments should be plentiful (at least the Python bits).

## DroneAgent

This is all it is:

```python
import os

from rlbot.agents.base_independent_agent import BaseIndependentAgent
from rlbot.botmanager.helper_process_request import HelperProcessRequest


class DroneAgent(BaseIndependentAgent):
    # Path to the hivemind helperprocess python file.
    hive_path = None
    # Bots with the same key will be part of the same hivemind.
    hive_key = None
    # Name of your hivemind that shows up in the console.
    hive_name = None

    def __init__(self, name, team, index):
        super().__init__(name, team, index)
        if self.hive_path is None:
            raise NotImplementedError('You need to specify a path to the hivemind file.')
        if self.hive_key is None:
            raise NotImplementedError('You need to specify a key for your hivemind.')
        if self.hive_name is None:
            raise NotImplementedError('You need to specify a name for your hivemind.')

    def run_independently(self, terminate_request_event):
        pass

    def get_helper_process_request(self) -> HelperProcessRequest:
        if not os.path.isfile(self.hive_path):
            raise FileNotFoundError(f'Could not find file: {self.hive_path}')

        # Appends hive_path to key so that hiveminds in different places don't compete.
        # Appends team to key so that each team has its own hivemind.
        key = f'{self.hive_path}{self.hive_key}{self.team}'

        # Creates request for helper process.
        options = {
            'name': self.hive_name
        }

        return HelperProcessRequest(self.hive_path, key, options=options)
```

Lets break it down:

First, you have your class attributes which are set to `None`; you are meant to specify them. The `__init__()` method makes sure you did so. When the RLBot framework tries to start your bot it sees it inherits from `BaseIndependentAgent` and runs the `run_independently()` and `get_helper_process_request()` methods. The former does nothing. The latter is much more interesting: It creates a team-specific key and then requests a `BotHelperProcess` on the path you specified. This will find your Hivemind (e.g. `PythonHivemind` or `SubprocessHivemind`) which inherits from `BotHelperProcess` and gets started if it has not been started already.

## PythonHivemind

The code is a bit long, so open up `rlbot.agents.hivemind.python_hivemind` if you want to read along.

TODO

## SubprocessHivemind

TODO

This is how it starts the process:

```python
# Starts the process.
# The drone indices are all the numbers after --drone-indices.
# example.exe --rlbot-version 1.35.5 --rlbot-dll-directory some/directory/dll/ --drone-indices 0,1,2,3,4,5
process = Popen(
    [
        self.exec_path,
        '--rlbot-version',
        rlbot.__version__,
        '--rlbot-dll-directory',
        get_dll_directory(),
        '--drone-indices',
        ','.join([str(index) for index in self.drone_indices])
    ]
)
```

## Rust Hive Framework

TODO

## Java and Kotlin HiveManager

TODO

## Java and Kotlin Hivemind

TODO
