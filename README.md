# TRWORD
A Wordle-ish game for the TRS-80 written in BASIC for the Tandy TRS-80 Model I/III.
![Gameplay](assets/trsword-splash.jpg) 

- Puzzle dictionary of over 1000 different words
- Guess dictionary of nearly 5000 words
- Intuitive play marking correct, wrong location, and not in puzzle letters
- Saving of win/loss/guess stats to disk

  
![Gameplay](assets/trsword-play.jpg) ![Gameplay](assets/trsword-score.jpg)

## Model I Installation

This game requires a 48K model I due to the dictionary size.  To install, simply download the [TRWORD1.DMK](./TRWORD1.DMK) file, insert it into a drive slot under [trs80gp](http://48k.ca/trs80gp.html) using TRS-DOS, then start BASIC in the emulator.  You can hit Enter on files and memory, then run the command:

`RUN "TRSWORD/BAS"` 

## Model III Installation
Download the [TRSUD3.dmk](./TRSWORD.DMK) file, insert it into a drive slot under trs80gp using LDOS, then start BASIC in the emulator.  To launch the game run the command:

`RUN "TRSWORD/BAS"`  

You can also paste the [TRSWORD.BAS](source/TRSWORD.BAS) file into an emulator and run it that way.

Enjoy!
