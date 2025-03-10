Voici une version structurée et formatée en Markdown pour votre documentation Wiki. J'ai organisé le texte en sections claires, ajouté des titres, des sous-titres, et des blocs de code pour une meilleure lisibilité. Vous pouvez l'adapter en fonction de vos besoins et y ajouter vos images aux endroits appropriés.

```markdown
# Documentation du Projet KeyCube

## Outils Utilisés
- **Adafruit MacroPad RP2040**
- **Bibliothèques CircuitPython**
- **Mu Editor**
- **Bibliothèques Adafruit**
- **MIDI-OX**
- **VirtualMIDISynth**

---

## Installation de CircuitPython sur le MacroPad RP2040

Pour commencer, il faut installer la dernière version de CircuitPython pour le MacroPad RP2040. Suivez les étapes ci-dessous :

1. Téléchargez la version appropriée de CircuitPython depuis [ce lien](https://circuitpython.org/board/adafruit_macropad_rp2040/).
2. Branchez le MacroPad à votre ordinateur via USB-C.
3. Mettez le MacroPad en mode **BOOT** en appuyant sur le curseur en haut à droite tout en maintenant le bouton sur le côté gauche du board.
4. Glissez le fichier CircuitPython téléchargé dans le périphérique `RPI-RP2` qui apparaît dans vos fichiers.
5. Une fois l'installation terminée, le périphérique devrait passer de `RPI-RP2` à `CIRCUITPY`.

---

## Installation de Mu Editor

Pour écrire et transférer du code CircuitPython sur le MacroPad, nous utilisons **Mu Editor**. Voici comment l'installer :

1. Rendez-vous sur [le site officiel de Mu Editor](https://codewith.mu).
2. Téléchargez et installez l'IDE.
3. Au premier lancement, sélectionnez le mode **CircuitPython**.
4. Si vous n'avez pas encore branché votre MacroPad, un message d'erreur peut apparaître. Branchez simplement le MacroPad et Mu Editor le détectera automatiquement.

---

## Première Version du Code

Cette première version du code permet au MacroPad d'émettre une fréquence sonore en fonction de la touche pressée.

```python
import time
import displayio
import terminalio
from adafruit_display_text import label
from adafruit_macropad import MacroPad

# Initialisation du MacroPad
macropad = MacroPad()

# Fréquences des notes (do, ré, mi, fa, sol, la, si, do)
NOTES = [
    262, 294, 330, 349,
    392, 440, 494, 523,
    587, 659, 698, 784
]

macropad.display.auto_refresh = False
group = displayio.Group()

# Texte affiché sur l'écran au démarrage
text_area = label.Label(terminalio.FONT, text="Appuie sur une touche !", color=0xFFFFFF)
text_area.anchor_point = (0.5, 0.5)  # Centrer
text_area.anchored_position = (macropad.display.width // 2, macropad.display.height // 2)

group.append(text_area)
macropad.display.root_group = group
macropad.display.refresh()

while True:
    key_event = macropad.keys.events.get()
    if key_event and key_event.pressed:
        key_index = key_event.key_number

        if key_index < len(NOTES):
            frequency = NOTES[key_index]

            # Changement du texte affiché
            text_area.text = f"Note: {frequency} Hz"
            macropad.display.refresh()

            # Jouer la note
            macropad.start_tone(frequency)
            time.sleep(0.2)  # Durée du son
            macropad.stop_tone()  # Arrêter le son

    time.sleep(0.01)
```

**Remarque :** Avec ce code, le son sort directement de la carte Arduino.

---

## Utilisation d'un fichier `.sf2` pour jouer de "vrais sons"

Pour faire sortir le son directement depuis l'ordinateur, deux solutions sont possibles :

1. **Utiliser un logiciel MIDI sur votre PC :**
   - Le MacroPad enverra des notes MIDI à l’ordinateur.
   - Des logiciels comme **GarageBand**, **Ableton Live**, **FL Studio**, **Virtual MIDI Piano Keyboard (VMPK)** ou **MIDI-OX** peuvent interpréter ces notes et jouer le son.

2. **Utiliser un script Python sur votre PC :**
   - Le MacroPad enverra des touches clavier.
   - Un programme Python sur votre PC écoutera ces touches et jouera le son avec **pydub** ou **pygame.mixer**.

Dans ce projet, nous avons choisi la première option : utiliser un logiciel pour récupérer les entrées MIDI envoyées par le MacroPad.

### Configuration du MacroPad pour envoyer des messages MIDI

Pour que le MacroPad puisse envoyer des messages MIDI via USB, il est nécessaire d'installer les bibliothèques `adafruit_midi` et `usb_midi` sur la carte CircuitPython. Si elles ne sont pas présentes dans votre dossier `/lib`, vous pouvez les télécharger depuis l'[Adafruit CircuitPython Bundle](https://circuitpython.org/libraries).

### Configuration de l'ordinateur pour lire le MIDI

Sous Windows, nous utilisons **VirtualMIDISynth** et **MIDI-OX** pour interpréter les signaux MIDI.

#### Installation et configuration de VirtualMIDISynth

1. Téléchargez **VirtualMIDISynth** depuis [ce lien](https://coolsoft.altervista.org/en/virtualmidisynth).
2. Installez le logiciel.
3. Téléchargez un fichier `.sf2` (banque de sons MIDI) depuis [Musical Artifacts](https://musical-artifacts.com/artifacts?formats=sf2&order=most_downloaded&tags=soundfont).
4. Ouvrez **VirtualMIDISynth** et ajoutez votre fichier `.sf2` en cliquant sur la croix verte à droite.

#### Installation et configuration de MIDI-OX

1. Téléchargez **MIDI-OX** depuis [ce site](http://www.midiox.com).
2. Installez le logiciel.
3. Allez dans l'onglet **Options** puis **MIDI Devices** pour configurer les périphériques MIDI.

---

## Dernière Version du Code

Ce code permet de jouer des notes de piano (ou d'autres instruments selon le fichier `.sf2` utilisé) en fonction de la touche pressée.

```python
# Code final pour envoyer des messages MIDI
import usb_midi
import adafruit_midi
from adafruit_midi.note_on import NoteOn
from adafruit_midi.note_off import NoteOff
from adafruit_macropad import MacroPad

# Initialisation du MacroPad et du MIDI
macropad = MacroPad()
midi = adafruit_midi.MIDI(midi_out=usb_midi.ports[1], out_channel=0)

# Notes MIDI correspondant aux touches
NOTES = [60, 62, 64, 65, 67, 69, 71, 72, 74, 76, 77, 79]

while True:
    key_event = macropad.keys.events.get()
    if key_event:
        key_index = key_event.key_number
        if key_index < len(NOTES):
            note = NOTES[key_index]
            if key_event.pressed:
                midi.send(NoteOn(note, 120))  # Envoyer une note MIDI
            else:
                midi.send(NoteOff(note, 0))   # Arrêter la note MIDI
```

---

## Conclusion

Ce projet permet de transformer le MacroPad RP2040 en un contrôleur MIDI personnalisé. En utilisant des fichiers `.sf2`, vous pouvez jouer une variété d'instruments virtuels directement depuis votre ordinateur. N'hésitez pas à explorer d'autres bibliothèques et logiciels pour étendre les fonctionnalités de votre KeyCube !