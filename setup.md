# Installation and Setup
<br>

## Preparing the Board
* See the Fabrication section for details on installing sockets into the analog board. I'll assume here that this has been completed.<br><br>
* One other detail related to preparation of the analog board is that film capacitors CF4 and CL36 (see the image below) either need to be removed or bent over. These caps will otherwise interfere with the colorclassic_video_processor board, and working around them with a reduced board outline would have been too constraining. These caps serve no purpose with the XC1186B removed, so there's no harm in bending them or fully removing them. I've simply bent mine over in case I ever need them in the future.<br><br>
![bend](images/cap_bend1.png)
<br><br>
* When installing the PCBA in the sockets, press firmly on all sides of the board, trying to keep it relatively level at all times. Of course, be careful not to apply too much force locally to any single component.<br><br>
* VGA output capability is available through an on-board pin header for RGB and sync pins (labeled on the adjacent silk screen). Custom cables will be needed to adapt a standard 0.1"-pitch connector to a DB15HD connector, if you want to be able to connect an external VGA monitor or route to a custom connector on the outside of the CC case. The 5 necessary signal pins are provided (RGB, vertical sync, horizontal sync), as well as two grounds. Pin 1 ground is associated with the ground path that is used by most of the ccvp circuitry (Pins 12 and 31 on the XC1186B footprint), while the Pin 7 ground is associated with the RGB ground path. For the best image quality, I recommend connecting Pin 1 to the cable/connector shield, and connecting Pin 7 to the RGB ground (if it's separate in your cable, or to individual RGB mini-coax shield grounds). It's also worth mentioning that the VGA drivers piggyback off the main RGB pre-amps that provide the color signals to the rest of the CC. This was done to minimize complexity and limit board space usage. While the brightness control will not propagate into the VGA output, the individual RGB gain settings (and the CC's software "contrast" setting) will. This could be considered a feature, but it's definitely not how a "pure" VGA output normally behaves.<br><br>
The pin header and silk screen labels for the VGA connector can be seen in the image below, in the center-left area of the PCB.<br><br>
![VGA_header](images/PCB_v4.3.0_B.PNG)
<br>

## Startup
* When running the system for the first few times, it's convenient to run without the top of the video cage re-installed. This way, the PCBA can be pulled in and out if necessary. There might be a very slight but noticeable vertical artifact line in the image in this state (corresponding to the negative edge of the horizontal drive pulse), but this will disappear with the cage top applied. Once all adjustments are completed and board works satisfactorily, I recommend replacing the top of the cage (as well as the bottom cover on the underside of the analog board, if it has not already been replaced).<br><br>
* The D17 diagnostic LED should illuminate as soon as the logic board generates a video signal and colorclassic_video_process is outputting the correct horizontal drive signal. High-voltage on the CRT anode should simultaneously turn on at this time. D17 can be useful for diagnosing initial assembly or component problems, but it's also a convenient general-purpose indicator that CC's video system is up and running.
<br><br>
