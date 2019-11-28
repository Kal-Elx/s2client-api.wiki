Start by opening examples/replay.cc.

Change the following lines to point to your replay folder and your output file:

`const char* kReplayFolder = "INSERT FILE PATH HERE";`

`std::string filePath = "INSERT FILE PATH HERE";`

Modify `coordinator.SetStepSize(1000);` to change step size and `coordinator.SetReplayPerspective(1);` to change perspective.

The following perspectives are available:
* 0 = Sees everything
* 1 = Player 1's perspective 
* 2 = Player 2's perspective

Now modify the class Replay to collect the information you are interested in. Consult the [documentation](https://blizzard.github.io/s2client-api/classsc2_1_1_observation_interface.html) for ObservationInterface for help.

You can modify the function `IgnoreReplay()` to filter out replays.