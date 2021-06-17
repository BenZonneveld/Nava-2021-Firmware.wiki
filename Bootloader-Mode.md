## Entering Bootloader Mode
|   |   |   |   |
|:-:|:-:|:-|:--|
| ![START](images/start.png) | + | ![STOP CONT](images/stop_cont.png) |  when power Up Nava hold Start and Stop keys to enter Bootloader mode. |

Bootloader mode allow you to update Nava firmware via Midi Sysex messages. 
You need Sysex transmitter software ( MidiOx should be perfect : http://www.midiox.com) and a Midi interface.  
Connect Nava Midi IN to your Midi interface OUT. Set MidiOx Sysex buffer to 64 bytes.  
Turn on Nava while holding 1, 3, 5 keys steps buttons. All Leds will blink two times.  
Then send Midi Sysex Nava firmware. Wait until the end of upload process then Nava should restart automatically.