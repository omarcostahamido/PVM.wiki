![image](https://user-images.githubusercontent.com/37838032/204163900-a4f77e76-5c9c-4a5e-a5ff-ceb980aa052a.png)

Given the objective of making this project available to creative artists, the control interface was created as a Max project. 
The patch `pvm.maxpat`, that opens automatically when the user launches `pvm.maxproj`, contains several objects and different abstractions that work together to generate, format, and send the control messages to the PVM devices. 
The `pvm_init` patcher should automatically open and parse the `max-init.txt` file, and configure the multiple `pvm_send` patchers. 
If some changes were made or reloading is required, simply click the `reset` message box to retrigger this initialization process. The `pvm_send` patcher is an abstraction that includes all the necessary objects to send the control messages to the remote Raspberry Pi devices. It has two positional arguments that can be changed by sending it messages like `ip X` and `port X` (this is what `pvm_init` does), and it can also be initialized with two equivalent attributes `@ip` and `@port` (see more in the [Examples](https://github.com/omarcostahamido/PVM/wiki/Examples) page).

After all initialization is complete, the `pvm_control` bpatcher, on the top left portion, should be able to control all devices at the same time. The available controls should be mostly self-explanatory: 

1. the toggle at the top left works like a start/pause button; 

2. the buttons `start`, `pause`, `stop`, `next_frame`, and `fullscreen` trigger those respective actions;

3. the input numbers and buttons change (and trigger) the `set_position`, `set_sposition`, `set_fposition`, and `set_rate` (see below); 

Should you want to control just one of the devices, or a sub-selection of the available devices, feel free to delete patch chords accordingly. To operate the _warmup_ system at the bottom right, consisting of the `pvm_warmup` patcher, first dial some value in all the four number boxes and then press the toggle to activate it. 

The (proof of concept) resync system, on the top right portion of the patch, includes a toggle that enables a metro object to force the devices to go to position `0`. (i.e. start of the clip) every `n` seconds, where `n` is determined by the number box just above.

### `set_position`

This value refers to the relative position of the playhead in the video. It is a floating number between `0` and `1`. `0` means the beginning of the video, and `1` means the end of the video.

### `set_sposition`

This value refers to the absolute position, in seconds, of the playhead in the video. It is a floating number. `1` sets the position of the video at 1 second into the video.

### `set_fposition`

This value refers to the absolute position, in frames, of the playhead in the video. It is an integer number. `1` sets the position of the video at 1 frame into the video.

### `set_rate`

This value refers to the speed of video playback. It is a floating number. `1` means normal speed, `2` means 2x speed.
