# KeyCube midi hardware documentation
Ce document a pour but de décrire les différentes pistes et avancées sur la partie MIDI hardware du projet KeyCube.
## Sommaire
- [Introduction](#introduction)
- [Spécifications materielles](#specifications-materielles)
- [Pistes de dévloppement](#pistes-de-developpement)
  - [Sampling MP3](#samplingmp3)
  - [Midi](#midi)
  - [Controller DAW](#controller-daw)
- [Tutoriel](#tutoriel)
  - [Tutoriel Sampling MP3](#tutoriel_sampling_mp3)
  - [Tutoriel MIDI](#tutoriel-midi)
  - [Tutoriel Controller DAW](#tutoriel_controller-daw)
- [Conclusion](#conclusion)
## Introduction
Le projet KeyCube est un projet de console multifonction cubique avec sur chaque face des touches de clavier d'ordinateur. Il est prévu qu'il fasse office de clavier PC, de console de jeu (avec des émulateurs, par exemple Doom) et qu'il fasse, d'une manière ou d'une autre, de la musique, que cela soit en tant que controlleur PC ou en tant que micro sampler.
## Spécifications materielles
Le KeyCube est basé sur un Raspberry Pico relié a des matrices de touches. Il est prévu qu'il ait un écran pour l'interface, et un haut parleur pour le feedback sonore et la musique. Il est probable qu'il ait aussi des boutons dédiés au MIDI et une sortie USB pour le connecter a un PC. Au niveau software, nous utilisons CircuitPython via Thonny pour le développement, avec les librairies board pour gerer les pins du pico, audiomp3 et audiowmio pour le playback audio. 
![KeyCube](https://github.com/user-attachments/assets/d3ac5d41-39fe-4f20-8aa3-bbbdf07723e2)
Une version prototype du KeyCube

### Hardware sonore
Différents types d'hauts parleurs ont étés testés pour le KeyCube. Sachant que le Pico sort une alimentation de 3.3v ou 5V max, il est nécessaire de trouver un haut parleur qui fonctionne avec cette tension. 
Nous avons commencé a regarder des références de haut parleurs sur [ce site](https://www.petoindominique.fr/php/mysql_multihp3.php), qui référence tout les haut parleurs en fonction de leur performance et de leur tension d'alimentation de facon très détaillée, mais nous avons pris au final des haut parleur de la boutique adafruit, notamment [ce modèle](https://www.adafruit.com/product/4445) qui fonctionne avec une tension de 3.3V et 3W de puissance, et [celui ci](https://www.adafruit.com/product/5986) qui fonctionne avec 1W de puissance, mais nous avons décidés de rester sur le premier modèle. 
Pour amplifier le signal PWM qui servirait de signal audio, nous avons pris [cet amplifieur](https://www.adafruit.com/product/2130) afin de pouvoir amplifier le signal audio du Pico.
Nous avons étudié la piste de l'amplificateur I2S MAX98357A, qui lui possede une entréenumérique I2S, avec un voltage similaire et une qualitée sonore légèrement supérieure,mais nous avons décidé de rester sur l'amplificateur PWM pour des raisons desimplicitée.

Nous utilisons CircuitPython pour ce qui est du dévloppement, qui est une fork plus avancé de MicroPython, qui est une version adaptée au microcontrolleur de Python. Pour L'instant, nous utilisons avec cela les librairies [audiomp3](https://docs.circuitpython.org/en/latest/shared-bindings/audiomp3/) et [audiopwmio](https://docs.circuitpython.org/en/latest/shared-bindings/audiopwmio/) pour le playback audio, [adafruit_midi](https://docs.circuitpython.org/projects/midi/en/latest/api.html) (qui requiert d'installer le pack de dépendances adafruit !) et [usb_midi](https://docs.circuitpython.org/en/latest/shared-bindings/usb_midi/) pour le coté midi controller et board pour gerer les pins du pico.
## Pistes de développement
### Sampling MP3
La première piste de développement pour le Keycube fut de faire une DAW jouant des samples en MP3. Nous nous sommes basés sur [ce tutoriel](https://learn.adafruit.com/mp3-playback-rp2040). Nous avons réussi a faire plusieurs tests de lecteur de MP3 et de WAV, mais nous avons remarqué une qualitée sonore mauvaise pour plusieurs raisons :
- Le signal PWN du Pico est limité a 10 bits, ce qui fait que des bitrates en dessous de 64kbps ne sont pas supportés, ce qui diminue drasticement la qualité sonore, les titres musicaux en streaming de youtube sont a 256kbps en référence.
- Le taux d'échantillonage est limité a 24khz, ce qui est très bas pour de la musique, et qui fait que les aigus sont coupés.
- La mémoire du raspberry pico est limitée a 2MB, ce qui fait que des fichiers de musique de plus de 2MB ne peuvent pas être lus, nous avons donc du tester avec des fichiers mp3 très courts.
### Midi
La piste étudiée actuellement est la piste du MIDI, notament la normalisation [Géneral MIDI 1](https://fr.wikipedia.org/wiki/General_MIDI). 
Dans l'idée ce serait de faire un synthétiseur MIDI se basant sur des soundfonts en format .sf2, qui sont des fichiers contenant des samples de sons d'instruments de musique. 

Un des points positifs de cette technologie serait que l'utilisateur pourrait choisir sa propre soundfont, parmis un vaste nombre de soundfont en ligne, qui souvent reprennent les banques de son utilisés par des jeux ou des consoles de jeu (des soundfonts de Zelda 64, de SM64, de Doom, de la Super NES...).

Nous avons commencé a regarder des bibliothèques python pour le MIDI, le problème estque CircuitPython ne peut pas lire les fichiers .sf2, ducoup un des moyens de outrepasser ce problème est d'extraire les samples en .wav et de décomposer chacun deces samples pour former les différentes notes de chaque instrument. 

Le problème est que cela ferait beaucoup de samples (une soundfont a envirion 100 samples * 12 notes par octave * 4 octaves = 4800 samples), et que cela prendrait beaucoup de place sur le pico, qui n'a que 2MB de mémoire. Pour les tests de prototypage nous avons donc décidés de limiter a un seul instrument, le piano.

Pour ce qui est de la lecture de fichier MIDI, elle est limitée par le nombre d'instruments disponibles sur le PICO mais elle reste envisageable, mais pour tester il nous faudra donc un fichier MIDI avec que du piano, et pour que cela marche il faudra convertir le fichier midi en temps réel sur le pico, pour donner les instructions de lecture de WAV au pico.
### Controller DAW
Une autre piste de développement serait de faire un controlleur DAW, qui permettrait de controler des logiciels de musique comme Ableton Live, FL Studio, ou Pro Tools.
C'est une option qui peut etre envisagée en parallèle des autres, le cube pouvant dans le futur etre sur plusieurs modes, a la fois standalone et en tant que controlleur sur PC.
## Tutoriel
### Tutoriel Sampling MP3
En se basant sur [ce tutoriel](https://learn.adafruit.com/mp3-playback-rp2040), mais en changeant en mettant un MAX98357A il faut :
- Installer CircuitPython sur le Raspberry Pico
- Installer les librairies audiomp3 et audiowmio et board
- Télécharger un fichier MP3 au bon bitrate et taux d'échantillonage (dans l'exemple, le fichier slow.mp3)
- Brancher le haut parleur sur le Pico via l'amplificateur en faisant une soudure et en branchant les pins sur le Pico (Pins MAX98357A BCLK au Pico GP10, MAX98357A DIN au Pico GP9, MAX98357A LRC au Pico GP11, MAX98357A VIN au Pico 3.3v, MAX98357A GND au Pico GND, MAX98357A screw terminal + au speaker +, MAX98357A screw terminal - to speaker -)
- Brancher le Pico a l'ordinateur et copier le code suivant :
```python
import board
import audiobusio
import audiocore
import time

# Configuration I2S
bclk_pin = board.GP10   # Horloge I2S
lrc_pin = board.GP11    # Left-Right Clock
din_pin = board.GP9     # Données audio

# Initialisation de l'I2S et de l'ampli
i2s = audiobusio.I2SOut(bit_clock=bclk_pin, word_select=lrc_pin, data=din_pin)

# Charger le fichier WAV
with open("test.wav", "rb") as f:
    wav = audiocore.WaveFile(f)
    i2s.play(wav)  # Lecture en boucle
    while i2s.playing:
        time.sleep(0.1)  # Évite de bloquer CircuitPython
```
- Lancer le code sur le Pico
### Tutoriel MIDI
TODO:
### Tutoriel Controller DAW
Pour ce qui est de la piste controller DAW, nous avons fait pour l'instant un premier test ou le KeyCube envoie des messages MIDI a un site web pouvant lire l'input mid. Pour cela, il faut : 
- Installer CircuitPython sur le Raspberry Pico
- Installer les librairies adafruit_midi et usb_midi sachant que _la librarie adafruit_midi requiert d'installer [le pack de dépendances adafruit](https://github.com/adafruit/circuitpython)_
- Brancher le Pico a l'ordinateur et copier le code suivant :
- Lancez le code et aller sur un site web qui peut lire l'input MIDI (comme [ce site](https://signal.vercel.app)) ou un logiciel de musique qui peut lire l'input MIDI (comme Ableton Live, FL Studio, ou Pro Tools)
```python
import time
import usb_midi
import adafruit_midi
from adafruit_midi.note_on import NoteOn
from adafruit_midi.note_off import NoteOff

# Initialisation du MIDI USB
midi = adafruit_midi.MIDI(midi_out=usb_midi.ports[1], out_channel=0)

print("MIDI Ready!")

while True:
    # Joue la note C4 (60)
    print("Sending Note ON")
    midi.send(NoteOn(60, 127))  # Note 60 (C4), vélocité 127
    time.sleep(1)

    # Arrête la note
    print("Sending Note OFF")
    midi.send(NoteOff(60, 0))
    time.sleep(1)
```
![image](https://github.com/user-attachments/assets/4391084c-034c-43d5-a788-9683cc082046)
Si tout se passe bien, vous devriez voir des notes s'afficher sur le site web ou le logiciel de musique.

## Conclusion
TODO:
___