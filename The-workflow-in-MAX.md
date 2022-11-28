On the control machine, navigate to the `examples` folder and open the `examples.maxproj` file.

A series of quick examples appear listed on the Max project window.

<img width="412" alt="Screen Shot 2022-11-28 at 1 13 30 PM" src="https://user-images.githubusercontent.com/18335360/204286936-f275c5fe-b854-4304-983f-94ca209ef7cf.png">


Patch `#00.maxpat`, that should open automatically, serves as an index of the examples provided.

<img width="644" alt="Screen Shot 2022-11-28 at 1 13 32 PM" src="https://user-images.githubusercontent.com/18335360/204287192-194cf270-e48b-47cc-9029-904803c88310.png">

### {this below is not about examples, but a thorough explanation of the max control interface}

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