I have picked a name, “Ephemera”. Besides starting with the letters for Eastside Prep, it also signifies the non-permanent quality of many things, something we hope to observe in the game (most modern garbage collections systems, like in Java and C#, have “ephemeral” generations of objects, just as an example). 

Below is an update on where I want to go with this, and what Gavin will work on during Spring trimester. 

Game: 
* This will stay our Programming 2 game - and also be the easier game for all of school
* 3 dimensions (we will get it running with two before we go to three)
* Map from http://www.atlasoftheuniverse.com/12lys.html. Marnie or I will create list of stars with coordinates
* Can create on yoga with java64: 200 million object references in array (tested max: 350 million)
* Cubes of length 0.05ly
* Each star has only one planet
* We will use cubic grid of 25ly side length (suqare for now)
* Makes 500x500x500 game grid (500x500 for now)
* Close to stars -> more energy gain
* Planets are adjacent to stars
* Tech gain only by trade, research while on planets, or fights (appropriation)
* Some planets already occupied by species with certain attributes
* The number of aliens in the game will determine how long computing a “turn” takes. Therefore, we limit the number of active aliens. Exact limit TBD.
* New aliens are queued up by the game system, and introduced at random spots in space if we are below the limit.
* If no new aliens could be introduced for a number of turns (maybe 1000), then the game is declared over
* Also, the end conditions we specified still apply (nobody left alive, only one species alive) 

Technical details:
* We separate out the game engine.
* There will be 3 game shells:
* Minimal shell is command line, will simply instantiate game engine, read aliens from file, start, send output to system.out.
* JavaFX shell will be nice graphical environment with possibility to load game, save game, load new alien to queue up, graphical representation
* Web shell lives on server (we might no get to this one in Spring)

Shell and engine:
* Engine object starts new thread to run game, then returns to shell
* Shell passes “ui” interface to engine for status updates, errors
* Shell calls method on engine to “queue up” new alien for introduction. Engine will put it in queue and instantiate between game turns
Save/load:
Every alien has a “toString” method in which it converts all of its state into one big string
* After every few turns, or whenever practical, we ask all aliens and containers to convert themselves, and we store the game in a file
* This makes it possible to have long-running games that can be interrupted by a power outage etc. 


Long term: "Ephemera: Redshift"
* More advanced game combining slow and fast travel, real planetary systems, relativistic effects
* Map from http://www.atlasoftheuniverse.com/12lys.html
* Units that can simulate interplanetary travel AND interstellar travel are not realistic
* Kilometers, and sparse data (tree of actual objects with coordinates)
* Acceleration, continuing movement, relativistic effects
* Swarm (aggressive AIs, see Entropius backstory)
* Transports (with suspended animation) for those who want to start with simpler aliens and not deal with accel/decel
* Some god-power agents (GSV "You had to go there", single post-human AI on a ship, seeks conflicts and engages aggressors, has supernatural vision)
