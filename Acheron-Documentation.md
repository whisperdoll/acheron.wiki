# Acheron v2.1 Documentation

[**Acheron**](https://www.whisperdoll.love/acheron/) is a web-based loose recreation of **[Elysium](https://github.com/mmower/elysium)**, part of a a small, unique family of MIDI sequencers based on a hexagonal grid of notes called the [**Harmonic Table**](https://en.wikipedia.org/wiki/Harmonic_table_note_layout).

The cross-platform web version of Acheron can be found [Here](https://www.whisperdoll.love/acheron/).
- Acheron was designed using and works best in Chromium based browsers. It may also work in Firefox based browsers, but little testing has been done in this area.
- Acheron **doesn't** work in Webkit based browsers such as Safari
- There is also a stand-alone Windows version [Here](https://github.com/whisperdoll/acheron/releases) for use without an internet connection.

You can support the development of this software here: **https://www.patreon.com/whisperdoll**

There is a tutorial video here: **https://youtu.be/ThQqyMMx2Xg?si=Z9mu9cEH3LtcVpRo**

### **Please note that Acheron is a MIDI sequencer, and as such produces no sound on its own.**

You'll need a [Digital Audio Workstation](https://en.wikipedia.org/wiki/Digital_audio_workstation) (or other VST host/MIDI receiving application) and MIDI loopback driver (such as [loopmidi](https://www.tobias-erichsen.de/software/loopmidi.html) on Windows, or the built-in [IAC driver](https://support.apple.com/guide/audio-midi-setup/transfer-midi-information-between-apps-ams1013/mac) in the Audio/Midi Settings on Mac), or a MIDI interface and a physical MIDI device.

To use Acheron without a physical MIDI device (e.g. with a DAW or other software):

- Windows:
    - First, download and install Tobias Erichsen's [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)
    - Use loopMIDI to create a virtual MIDI port (click the plus button at the bottom left of the window.)
- Mac:
    - Set up the [IAC driver](https://support.apple.com/guide/audio-midi-setup/transfer-midi-information-between-apps-ams1013/mac) in Audio/Midi Settings
- Start [Acheron](https://www.whisperdoll.love/acheron/).
- Select Settings (at the bottom of the window.)
- Under MIDI Outputs select the virtual MIDI port you just created with loopMIDI, or the IAC Driver.
- If using a MIDI controller for input, Under MIDI Inputs select the controller(s) you wish to use.
- Make sure your newly created virtual MIDI port is enabled as an input in your DAW (or other MIDI receiving app or device).

Visit the main **GitHub page** for more information, or to contribute: **https://github.com/whisperdoll/acheron**

## Keyboard Shortcuts

- **Add Layer** (Ctrl+Shift+N)
- **Toggle Left Column** (Ctrl+L)
- **Toggle Inspector**(Right Column) (Ctrl+I)
- **Toggle Multilayer Mode** (Ctrl+M)
- **Switch Layer** (Ctrl+1 through Ctrl+9, and Ctrl+0) (layers 1 through 10)
- **Zoom In** (Ctrl++)
- **Zoom Out** (Ctrl+-)
- **Toggle Performance Mode** (Alt (hold))

## Glossary

The following is a list of terms used by Acheron and their definitions, including information on their properties when applicable:

### Composition
An Acheron document.

Options that apply to the whole composition (or all compositions) are located in the resizable bar at the bottom center of the window.

These include:
- **Save Composition**
- **Load Composition**
- **Play/Pause** (or press Ctrl-Enter)
- **Touch Mode**
  - Switch between **Edit Mode** and **Perform Mode**. (**Generate Mode** is not implemented yet)
    - In **Edit Mode**, long touch or right-click to place or modify tokens on a hex.
      - Drag and drop to move or copy tokens from a hex.
      - Hold Alt to momentarily toggle **Perform Mode**.
    - In **Perform Mode** touch or click and hold to play a note. This supports multitouch.
- **Change Grid Size**
  - Change the number of rows and columns in the hex-grid.
- **Toggle MultiLayer Mode** (Ctrl-M)
  - Allows you to view all layers at once. Note that you can manipulate tokens and use perform mode while viewing multiple layers.
- **Wrap playheads**
  - When wrap playheads is on, playheads that exit any side of the grid will appear on the opposite side.
- **Settings**, including:
    - **Show confirmation prompts when removing things**
    - **Hilite matching notes on selection**
       - Colors all hexes of the same note (in any octave) as the selected hex. 
    - **MIDI outputs**
        - Here you can select which output(s) you want Acheron to send MIDI data to.
        - If you want to use Acheron with your DAW of choice rather than a hardware device, you'll need a **MIDI loopback driver** such as **[loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)**
    - **MIDI inputs**
        - Here you can select which input(s) you want Acheron to listen to incoming MIDI data from.
- **Report a Bug**
  - Links to the **[Bug Report][1]** page on the Acheron GitHub.
- **Support on Patreon**
  - Links to **https://www.patreon.com/whisperdoll** where you can support the development of this software.
- **Help**
  - Links to here.

### Tick
Time between beats, defined by the **global** or **layer** tempo.

### Hex
One of the hexagonal cells in the grid at the center of the window, each corresponding to a musical note on the **[harmonic table](https://en.wikipedia.org/wiki/Harmonic_table_note_layout)**

###  Properties
Properties are located in the panels on the left and right sides of the window.
- The lefthand panel contains **global** and **layer specific** properties.
- The righthand panel contains properties relating to **individual tokens**.
- Properties followed by a * in this document can be controlled by **Modchains**.
- Properties followed by a ^ in this document can be **inherited** from the **global** or **layer** settings, and usually are by default.

### Modchains
The circular button next to each property is the **Edit Modchain** button. Clicking this opens a new subwindow in the bottom portion of Acheron, a node and wire based system for modulation and control of the selected property.

- Connect **Modchain Items** together with **wires** to modify the selected property's value.
- To **add a wire**, drag from one of the **diamond shaped** outputs to one of the **circular** inputs, or the Output Node
- **To disconnect a wire** drag from the start of the wire to the destination, as if plugging it in again.
- To close the **Modchain Editor**, click the **"x"** button in the top right corner of the subwindow.
- Modchains can be as simple or complex as you like.


The following **Modchain Items** are present by default, and cannot be added or removed:
- **Fixed Value**
  - A single value that doesn't change (unless you change it). If this is connected directly to the **Output Node**, the value can be modified in the sidebar without opening the **Modchain Editor**.
- **Inherited Value**
  - The value of the same property, but one level higher. For example, the "Pulse Every" property of a Generate token inherits its value from the same property of the **Layer** it's on, which in turn inherits from the **Global** version of the property.
- **Output Node**
  - The large white "arrow in a box" icon on the right side of the Modchain subwindow. Attach a wire from a **Modchain Item** to this to set the value of the selected property.
  

The remaining **Modchain Items** must be added manually, using the buttons at the bottom left of the **Modchain Editor** subwindow:
- **LFO**
  - A [Low Frequency Oscillator](https://en.wikipedia.org/wiki/Low-frequency_oscillation) to add movement to properties. It has the following properties:
    - **Type**
      - Can be set to **Sine**, **Square**, **Random**, **Triangle**, **Sawtooth**, or **Reverse Sawtooth**
    - **Minimum Value**
    - **Maximum Value**
    - **Period**
      - The time it takes the LFO to complete a cycle, in seconds.
        - Divide the Tempo value by 60 to convert to beats per second, which is useful for creating LFOs with tempo synced periods.
    - **Low Period** (Square only)
      - The time spent every cycle at the minimum value
    - **High Period** (Square only)
      - The time spent every cycle at the maximum value

- **Math**
  - Combine two inputs using a mathematical operation.
    - The operation can be set to: Add, Subtract, Multiply, Divide, or Power.

- **Mix**
  - Combine the top input with the bottom input, using the value (between 0 and 1) of the middle input to interpolate between them.
  
- **MIDI CC**
  - Listens for MIDI Control Change messages from the specified CC number. Results are automatically converted from MIDI's 0 through 127 range to a more manageable 0 through 1. Use in combination with **Math** items to achieve different ranges.

- **Sequence**
  - An extendable list of user specified numbers that can be "scrolled" through with the **Percent** (using numbers in the range of 0 through 1) or **Index** (using numbers in the range of 0 through the *length* of the sequence) inputs.

- **Control Value**
  -  The value of *any other property* in Acheron. To use, click **Add Control Value**, then click the **Edit Modchain** button (now highlighted in yellow) next to the property you want to access.
	
### Global Properties
The global tab in the lefthand panel defines global settings for the composition. It has the following user editable properties:

- **Layer settings**
  - **Key & Mode***
    - Determines which notes are allowed to play. Set mode to none to allow all notes.
    - When a key is selected, the notes in the selected mode of that key are highlighted, and note tokens not in the selected mode won't play. 
	- Performance mode also ignores notes outside the selected mode.
- **Note settings**
  - **Transpose***
  - **Tempo*** (in beats per minute)
  - **Bar Length***
    - Controls whether volume is determined by the **emphasis** property (first beat of each bar) or the **velocity** property (all other beats.)
  - **Velocity***
    - MIDI note velocity. Usually controls the volume of notes.
  - **Emphasis***
    - Used instead of velocity on the first beat of each bar.
  - **Tempo Sync***
    - When **Tempo Sync** is on, **Note Length** is measured in **Ticks** (beats).
    - When **Tempo Sync** is off, **Note Length** is measured in seconds.
    - **Tempo Sync** is on by default.
  - **Note Length***

- Generator settings:
  - **Time to Live***
    - Number of ticks to wait before automatically deleting playheads.
  - **Pulse Every***
    - Number of ticks to wait between emitting playheads from generator tokens.

### Layer
Each layer is its own separate hex grid.

Layers can be used to play multiple instruments, at multiple tempos, or simply to create melodies that don't interact with each other.

The layer controls are located at the top center of the window, from here you can select, create, delete, and rename layers.

The layer tab in the lefthand panel controls the settings of the currently selected layer. It contains all of the same properties as the global tab (inherited from the global tab by default) as well as the following:

- **MIDI channel*** (1-16)

### Playhead
A red hex that moves across the grid, one hex at a time, each tick.

Playheads are emitted by **generator tokens**.

A midi note plays when a playhead enters a hex containing a **note token**.

Playheads have a **direction** and a **lifespan** (number of ticks before deletion)
- These properties are not directly editable by the user. Instead, they are manipulated by placing **tokens**.

### Tokens
Tokens create and manipulate playheads.

You can place tokens on the selected hex using the **add token** button near the top of the righthand panel, or by **right clicking/long pressing** on a hex, or with user definable **keyboard shortcuts**.

You can place as many tokens on one hex as you want, including tokens of the same type.

You can remove tokens by clicking the **red x** at the top right of the panel of the desired token, or by **right clicking** on a hex, or by combining your user defined **keyboard shortcuts** with the **Alt key**.

Pressing **delete** will remove all tokens from the selected hex.

You may also **drag and drop** tokens from one location on the grid to another. Hold **shift** while dragging to **copy** (this copies **all** tokens on a hex, including their property values and modchains.)

Pay special attention to the **Gate** related properties described in the **Note** token section below, as these apply to all tokens (except **Generate**), and are an incredibly powerful tool, allowing for the creation of **branching paths** and other interesting effects. 

## Types of Token:

### Note token
Plays the midi note of the hex it is located on when entered by a playhead. It has the following properties, editable in the righthand panel:
- **Probability***
  - Controls whether a token runs or is ignored in a probabilistic manner. It's value is the percent chance the token will run.
- **Triad***
  - Plays the selected three note chord (relative to the token's hex) instead of a single note.
    - One of the advantages of the harmonic table layout is that these simple clusters form common chords, the shapes of which are the same in any key.
- **Transpose***
- **Gate**:
    - Controls whether a token runs or is ignored in a deterministic manner.
    - Each time a token is entered by a playhead, the token's internal gate sequence is advanced by one. When the gate sequence reaches the end, it loops.
    - The simplest way to use gates is to set both gate on and gate off to one. This results in a token that alternates between on and off each time it's encountered by a playhead.
	  - **Gate Off***
        - Number of times to ignore token. Runs first by default.
      - **Gate On***
        - Number of times to run token. Runs after gate off by default.
      - **Gate Offset***
        - Offsets the gate sequence.
        - For example, if you set gate off to four, gate on to six, and gate offset to two, you get the sequence ( off, off, on, on, on, on, on, on, off, off )
    - **Velocity***^
      - MIDI note velocity. Usually controls the volume of notes.
    - **Emphasis***^
      - Overrides velocity on the first beat of each bar.
    - **Note Length***^ (in ticks or seconds)

### Generate token
Emits playheads in the chosen direction. It has the following properties, editable in the righthand panel:
- **Trigger Mode***
  - When set to **beat**,  playheads are emitted at the beginning of each period defined by the **pulse every** property. This is the default.
  - When set to **impact**, playheads are emitted when a playhead enters the hex containing the token.
  - When set to **MIDI**, playheads are emitted when the user plays the midi note corresponding to the hex containing the token.
- **Probability***
  - See the probability section of the note token documentation.
- **Direction***
- **Pulse every***^
  - Number of ticks to wait between emitting playheads.
- **Offset***
  - Position in the cycle defined by **pulse every** at which playheads are emitted.
  - For example, if **pulse every** is set to four, and **offset** is set to one, the following pattern will result, with 0 representing the emission of a playhead: x0xxx0xxx0xxx0xx...

### Redirect token
Changes the direction of any playhead that enters the hex it is located on. It has the following properties, editable in the righthand panel:
- **Probability***
  - See the probability section of the note token documentation.
- **Direction***
- **Gate***
  - See the gate section of the note token documentation.
  - Applying Gates to redirect tokens is a quick way to create **branching paths**, leading to much more complex, but still deterministic compositions.

### Jump token
Moves any playhead that enters it in the direction it's currently going (or the direction of a redirect token on the same hex) by the specified amount. Supports negative numbers, allowing a playhead to "jump backwards" in the opposite of its current direction. It has the following properties, editable in the righthand panel:
- **Probability***
  - see the probability section of the note token documentation.
- **Skip Amount***
- **Gate***
  - See the gate section of the note token documentation.

### Split token
When a playhead enters a hex with a split token, a playhead is generated in every direction except the one the initial playhead came from, unless **Bounceback** is turned on, in which case it generates one that way too. It has the following properties, editable in the righthand panel:
- **Probability***
  - see the probability section of the note token documentation.
- **Gate***
  - See the gate section of the note token documentation.
- **Bounceback***
                
### Destroy token
Deletes any playhead that enters its hex. It has the following properties, editable in the righthand panel:
- **Probability***
  - See the probability section of the note token documentation.
- **Gate***
  - See the gate section of the note token documentation.

### Wormhole token
Transports any playhead that enters its hex to the location of another wormhole token on the same **channel**. Note that this works between layers. It has the following properties, editable in the righthand panel:
- **Probability***
  - see the probability section of the note token documentation.
- **Gate***
  - See the gate section of the note token documentation.
- **Sync Channel I/O***
  - When checked, input and output channel are the same. On by default.
- **Channel***
  - the channel to send and receive playheads on (when **Sync Channel I/O** is on)
- **Send to Channel*** (only visible when **Sync Channel I/O** is off)
  - The channel to send playheads to when **Sync Channel I/O** is off.
  - You can create wormholes that can receive playheads, but can also be passed over safely, by setting **Send to Channel** to a channel not in use by any wormholes.
- **Receive from Channel*** (only visible when **Sync Channel I/O** is off)
  - The channel to receive playheads from when **Sync Channel I/O** is off.
- **Send Behavior***
  - Determines where to send playheads when more than one wormhole is available to receive on the same channel. Its options are:
    - **Random**
      - Chooses a wormhole (other than the one entered) at random.
    - **Sequence**
      - Chooses a wormhole (other than the one entered) in a sequence defined by the **Priority** property.
- **Priority***
  - When a wormhole token's **Send Behavior** is set to **Sequence**, and more than one wormhole is available to receive on the same channel, **Priority** determines which wormhole will receive sent playheads, with higher priority wormholes receiving first, then proceeding in sequence to lower priority wormholes.

### Randomize token
Randomizes the position, direction, and/or layer of any playhead that enters its hex. It has the following properties, editable in the righthand panel:
- **Probability***
  - see the probability section of the note token documentation.
- **Random Location***
- **Random Direction***
- **Random Layer***
- **Gate***
  - See the gate section of the note token documentation.

### Lifespan token
Adds or subtracts from the lifespan of any playhead that enters its hex. It has the following properties, editable in the righthand panel:
- **Probability***
  - See the probability section of the note token documentation.
- **Amount***
  - Number of beats to add to or subtract from lifespan.
- **Gate***
  - See the gate section of the note token documentation.

### Twist token
Rotates the direction of any playhead that enters its hex. Positive values rotate clockwise, negative values rotate counterclockwise. It has the following properties, editable in the righthand panel:
- **Probability***
  - See the probability section of the note token documentation.
- **Twist Amount***
  - Number of steps to rotate.
- **Gate***
  - See the gate section of the note token documentation.

### Shift token
Shifts playheads horizontally, retaining direction. On the harmonic table, hexes that are horizontally adjacent are one semitone up/down from the starting hex. It has the following properties, editable in the righthand panel:
- **Probability***
  - See the probability section of the note token documentation.
- **Shift Amount***
  - Number of horizontal steps to move. Negative numbers move left. 
- **Gate***
  - See the gate section of the note token documentation.

[1]: https://github.com/whisperdoll/acheron/issues/new?assignees=&labels=bug&template=1-Bug_report.md