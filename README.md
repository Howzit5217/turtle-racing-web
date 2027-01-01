# Turtle Racing

**Play it: https://howzitstudio.com/turtleracing/** (in [Howzit Studio](https://howzitstudio.com/)'s game library)

This repository holds the compiled web version that Howzit Studio's site serves at that address.

A turtle racing game drawn entirely by turtles. Forty-eight courses, from gentle to
fiendish (twelve where the road splits into two or three routes, one of them inside a whale), twelve cups and a Grand Tour of them all,
twelve turtles to race as (four in every race), eighteen items, and four courses under the sea where you swim
up and down. Grand Prix, single race, time trial, rooms of up to
thirty-two friends (a six-digit code), raced for points or as a tournament down to a one-on-one final (with one
life each, or two), and Race Anyone: one button finds a race with turtles from anywhere, and your Tide rating rises
and falls with how you finish against real players (the top 50 are on its screen).
In a Grand Prix you start each race where you finished the last, against rivals of
different levels, with turtle items like the Fishing Hook, Fishing Line and Hatchlings.
Every cup has a trophy of its own, every turtle its own emblem, and a statistics page
keeps your whole career. Race at 50cc, 100cc or 150cc, and on four courses bounce across
the water from one toadstool, lily pad or sweet to the next for a big shortcut, if you can.
It plays on a computer or on a phone or tablet.

New in 3.0.0: couch co-op for two to four on one computer, in split screen, each with a controller or keys of their own
(PlayStation, Xbox, Switch and more, with lights and rumble where the controller has them); an orchestra playing every
song; open country to cut across, and a map that lights up the route you take.

New in 3.0.1: races with the course overview start again (3.0.0 could stop there), off-road shortcuts are easy to drive
through and back onto the road, every item has a sound of its own, every course a song of its own to look around to, Tab
reaches every button, and Big Top has an audience of turtles.

New in 3.0.2: every one of the forty-eight courses has an obstacle found nowhere else (pinball flippers, gophers, dust
devils, a taxi, a wave down the road ...), some roads are worn through to the dirt, the long straights have more to do,
there is a daily course, the game speaks seventeen more languages, every controller keeps buttons of its own and shows
its own picture, and phones have a setting to stay cooler.

New in 3.0.3: World Times opens on courses nobody has set a time on yet, and without internet.

New in 3.1.0: a Howzit account, for those who want one, keeps your progress, name and picture the same on every device
(everything still plays without one), and playing wins icons, backgrounds and borders for that picture.

New in 3.1.1: the computer versions are ready to connect to a Howzit account by themselves, without a code to type.

New in 3.1.2: the game runs properly on a Mac, an iPhone or an iPad with Safari 27.2 (it could stop or stand still there), and
it opens on computers whose graphics card keeps giving up.

New in 3.1.3: a Mac whose graphics fail the moment the game starts no longer stays on the loading picture; the game draws
itself another way there.

New in 3.1.4: the Mac version opens its window at once (it could take over half a minute).

New in 3.2.0: the music player's songs are found by hearing them in the game: race on a course and its song is yours to
play.  The list shows the ones still to be found, and how to find them; whoever has played before keeps what they have
heard.  Behind the menus are the first cup's courses, and every course you have raced.

New in 3.2.1: the game starts much sooner and its loading picture no longer stands still, the course behind the title
screen is there at once with all its detail after a race, many courses' own obstacles have a new look, and the road
behind you stays whole in a loop.

New in 3.2.2: much less work for every picture on a phone, so it stays cooler and races run smoothly, an even pace when
a phone does get warm, and a sharp background there (DISTANCE BLUR in the settings brings the old look back).

**Computer versions** (also the download tile on the title screen). Their rooms find friends on the same Wi-Fi with
no internet needed, and they update themselves when a new version is out. The first time you host or join a room,
let it through the firewall (a Mac asks to find devices on your local network: allow it).

- **Windows:** [TurtleRacing.exe](https://github.com/Howzit5217/turtle-racing/releases/latest/download/TurtleRacing.exe). Windows may say it does not know the program yet: choose
  More info, then Run anyway.
- **Mac:** [TurtleRacing-Mac.zip](https://github.com/Howzit5217/turtle-racing/releases/latest/download/TurtleRacing-Mac.zip), for Apple chips and Intel, macOS 11 or newer. Open the
  zip and move Turtle Racing into Applications. The first time, the Mac stops it: open System Settings, Privacy &
  Security, and click Open Anyway.
- **Linux:** [TurtleRacing-Linux.tar.gz](https://github.com/Howzit5217/turtle-racing/releases/latest/download/TurtleRacing-Linux.tar.gz), for 64-bit Linux with a desktop. Unpack it
  and run TurtleRacing.

**Chromebook, phone or tablet:** keep the page like an app. On a Chromebook, choose Install in Chrome (at the end of
the address bar, or in the menu); on Android, Add to Home screen or Install app in Chrome's menu; on an iPhone or
iPad, Share, then Add to Home Screen in Safari.

| Key | What it does |
| --- | --- |
| Mouse | Click any button, or your item to use it |
| Arrows or WASD | Steer and brake (your turtle goes by itself, or turn AUTO ACCELERATE off in Settings and hold Up); under water Up and Down swim |
| Shift | Hold with an arrow to drift, let go for a boost; in the air, with Left or Right a barrel roll, with Up or Down a front or back flip (land it for a big boost) |
| Space | Use your item |
| C | Look behind you; on the turtle and wardrobe screens, all the stats |
| Esc or P | Pause, with every setting |
| F11, M | Full screen, sound |
| Controllers | Plug in or pair up to four; every key can be changed in Settings |
| On a touch screen | Drag left and right to steer (all the way to drift), flick up to use your item (down to throw it back), tap to hop (in the air, drag far up or down to flip), tap the buttons for the rest |

Privacy: https://howzitstudio.com/turtleracing/privacy.html (questions go to this repository's Issues page).

This repository holds only the playable build of the game.

The `py` folder is [Pyodide](https://github.com/pyodide/pyodide) 314.0.8, used under the
Mozilla Public License 2.0. The page also carries the Python standard library, used under
the [Python Software Foundation License](https://docs.python.org/3/license.html).
The computer versions are packed with [PyInstaller](https://pyinstaller.org) and carry Python and Tcl/Tk, each under
its own license.
