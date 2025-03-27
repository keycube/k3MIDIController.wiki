# Project Improvement: Changing Instruments with the MacroPad RP2040

## Introduction

In this project improvement, I added the ability to change instruments using the keys on one side of the **KeyCube**.  
To achieve this, a **SoundFont (SF2) file** containing multiple instruments is required.  
I found one that includes **185 different instruments**, allowing for a wide variety of sounds.

### Context

I am using an **Adafruit MacroPad RP2040**, which has **12 keys**.  
In my implementation, the **first three keys** are used to switch instruments, while the **remaining nine** are assigned to musical notes.

---

## Source Code

The following script allows:
- Playing **MIDI notes** with the **MacroPad RP2040**.
- Changing instruments by pressing the **first three keys**.
- Displaying the current instrument or note on the **MacroPad's screen**

```python
import time
import usb_midi
import adafruit_midi
from adafruit_midi.note_on import NoteOn
from adafruit_midi.note_off import NoteOff
from adafruit_midi.program_change import ProgramChange
from adafruit_macropad import MacroPad

# Ajout des bibliothèques pour l'affichage à l'écran
import displayio
import terminalio
from adafruit_display_text import label

# Initialisation du MacroPad et du module MIDI USB
macropad = MacroPad()
midi = adafruit_midi.MIDI(midi_out=usb_midi.ports[1], out_channel=0)

# Liste des notes MIDI associées aux touches du MacroPad
MIDI_NOTES = [84, 79, 76, 72, 69, 65, 62, 60, 57, 55, 52, 48]

# Dictionnaire des instruments accessibles via les 3 premières touches
INSTRUMENTS = {
    0: ("Piano", 0), 
    1: ("Violon", 40), 
    2: ("Guitare", 30)  
}

# Instrument par défaut (Piano)
current_instrument = 0
midi.send(ProgramChange(INSTRUMENTS[current_instrument][1]))  

# Configuration de l'affichage sur le MacroPad
macropad.display.auto_refresh = False  
group = displayio.Group()  

# Zone de texte pour afficher l'instrument ou la note jouée
text_area = label.Label(terminalio.FONT, text="Instrument: Piano", color=0xFFFFFF)
text_area.anchor_point = (0.5, 0.5)  
text_area.anchored_position = (macropad.display.width // 2, macropad.display.height // 2)

# Ajout du texte à l'affichage
group.append(text_area)
macropad.display.root_group = group
macropad.display.refresh()

# Boucle principale pour la gestion des entrées du MacroPad
while True:
    key_event = macropad.keys.events.get()
    
    if key_event:  
        key_index = key_event.key_number  

        if key_event.pressed:
            if key_index in INSTRUMENTS:
                # Changer d'instrument
                current_instrument = key_index
                instrument_name, instrument_id = INSTRUMENTS[key_index]
                midi.send(ProgramChange(instrument_id))  
                text_area.text = f"Instrument: {instrument_name}"
                macropad.display.refresh()

            elif key_index < len(MIDI_NOTES):
                # Jouer une note
                note = MIDI_NOTES[key_index]  
                midi.send(NoteOn(note, 127))  
                text_area.text = f"Note: {note}"
                macropad.display.refresh()

        elif key_event.released and key_index >= 3:
            # Arrêter la note lorsque la touche est relâchée
            note = MIDI_NOTES[key_index]  
            midi.send(NoteOff(note, 0))  
            text_area.text = f"Instrument: {INSTRUMENTS[current_instrument][0]}"
            macropad.display.refresh()

    time.sleep(0.01)
