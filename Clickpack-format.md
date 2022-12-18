Clickpacks in ZCB are organized into folders and all clicks/releases must be .wav files.

To make a clickpack, create a new folder. The name doesn't matter.
Inside that new folder, create a "player1" folder. If you also have specific clicks for player 2, create a "player2" folder as well.

Each player folder can contain 6 different categories of clicks inside. They must be named accordingly:

 - clicks (required)
 - releases (optional)
 - softclicks (optional)
 - softreleases (optional)
 - hardclicks (optional)
 - hardreleases (optional)
 
Softclicks are used whenever the click is less than 120ms after the previous click. (This value can be changed.)
Softreleases are used after softclicks.
If you don't have any softclicks, normal clicks will be used instead. Same for releases.

Hardclicks are used whenever the click is more than 360ms after the previous click. (This value can be changed.)
Hardreleases are used after hardclicks.
If you don't have any hardclicks, normal clicks will be used instead. Same for releases.

If you don't have any releases, then ZCB will just use silence.

All of your clicks should be .wav files and the name of each should be counting.
Example:
 - 1.wav
 - 2.wav
 - 3.wav
 - ...

If you followed all of these directions correctly, your clickpack structure should end up looking similar this:

    - MyClickpack
    --- player1
    ----- clicks
    ------- 1.wav
    ------- 2.wav
    ----- releases
    ------- 1.wav
	------- 2.wav
	------- 3.wav
    ----- softclicks
	------- 1.wav
	--- player2
	----- clicks
	------- 1.wav
	------- 2.wav
	------- 3.wav
	------- 4.wav
	----- releases
	------- 1.wav
	------- 2.wav
	----- softclicks
	------- 1.wav
	------- 2.wav
	----- hardclicks
	------- 1.wav
	------- 2.wav
	------- 3.wav