![image](https://user-images.githubusercontent.com/37838032/204163900-a4f77e76-5c9c-4a5e-a5ff-ceb980aa052a.png)

Given the objective of making this project available to creative artists, the control interface was created as a Max project. 
The patch `pvm.maxpat` that opens automatically contains several objects and different abstractions that work together to generate/format and send the control messages to the PVM devices. 
The `pvm_init` patcher should automatically open and parse the `max-init.txt` file, and configure the multiple `pvm_send` patchers. 
If some changes were made or reloading is required, simply click the `reset` message box to retrigger this. 

At this point, the `pvm_control` patcher, on the top left portion, should be able to control all devices at the same time. The available controls should be mostly self-explanatory: 

1. the toggle at the top left works like a start/pause/stop button; 

2. the input numbers and buttons change (and trigger) the `set_position`, `set_sposition`, `set_fposition` 

3. the input number and button changes (and triggers) the `set_rate` commands. 

Should you want to control just one of the devices or a sub-selection, feel free to delete patch chords accordingly. To operate the warmup system at the bottom right, consisting of the `pvm_warmup` patcher, first dial some value in all the four number boxes and then press the toggle to activate it. 

The (proof of concept) resync system, on the top right portion of the patch, includes a toggle that enables a metro object to force the devices to go to position 0. (i.e. start of the clip) every `n` seconds, where `n` is determined by the number box just above.

### `set_position`

This button refers to the relative position, his value range is 0-1, 0 means the beginning of the video, and 1 means the end of the video.

### `set_sposition`

This button refers to the number of seconds at the start of the video, and 1 indicates the position of the video for 1s.

### `set_fposition`

This button refers to the number of frames at the start of the video. 1 indicates the position of 1 frame of the video.

### `set_rate`

This button refers to the speed of video playback, with 1 indicating normal speed and 2 indicating 2x speed.
