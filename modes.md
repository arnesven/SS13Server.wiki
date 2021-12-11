# Game Modes
Currently the following game modes are implemented:

* [Traitor](modes#traitor)
* [Host](modes#host)
* Operatives
* Changeling
* Rogue AI
* Armageddon
* Mutiny
* Wizard
* Hunt
* Pirates
* Mixed
* Secret
* Creative (Mostly for debugging purposes)

## Traitor
In traitor game mode one or several traitors (disgruntled employees, instigated by the syndicate) are running amuck on the station. Each traitor gets an objective (usually something nasty) and a PDA, which is a device to tele-order nasty items and to see who the other traitors are.

**Antagonists:** 1/3 of players (rounded to nearest integer, minimum 1).

**Late joining antagonists:** Yes (1 in 3 chance).

**Decoys:** No

**Game End:** All dead or time's up.

**Outcomes:** 
* Crew wins (score > 0)
* Traitors win (score < 0)
* Draw (score = 0)

**Scored Mode:** Yes
* 500 to 600 negative points for each completed traitor objective.
* Points for each surviving crew member (varies depending on how many traitors).
* Positive points for extinguished fires, killed parasites and pirates and for keeping the station powered.
* Negative points for destroyed equipment, filthy station, dead TARS, dead cat.

**Hall of Fame Points**
* Traitors: 1 for successful objective, 1 if score < 0.
* Crew: 1 point if score is >= 0.

**Objectives**
_Note: The target of objectives may be other traitors!_
* Larceny. Stealing unique items like the Chef's Hat, Bible, Sunglasses, Multimeter etc.
* Assasination. Simply kill (or ensure the death of) another character (not an NPC and not the AI).
* Sabotage. Destroy (or ensure the destruction of) certain equipment (stationary objects) on the station.
* Destroy Room. Destroy a room (requires at least 3 bombs going of simultaneously).
* Money. Just grab $$1000, any way you can.

## Host
An infestation has found its way onto the station. There is a Hive somewhere, spreading parasites. There is also an infected crewmember (the host) who is spreading a contagious frenzied disease. Can the crew find and the destroy the Hive before the infected lunatics bring them all down?

**Antagonists:** 1 initially, can infected others.

**Late Joining Antagonists:** No

**Decoys:** No

**Game End:** All dead, all infected, hive destroyed or time's up.

**Oucomes:**
