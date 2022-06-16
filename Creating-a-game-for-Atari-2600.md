You might be wondering why you'd spend time creating a game for a game console released over 40 years ago. Consoles like Atari 2600 have a lot of limitations regarding processing power, visuals and sound. Working with these limitations can make a fun distraction from larger projects and being forced to keep a small scope, use simple graphics and come up with a basic game design can be an interesting challenge.

The guide is written for Windows however the compiler mentioned below is also available for Linux and macOS, emulators are also available for these platforms.

<p align="center"><img src="https://github.com/makegame-org/articles/blob/main/Atari%202600%20files/atari.png">
<br><sub>Atari 2600 model by Rusty Hardy</sub></p>

# Introducing Batari BASIC

Typically games for these type of consoles would be written using assembly. This can be extremely daunting especially if you aren't experienced with programming or not knowledgeable on computer hardware. Batari BASIC makes it a lot more approachable using an easy to write language which allows you to get a game working almost immediately, not having to worry about low level struggles.

# Installing Batari BASIC

To compile games we'll need to install Batari BASIC. Download the package available [here](https://github.com/batari-Basic/batari-Basic) (click 'Releases' on the right) and extract the files to a folder where you'd like to install. Execute install_win.bat which will set the environment variables to the current path, basically a shortcut to the program you can use in the command prompt.

# Compiling a game

We'll start by compiling one of the included sample projects to get a hang of compiling and running games. Copy or drag zombie_chase.bas from the included samples folder onto 2600bas.bat. This will compile the game and generate a bunch of new files. You can also use the command prompt if you rather use that.

Among the newly generated files will be a bin file called 'zombie_chase.bas.bin', this is the rom file we can run using an emulator.

# Atari 2600 emulator

There are [many emulators](https://emulation.gametechwiki.com/index.php/Atari_2600_emulators) availabe for all sorts of devices allowing you to play Atari 2600 games. Personally I'd recommend using Stella which is free and open source, you can grab Stella [here](https://stella-emu.github.io/downloads.html), after installing open it and select the newly created bin file.

In the game you have to hit zombies, use the arrow keys to steer and spacebar to drive.

<p align="center"><img src="https://github.com/makegame-org/articles/blob/main/Atari%202600%20files/screenshot_zombie.png">
<br><sub>Zombie Chase sample game</sub></p>

# Your first game

Create a new text file and save it as a bas file, this will be the source code of your game. I'll guide you through some basic code, feel free to copy the code into your project. An explanation on the code will be given below it, first some base code;

```
main
 drawscreen
 goto main
```

There's a space before each of the lines except the first one, that's because the first line defines a function with the name `main`. The second line renders the screen and the last line goes back to the `main` function and repeats the process.

If you compile and run the code you'll see a blank screen - which makes sense because we don't render anything to the screen just yet. Add the following code before the code we already added;

```
 COLUBK = $68
 COLUPF = $0E
```

This might look a bit confusing at first but all it does is define a color value for the foreground and background. The first value `COLUBK` is the background color, the second value `COLUPF` is the foreground color. Now we need a picture to render, add the following before the color definition;

```
 playfield:
 ................................
 ................................
 ...XXXXX..XXXXX..XXXXX..XXXXX...
 .....X....X......X........X.....
 .....X....X......X........X.....
 .....X....XXXXX..XXXXX....X.....
 .....X....X..........X....X.....
 .....X....X..........X....X.....
 .....X....XXXXX..XXXXX....X.....
 ................................
 ................................
end
```

As you might've been able to tell this renders the word `TEST` as the background for our game. If you compile the game now and run it in the emulator you should see the screen shown below. Don't worry if you're having trouble placing the code in the correct order, at the bottom of this guide you'll find the full source code.

During gameplay you can redraw the background, add or remove blocks and check for collisions. For now, lets move on by adding a player sprite.

# Adding a player

Add the following code just below the definition of the playfield *(background)*;

```
 player0:
 %00100100
 %00100100
 %10111101
 %10111101
 %10111101
 %01111110
 %00011000
 %00011000
end

 player0x = 16
 player0y = 16
```